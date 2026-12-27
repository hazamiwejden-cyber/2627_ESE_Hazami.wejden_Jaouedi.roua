# TP Linux embarqué sur SoC-FPGA — DE10-Nano

ENSEA 3ESE — TP SoC-FPGA (2026-2027)
**Elaboré par :** Wejden Hazami, Roua Jaouadi

**Carte :** Terasic DE10-Nano, révision E


---

## Sommaire

- [TP1 : Mise en place du système](#tp1--mise-en-place-du-système) — toolchain, U-Boot, noyau, rootfs, carte SD
- [TP2 : Accès à la LED](#tp2--accès-à-la-led) — sysfs, `mmap`, modules noyau, timer, procfs
- [TP3 : FPGA, IP custom et drivers](#tp3--fpga-ip-custom-et-drivers) — bitstream, bridges, IP Avalon, device tree, platform driver, interruptions
- [TP4 : Projet de synthèse](#tp4--projet-de-synthèse) — encodeurs, HDMI, IP sprites *(en cours)*

---
# TP1 : Mise en place du système

**Objectif :** construire un système Linux embarqué complet pour la DE10-Nano (Cyclone V SoC, ARM Cortex-A9) et le faire démarrer depuis la carte SD.

**Réalisé :**
- **Chaîne de compilation croisée** : toolchain ARM GNU 15.2 (`arm-none-linux-gnueabihf`, hôte x86_64 → cible ARMv7 hard-float), utilisée via la variable `CROSS_COMPILE`.
- **Bootloader** : U-Boot `v2021.07` compilé (`socfpga_de10_nano_defconfig`) → `u-boot-with-spl.sfp` (SPL + U-Boot). `distro_bootcmd` modifié pour charger `soc_system.rbf` et programmer le FPGA avant le démarrage de Linux ; adresse MAC fixée dans `socfpga_common.h`.
- **Noyau** : `linux-socfpga` branche `socfpga-7.0` (`socfpga_defconfig` + overlay FS, configfs, version sans suffixe git) → `zImage` + device tree `socfpga_cyclone5_de0_nano_soc.dtb`.
- **Root filesystem** : Debian 13 *trixie* armhf, construit avec `debootstrap` en deux étages (le 2e dans un `chroot` grâce à `qemu-arm-static`), configuré (hostname `de10-wh`, `fstab`, DHCP sur `end0`, login série `ttyS0`, serveur ssh) → archive `rootfs.tar.bz2` de 182 Mo.
- **Image SD** de 2 Go en 3 partitions : p3 brute de 1 Mo (type `a2`, U-Boot), p1 FAT32 de 254 Mo (noyau, `.dtb`, `extlinux/extlinux.conf`), p2 ext4 (rootfs). Écrite sur la carte avec `dd`.
- **Validation** : démarrage complet observé sur la console série (minicom, 115200 bauds) jusqu'au login ; `uname -a` → `7.0.0+ armv7l` ; IP obtenue par DHCP ; accès Internet (`ping`) ; programme `hello world` compilé avec `gcc` sur la carte et exécuté.

Le démarrage d'un SoC Cyclone V se fait en plusieurs étapes, chacune chargeant la suivante :

```
BootROM (dans la puce) → Preloader (SPL) → U-Boot → Noyau Linux → init (rootfs)
```

Le TP consiste à fabriquer chaque élément sur le PC (x86) avec le compilateur gcc pour ARM (variable CROSS_COMPILE, option ARCH=arm), puis à les ranger sur une carte SD

| Élément | Fichier produit | Partition SD |
|---|---|---|
| Preloader + U-Boot | `u-boot-with-spl.sfp` | p3 — 1 Mo, brute (type `a2`) |
| Noyau + device tree | `zImage` + `socfpga_cyclone5_de0_nano_soc.dtb` + `extlinux/extlinux.conf` | p1 — 254 Mo, FAT32 |
| Root File System | `rootfs.tar.bz2` (Debian 13 *trixie*, armhf) | p2 — reste, ext4 |

Toutes les commandes sont lancées dans le dossier de travail `~/emb`.

## 1. Récupérer le bon compilateur
1. Créez un dossier de travail :

```bash
mkdir emb
cd emb
```

2. Créez un fichier `.gitignore` (au même niveau que `emb`) et ajoutez-y la ligne suivante, pour que git ignore ce dossier volumineux :

```bash
emb/
```

3. Téléchargez le compilateur gcc pour ARM :

```bash
#wget https://developer.arm.com/-/media/Files/downloads/gnu/15.2.rel1/binrel/arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz

tar -xvf arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz

rm arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz

export CROSS_COMPILE=$PWD/arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf/bin/arm-none-linux-gnueabihf-
```

**Q4 — Que fait `wget` ?**
Il télécharge un fichier depuis Internet à partir de son URL et l'enregistre dans le dossier courant.

**Q5 — Que signifient les paramètres `-xvf` de `tar` ?**
- `x` : extraire l'archive
- `v` : afficher les fichiers pendant l'extraction
- `f` : le nom du fichier d'archive suit

**Q6 — Quel type d'objet est `CROSS_COMPILE` ? Pourquoi finit-il par un tiret ?**
C'est une variable d'environnement. Grâce à `export`, `make` peut la lire.
Elle finit par un tiret car c'est un préfixe : `make` ajoute derrière le nom de l'outil (`gcc`, `ld`…), ce qui donne `arm-none-linux-gnueabihf-gcc`.
Elle disparaît quand on ferme le terminal : il faut refaire l'`export` dans chaque nouveau terminal.

> La variable est perdue à la fermeture du terminal : l'`export` doit être refait dans chaque nouveau terminal.

## 2. Construire le bootloader (U-Boot)

```bash
git clone --depth 1 -b v2021.07 https://github.com/u-boot/u-boot.git
cd u-boot
```

(`--depth 1 -b v2021.07` télécharge directement la bonne version, sans tout l'historique : équivalent plus rapide de `git clone` + `git checkout v2021.07`.)

#### Configurer U-Boot pour configurer automatiquement le FPGA au démarrage

Dans `include/config_distro_bootcmd.h`, nous avons modifié `distro_bootcmd` comme indiqué dans le sujet. Au démarrage, U-Boot :
1. exécute `u-boot.scr` s'il est présent sur la partition FAT ;
2. sinon, charge `soc_system.rbf` en RAM à l'adresse `0x2000000` et programme le FPGA avec `fpga load 0 0x2000000 0x700000` ;
3. sinon, affiche un message d'erreur ;
4. puis démarre Linux normalement.

## Configuration de la carte

Les interrupteurs MSEL sont sur la position ON, pour que le FPGA soit configuré par le HPS (le processeur ARM).

#### Définir une adresse MAC

Cette section sert à fixer une adresse MAC. Sans ça, on aurait une adresse MAC aléatoire à chaque démarrage.

**Q1 — Quels seraient les risques ?**
Le serveur DHCP attribue l'adresse IP en fonction de l'adresse MAC. Avec une MAC aléatoire, la carte recevrait une adresse IP différente à chaque démarrage : il faudrait la rechercher à chaque fois pour s'y connecter en SSH. Deux cartes pourraient aussi tirer la même MAC, ce qui crée un conflit sur le réseau.

Dans le dossier `u-boot`, nous avons compilé et exécuté l'outil de génération d'adresse MAC :

```bash
make -C tools gen_eth_addr
./tools/gen_eth_addr
```

Puis nous avons ajouté la ligne `ethaddr` dans `include/configs/socfpga_common.h` (sans oublier le `\0` et le `\`) :

```C
```C
#define CONFIG_EXTRA_ENV_SETTINGS \
	"fdtfile=" CONFIG_DEFAULT_FDT_FILE "\0" \
	"bootm_size=0xa000000\0" \
	"kernel_addr_r="__stringify(CONFIG_SYS_LOAD_ADDR)"\0" \
	"fdt_addr_r=0x02000000\0" \
	"scriptaddr=0x02100000\0" \
	"pxefile_addr_r=0x02200000\0" \
	"ramdisk_addr_r=0x02300000\0" \
	"socfpga_legacy_reset_compat=1\0" \
	"ethaddr=26:f0:5e:45:1d:d8\0" \
	BOOTENV
```



**Q — Quels seraient les risques d'une adresse MAC aléatoire ?**
Le serveur DHCP verrait une nouvelle machine à chaque démarrage : la carte recevrait une **adresse IP différente** à chaque fois (impossible de savoir où se connecter en ssh), le DHCP accumulerait des baux et pourrait **épuiser ses adresses**, et deux cartes pourraient tirer la même MAC et entrer en **conflit** sur le réseau.

### Compilation

```bash
make ARCH=arm socfpga_de10_nano_defconfig
make ARCH=arm -j 8
```

**Q — Que signifie `-j 8` ?**
`make` lance jusqu'à **8 tâches de compilation en parallèle** (une par cœur), ce qui réduit fortement la durée.

Résultat : `u-boot-with-spl.sfp`, qui contient le **SPL** (*Secondary Program Loader*, qui initialise la RAM DDR) et **U-Boot**.

## 3. Compiler le Kernel
```bash
git clone --depth 1 -b socfpga-7.0 https://github.com/altera-opensource/linux-socfpga.git
cd linux-socfpga
make ARCH=arm socfpga_defconfig
make ARCH=arm menuconfig
make ARCH=arm -j 8
```

Options modifiées dans `menuconfig` :

| Menu | Option | Action |
|---|---|---|
| General setup | Automatically append version information to the version string | décochée |
| File systems | Overlay filesystem support (et ses sous-options) | activée |
| File systems → Pseudo filesystems | Userspace-driven configuration filesystem (configfs) | activée |

**Q — Rôle des 3 options :**
- **Automatically append version information** (désactivée) : sinon, le noyau ajoute à sa chaîne de version des informations issues de git. Un module ne se charge que si sa version (`vermagic`) correspond **exactement** à celle du noyau : on garde donc une version stable et maîtrisée pour les modules compilés à part (TP2).
- **Overlay filesystem** : permet de **superposer** deux systèmes de fichiers (une couche en lecture seule et une couche modifiable) et d'en voir le résultat combiné.
- **configfs** : système de fichiers virtuel qui permet à l'espace utilisateur de **créer et configurer des objets du noyau** en manipulant des fichiers et des dossiers. Il sert notamment à charger des *device tree overlays* (description de matériel FPGA) sans redémarrer.
## 4. Construire le Root File System Debian
### Premier et second étages

```bash
sudo mkdir rootfs
sudo debootstrap --arch=armhf --foreign trixie rootfs
sudo cp /usr/bin/qemu-arm-static rootfs/usr/bin/
sudo chroot rootfs /usr/bin/qemu-arm-static /bin/bash -i
/debootstrap/debootstrap --second-stage
```

**Q — Qu'est-ce que Debian ? Qu'est-ce que `trixie` ?**
Debian est une **distribution Linux** libre : le noyau Linux accompagné d'un ensemble de logiciels et du gestionnaire de paquets `apt`. `trixie` est le nom de code de **Debian 13**.

**Q — Rôle de `chroot` ?**
*Change root* : lance un shell dont la racine `/` est un autre dossier (ici `rootfs/`). On travaille alors dans le futur système de la carte comme si on y était, sans voir le reste du PC.

**Q — Que fait `debootstrap` ?**
Il installe un **système Debian minimal** dans un dossier. Avec `--foreign`, il ne fait que le **premier étage** (téléchargement et décompression des paquets), car les programmes ARM ne peuvent pas s'exécuter sur le PC x86. Le **second étage** (configuration des paquets) est lancé dans le chroot, grâce à l'émulateur **`qemu-arm-static`** qui exécute les instructions ARM sur le processeur x86.

### Configuration (dans le chroot)

| Commande / fichier | Contenu |
|---|---|
| `apt install vim -y` | éditeur de texte |
| `/etc/hostname` | `de10-wh` |
| `passwd` | mot de passe root de la carte |
| `/etc/fstab` | voir ci-dessous |
| `systemctl enable serial-getty@ttyS0.service` | login sur le port série |
| `apt install locales` + `dpkg-reconfigure locales` | locale `en_US.UTF-8` |
| `/etc/network/interfaces` | DHCP sur `end0` (voir ci-dessous) |
| `apt install openssh-server` + `PermitRootLogin yes` | serveur ssh, connexion root autorisée |
| `apt install haveged net-tools build-essential device-tree-compiler` | outils (entropie, `ifconfig`, `gcc`, `dtc`) |

`/etc/fstab` :
```
none            /tmp    tmpfs   defaults,noatime,mode=1777  0  0
/dev/mmcblk0p2  /       ext4    defaults                    0  1
```

**Q — Rôle du fichier `fstab` ?**
Il liste les **systèmes de fichiers à monter automatiquement au démarrage** : le périphérique, le point de montage, le type et les options. Ici, la partition 2 de la carte SD (`/dev/mmcblk0p2`, ext4) devient la racine `/`, et `/tmp` est placé en RAM (`tmpfs`).

**Q — Qu'est-ce qu'une locale ?**
Un ensemble de **réglages de langue et de région** : encodage des caractères (UTF-8), langue des messages, format des dates, des nombres et de la monnaie.

`/etc/network/interfaces` :
```
source-directory /etc/network/interfaces.d
auto lo end0
iface lo inet loopback

allow-hotplug end0
iface end0 inet dhcp
```

### Nettoyage et archive

```bash
apt clean
rm /usr/bin/qemu-arm-static
exit
cd rootfs
sudo tar -cjpf ../rootfs.tar.bz2 .
```

`-c` crée l'archive, `-j` la compresse en bzip2, `-p` conserve les permissions (indispensable pour un système Linux), `.` = tout le contenu du dossier courant. Taille obtenue : **182 Mo**.
## 5. Création de la carte SD
```bash
mkdir sdcard && cd sdcard
sudo dd if=/dev/zero of=sdcard.img bs=1M count=2048
sudo losetup --show -f sdcard.img          # → /dev/loop0
sudo fdisk /dev/loop0                      # 3 partitions, voir tableau
sudo partprobe /dev/loop0
sudo mkfs -t vfat /dev/loop0p1
sudo mkfs.ext4 /dev/loop0p2
```

| Ordre | Partition | Numéro | Taille | Type (hex) |
|---|---|---|---|---|
| 1 | U-Boot et SPL | 3 | +1M | Altera Custom (`a2`) |
| 2 | Noyau et device tree | 1 | +254M | FAT32 (`b`) |
| 3 | Root filesystem | 2 | reste | Linux (`83`) |

**Q — Qu'est-ce qu'une partition ?**
Une **portion d'un disque**, délimitée dans la table des partitions, que le système traite comme un disque indépendant, avec son propre système de fichiers (ou aucun).

Remplissage :

```bash
# p3 : U-Boot, copié octet par octet (pas de système de fichiers : le BootROM lit des données brutes)
sudo dd if=../u-boot/u-boot-with-spl.sfp of=/dev/loop0p3 bs=64k seek=0 oflag=sync

# p1 : noyau, device tree, menu de démarrage
mkdir -p fat
sudo mount /dev/loop0p1 fat
sudo cp ../linux-socfpga/arch/arm/boot/zImage fat
sudo cp ../linux-socfpga/arch/arm/boot/dts/intel/socfpga/socfpga_cyclone5_de0_nano_soc.dtb fat
sudo mkdir -p fat/extlinux
sudo cp extlinux.conf fat/extlinux
sudo umount fat

# p2 : rootfs
mkdir -p ext4
sudo mount /dev/loop0p2 ext4
cd ext4 && sudo tar -xvf ../../rootfs.tar.bz2 && cd ..
sudo umount ext4

sudo losetup -d /dev/loop0
```

`extlinux/extlinux.conf`, lu par U-Boot :
```
LABEL Linux Default
    KERNEL ../zImage
    FDT ../socfpga_cyclone5_de0_nano_soc.dtb
    APPEND root=/dev/mmcblk0p2 rw rootwait earlyprintk console=ttyS0,115200n8
```

**Q — Qu'est-ce qu'une image ?**
Un fichier qui contient la **copie exacte, octet par octet, d'un disque entier** (table des partitions et contenu). Elle s'écrit sur un support physique avec `dd`.

## 6. Tester sur la carte
```bash
lsblk -d -o NAME,SIZE,RM,MODEL     # carte SD identifiée : /dev/sdb (29,1 Go, amovible)
sudo dd if=sdcard.img of=/dev/sdb bs=64K status=progress oflag=sync
sync
minicom -D /dev/ttyUSB0            # port UART (mini-USB), 115200 bauds
```

Séquence observée au démarrage :
```
U-Boot SPL 2021.07 ...
U-Boot 2021.07 ...
u-boot.scr and soc_system.rbf not found in fat.
Starting kernel ...
...
Debian GNU/Linux 13 de10-wh ttyS0
de10-wh login:
```

Vérifications :
- `uname -a` → `Linux de10-wh 7.0.0+ #1 SMP ... armv7l`
- `ifconfig` → `end0` obtient l'adresse `192.168.88.33` par DHCP
- `ping -c 3 8.8.8.8` → connexion Internet fonctionnelle
- programme `hello, world` compilé avec `gcc` sur la carte et exécuté

## Problèmes rencontrés (TP1)

| Problème | Cause | Solution |
|---|---|---|
| Dossier `assets_tp_linux` absent | nouveau compte (`ese2`) | téléchargement des sources avec `git clone --depth 1 -b <version>` |
| `sudo: apt: command not found` | le PC est sous EndeavourOS (Arch), pas Debian | installation des outils avec `yay -S ...` |
| `sudo` refuse le bon mot de passe | compte verrouillé par `faillock` après 3 erreurs | attente / redémarrage du PC |
| `rootfs.tar.bz2` de 5,2 Go au lieu de 182 Mo | `tar ... .` lancé depuis `emb/` au lieu de `emb/rootfs/` : tout `emb` a été archivé | archive supprimée et refaite depuis `emb/rootfs` |
| Lignes mélangées dans `fstab` et `interfaces` | collage de plusieurs lignes dans un `echo` | réécriture ligne par ligne avec `echo "..." >> fichier` |
| U-Boot démarre en boucle sur le réseau (TFTP, `pxelinux.cfg`) | `extlinux/extlinux.conf` absent de la partition 1 (vérifié avec `ls mmc 0:1 extlinux` dans U-Boot) | fichier copié directement sur `/dev/sdb1` depuis le PC |

---

# TP2 : Accès à la LED

**Objectif :** commander la LED `hps_led0` (reliée au HPS) depuis Linux, de la méthode la plus haut niveau (driver) à la plus bas niveau (registres), en espace utilisateur puis en espace noyau.

## Environnement de travail

- Code écrit sur le PC dans **VS Code** (`~/Documents/tp2`), compilé avec le **compilateur croisé**, copié sur la carte avec **`scp`**, exécuté sur la carte via **`ssh`**.
- **Clé ssh** pour ne plus saisir le mot de passe :
  ```bash
  ssh-keygen -t ed25519
  ssh-copy-id root@192.168.88.33
  ```
- **Makefile** pour les programmes utilisateur :
  ```make
  CC     = $(CROSS_COMPILE)gcc
  TARGET = led_mmap
  BOARD  = root@192.168.88.33

  all: $(TARGET)

  $(TARGET): $(TARGET).c
  	$(CC) $(TARGET).c -o $(TARGET)

  install: $(TARGET)
  	scp $(TARGET) $(BOARD):/root/

  clean:
  	rm -f $(TARGET)
  ```
  Utilisation : `make`, puis `make install`.

## 1. LED par son driver (`/sys/class/leds`)

Le driver `leds-gpio` expose la LED sous forme de fichiers :

```bash
ls /sys/class/leds/                          # → hps_led0
cat /sys/class/leds/hps_led0/trigger         # → [none] ...
echo 1 > /sys/class/leds/hps_led0/brightness # allume
echo 0 > /sys/class/leds/hps_led0/brightness # éteint
```

**Q1 — Programme C qui fait clignoter la LED avec `write()`** (`blink.c`) :

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void)
{
    int fd = open("/sys/class/leds/hps_led0/brightness", O_WRONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }
    while (1) {
        write(fd, "1", 1);
        sleep(1);
        write(fd, "0", 1);
        sleep(1);
    }
    return 0;
}
```

`open` et `write` sont des **appels système** : le programme demande au noyau d'écrire dans le fichier, le noyau transmet au driver, qui pilote le GPIO. Le programme ne touche jamais le matériel lui-même.

## 2. LED par son adresse (mmap)

**Q1 / Q2 / Q3 — Port et broche de la LED**

Dans `linux-socfpga/arch/arm/boot/dts/intel/socfpga/socfpga_cyclone5_de0_nano_soc.dts` :

```dts
leds {
    compatible = "gpio-leds";
    led-hps0 {
        label = "hps_led0";
        gpios = <&portb 24 0>;
        linux,default-trigger = "heartbeat";
    };
};
```

- `compatible = "gpio-leds"` : le driver qui gère ce nœud (celui utilisé en partie 1) ;
- **Port : `portb`** (référence `&portb` vers le nœud du port B) ;
- **Broche : 24** (le `0` final indique une LED active à l'état haut).

**Q4 — Comment `socfpga.dtsi` est-il inclus ?**
Par des directives `#include` : le `.dts` de la carte inclut `socfpga_cyclone5.dtsi`, qui inclut lui-même `socfpga.dtsi`. Le `.dts` décrit la **carte**, les `.dtsi` décrivent la **puce**, commune à toutes les cartes.

```bash
grep -n "include" socfpga_cyclone5_de0_nano_soc.dts
grep -n "include" socfpga_cyclone5.dtsi
```

**Q5 — Adresse du port utilisé par la LED**

```bash
grep -n "portb:" socfpga.dtsi     # → ligne 638 : portb: gpio-controller@0
grep -n "gpio@" socfpga.dtsi      # → 608 gpio0@ff708000, 629 gpio1@ff709000, 650 gpio2@ff70a000
```

`portb` (ligne 638) se trouve dans le contrôleur `gpio1` (ligne 629) : **adresse `0xFF709000`**. Le contrôleur est un `snps,dw-apb-gpio` :

| Registre | Offset | Rôle |
|---|---|---|
| `DR` (*Data Register*) | `0x00` | valeur des sorties |
| `DDR` (*Data Direction Register*) | `0x04` | direction (1 = sortie) |

**Q6 — Programme avec `mmap()`** (`led_mmap.c`) :

```c
#include <stdio.h>
#include <stdint.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/mman.h>

#define GPIO1_BASE 0xFF709000
#define LED_BIT    24

int main(void)
{
    int fd = open("/dev/mem", O_RDWR | O_SYNC);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    volatile uint32_t *gpio = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                                   MAP_SHARED, fd, GPIO1_BASE);
    if (gpio == MAP_FAILED) {
        perror("mmap");
        return 1;
    }

    gpio[1] |= (1 << LED_BIT);            /* DDR : broche 24 en sortie */

    while (1) {
        gpio[0] |= (1 << LED_BIT);        /* DR : LED allumée */
        sleep(1);
        gpio[0] &= ~(1 << LED_BIT);       /* DR : LED éteinte */
        sleep(1);
    }
    return 0;
}
```

Un programme ne voit que des **adresses virtuelles** (traduites par la MMU). `mmap` sur `/dev/mem` demande au noyau de relier une zone virtuelle du processus à l'adresse **physique** du contrôleur GPIO. Le pointeur est `volatile` pour que chaque accès soit réellement effectué.

**Limites de cette méthode :**
- nécessite les droits **root** (`/dev/mem`) ;
- **contourne le driver** : risque de conflit si le driver modifie le même registre ;
- une erreur d'adresse peut faire planter le système ;
- code **non portable**, lié aux adresses physiques de cette carte ;
- pas de gestion des interruptions ni du partage entre processus.
## 3. Premier module noyau

```bash
export CROSS_COMPILE=~/emb/arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf/bin/arm-none-linux-gnueabihf-
export ARCH=arm
```

Makefile des modules (`module/Makefile`) :

```make
obj-m := hello.o led.o led_timer.o led_proc.o

KDIR  := $(HOME)/emb/linux-socfpga
BOARD := root@192.168.88.33

all:
	$(MAKE) -C $(KDIR) M=$(PWD) CFLAGS_MODULE=-fno-pic modules

install:
	scp *.ko $(BOARD):/root/

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

Le module est compilé par le système de compilation du noyau (*kbuild*), avec les sources **exactes** du noyau qui tourne sur la carte (`linux-socfpga`).

`hello.c` :

```c
#include <linux/module.h>
#include <linux/init.h>
#include <linux/kernel.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Jiji");
MODULE_DESCRIPTION("Premier module : hello world");

static int __init hello_init(void)
{
    pr_info("Hello world ! Module charge.\n");
    return 0;
}

static void __exit hello_exit(void)
{
    pr_info("Bye bye ! Module decharge.\n");
}

module_init(hello_init);
module_exit(hello_exit);
```

Tests sur la carte :

| Commande | Rôle |
|---|---|
| `modinfo hello.ko` | informations du module (licence, auteur, `vermagic: 7.0.0+ ...`) |
| `insmod hello.ko` | charge le module → appel de `hello_init` |
| `lsmod` | liste des modules chargés |
| `dmesg \| tail` | journal du noyau → `Hello world ! Module charge.` |
| `rmmod hello` | décharge le module → `Bye bye ! Module decharge.` |

## 4. Module : accès à la LED (ioremap)

Dans le noyau, l'équivalent de `mmap` est **`ioremap`**, qui relie l'adresse physique du périphérique à une adresse virtuelle du noyau.

**Q3 — Include nécessaire pour `ioremap` :** `#include <linux/io.h>` (déclare `ioremap`, `iounmap`, `ioread32`, `iowrite32`).

`led.c` (extrait) :

```c
static void __iomem *gpio;

static int __init led_init(void)
{
    u32 val;

    gpio = ioremap(GPIO1_BASE, 0x100);
    if (!gpio)
        return -ENOMEM;

    val = ioread32(gpio + GPIO_DDR);
    iowrite32(val | (1 << LED_BIT), gpio + GPIO_DDR);   /* sortie */

    val = ioread32(gpio + GPIO_DR);
    iowrite32(val | (1 << LED_BIT), gpio + GPIO_DR);    /* LED allumée */
    return 0;
}

static void __exit led_exit(void)
{
    u32 val = ioread32(gpio + GPIO_DR);
    iowrite32(val & ~(1 << LED_BIT), gpio + GPIO_DR);   /* LED éteinte */
    iounmap(gpio);
}
```

Résultat : la LED s'allume à `insmod led.ko` et s'éteint à `rmmod led`.

## 5. Ajout d'un timer

Une boucle infinie ou `sleep()` bloquerait le noyau : on utilise un **timer noyau** dont le *callback* inverse la LED puis se reprogramme.

Fonctions actuelles (celles du cours, `init_timer` / `setup_timer` / `del_timer`, sont obsolètes dans le noyau 7.0) :

| Fonction | Rôle |
|---|---|
| `timer_setup(&timer, callback, 0)` | initialise le timer |
| `mod_timer(&timer, jiffies + msecs_to_jiffies(ms))` | (re)programme l'expiration |
| `timer_delete_sync(&timer)` | arrête le timer et attend la fin d'un callback en cours |

`led_timer.c` (extrait) :

```c
static void led_timer_cb(struct timer_list *t)
{
    u32 val = ioread32(gpio + GPIO_DR);
    iowrite32(val ^ (1 << LED_BIT), gpio + GPIO_DR);    /* inverse la LED */
    mod_timer(&led_timer, jiffies + msecs_to_jiffies(PERIODE_MS));
}
```

Le timer est **supprimé dans la fonction de sortie** : sans cela, après `rmmod`, le noyau appellerait un callback dont le code a été retiré de la mémoire, ce qui provoquerait un plantage (*kernel oops*).

Résultat : `insmod led_timer.ko` → la LED clignote à 500 ms, le terminal reste libre ; `rmmod led_timer` → arrêt propre (`led_timer: demarre` / `led_timer: arrete` dans `dmesg`).

## 6. Modification de la période (procfs)

`/proc` est un **système de fichiers virtuel** : ses fichiers n'existent pas sur le disque, chaque lecture ou écriture appelle une fonction du noyau. Le module `led_proc.c` y crée un fichier qui permet de **lire et de modifier la période** du clignotement pendant que le module tourne.

Le nom du fichier est choisi par un **paramètre de module** :

```c
static char *nom = "led_periode";
module_param(nom, charp, 0444);
```

Les fonctions du fichier sont déclarées dans une `struct proc_ops`, passée à `proc_create` dans la fonction d'initialisation (et le fichier est supprimé avec `proc_remove` dans la fonction de sortie) :

```c
static const struct proc_ops periode_ops = {
    .proc_read  = periode_read,
    .proc_write = periode_write,
};
```

**Q4 — Code de la fonction `read`** :

```c
static ssize_t periode_read(struct file *file, char __user *buf, size_t len, loff_t *off)
{
    char str[16];
    int n = scnprintf(str, sizeof(str), "%d\n", periode_ms);

    /* gère len et *off : le 2e read() d'un "cat" renvoie 0 (fin de fichier) */
    return simple_read_from_buffer(buf, len, off, str, n);
}
```

Fonction `write` :

```c
static ssize_t periode_write(struct file *file, const char __user *buf, size_t len, loff_t *off)
{
    char str[16];
    long val;

    if (len >= sizeof(str))
        return -EINVAL;
    if (copy_from_user(str, buf, len))     /* espace utilisateur -> noyau */
        return -EFAULT;
    str[len] = '\0';
    if (kstrtol(str, 10, &val) || val <= 0) /* texte -> entier (accepte le '\n' de echo) */
        return -EINVAL;

    periode_ms = val;                       /* utilisée au prochain mod_timer() */
    return len;
}
```

- **`copy_from_user`** : le noyau ne doit jamais lire directement un pointeur de l'espace utilisateur (adresse invalide, page absente...) ; cette fonction fait la copie de façon sûre ;
- **`kstrtol`** : convertit la chaîne en entier et renvoie une erreur si le texte n'est pas un nombre ;
- **`scnprintf`** : comme `snprintf`, mais renvoie le nombre de caractères **réellement** écrits ;
- **`simple_read_from_buffer`** : copie vers l'utilisateur en tenant compte de la position `*off`.

Tests sur la carte :

```bash
insmod led_proc.ko
cat /proc/led_periode            # → 500
echo 100 > /proc/led_periode     # la LED clignote plus vite
cat /proc/led_periode            # → 100
rmmod led_proc
insmod led_proc.ko nom=vitesse   # le fichier s'appelle maintenant /proc/vitesse
```

Résultat : `500` au départ, puis `100` après le `echo`, et la LED accélère immédiatement.

## Problèmes rencontrés (TP2)

| Problème | Cause | Solution |
|---|---|---|
| `ls: cannot access 'sys/class/leds/...'` | chemin **relatif** (sans `/` initial) | utiliser le chemin absolu `/sys/class/leds/...` |
| `make: No targets specified and no makefile found` | `make` lancé sur la carte (après `ssh`) au lieu du PC | `exit` pour revenir sur le PC, vérifier l'invite |
| `make` ne prend pas en compte les modifications | fichier non enregistré dans VS Code (`●` sur l'onglet) | `Ctrl+S` |
| `scp` copie un fichier vers la carte elle-même | commande lancée depuis une session ssh imbriquée | revenir au PC avant d'utiliser `scp` |
| `insmod: ... No such file or directory` | module non compilé ou non copié, ou `insmod` tapé sur le PC | `make`, `make install`, puis `insmod` **sur la carte** |
| Carte SD écrasée par un autre groupe (hostname différent, mot de passe refusé) | cartes SD partagées entre les groupes | réécriture de l'image (`dd`), recopie de `extlinux.conf`, `ssh-keygen -R` puis `ssh-copy-id` |

**Règle retenue :** toujours regarder l'invite avant de taper une commande. `[ese2@D060-PC6 ...]$` = PC (compiler, `scp`), `root@de10-wh:~#` = carte (`insmod`, `/sys`, `/dev`, `/proc`).

---
## 8. Interruptions : compteur d'appuis sur les boutons

### Matériel

```
KEY0/KEY1 → button_pio (registre edgecapture) → ligne IRQ → GIC du HPS → handler du module
```

Registres de `button_pio` : `data` (`0x0`), `interruptmask` (`0x8`, 1 = interruption autorisée), `edgecapture` (`0xC`, passe à 1 sur un front, **écrire 1 le remet à 0**).

**Q1 — Adresse et numéro d'interruption de `button_pio` (`soc_system.dts`)**

```dts
button_pio: gpio@0x100005000 {
    reg = <0x00000001 0x00005000 0x00000010>;
    interrupt-parent = <&hps_0_arm_gic_0>;
    interrupts = <0 41 1>;
```
Adresse `0x5000` dans le bridge lightweight, soit **`0xff205000`** vue par l'ARM, taille 16 octets (4 registres). Interruption **SPI n°41** du GIC.

**Q2 — À quoi est reliée la sortie `irq` de `button_pio` ?**
À l'entrée **`f2h_irq0`** du HPS, **IRQ n°1**. Les 32 lignes de `f2h_irq0` correspondent aux interruptions **40 à 71** du GIC : 40 + 1 = **41**.

### Device tree

```dts
button_counter: buttons@ff205000 {
    compatible = "nca,button-counter";
    reg = <0xff205000 0x10>;
    interrupts = <0 41 4>;
};
```

- **`reg`** : `0xff205000` = adresse absolue vue par l'ARM (`soc_system.dts` donne `0x5000`, relative au bridge), `0x10` = 16 octets ;
- **`interrupts`** : `0` = **SPI** (*Shared Peripheral Interrupt*, interruption de périphérique), `41` = numéro, `4` = déclenchement sur **niveau haut** (le PIO garde sa sortie à 1 tant que `edgecapture` n'est pas acquitté) ;
- **Pourquoi pas `altr,pio-1.0` ?** Cette chaîne est déjà prise par le driver **`gpio-altera`**, compilé dans le noyau (`drivers/gpio/gpio-altera.c`, ligne 313) : il prendrait le matériel et notre module ne serait jamais appelé.

### Module `button_counter.c`

- `probe()` : `devm_platform_ioremap_resource`, `platform_get_irq`, masque à 0 et acquittement des événements en attente, `devm_request_irq`, puis **seulement à la fin** activation du masque. Si on activait l'interruption avant, elle pourrait arriver avant que tout soit prêt.
- **handler** : lit `edgecapture`, l'**acquitte** en y écrivant la même valeur, incrémente le compteur et l'affiche avec `pr_info`. Il s'exécute en **contexte d'interruption** : il doit être court et ne peut pas dormir.

Résultat :

```
button-counter ff205000.buttons: probe OK, irq 49
button_counter: interruption n°1 (boutons : 0x1)
...
49:   24   0  GIC-0  73 Level   ff205000.buttons      (cat /proc/interrupts)
button-counter ff205000.buttons: remove : 24 interruption(s) comptée(s)
```

### Questions

1. **Compteur du module et `/proc/interrupts` sont-ils identiques ?** Oui : **24 = 24**. Le noyau compte chaque appel du handler, et le handler compte chaque interruption traitée (`IRQ_HANDLED`). Les deux colonnes de `/proc/interrupts` sont les deux cœurs (toutes les interruptions vont sur CPU0). `49` est le numéro **Linux** (virtuel) ; `73` = 32 + 41 est le numéro **matériel** du GIC (les SPI commencent à 32).
2. **Un appui, plusieurs interruptions ?** C'est le **rebond mécanique** : le contact oscille pendant quelques millisecondes et chaque front déclenche une interruption. Remèdes : en **matériel**, filtre RC + trigger de Schmitt, ou anti-rebond dans le FPGA (compteur de stabilité) ; en **logiciel**, ignorer les interruptions trop rapprochées (`jiffies`/`ktime`), ou masquer l'IRQ et la réactiver avec un timer.
3. **Sans acquittement de `edgecapture` ?** La ligne resterait active (niveau) : le handler serait rappelé immédiatement, en boucle (**tempête d'interruptions**), et la carte se figerait.
4. **Pourquoi 41 n'apparaît-il pas dans le driver ?** `platform_get_irq()` lit la propriété `interrupts` du device tree. Pour l'IRQ n°3 de `f2h_irq0`, il suffit de mettre `interrupts = <0 43 4>` dans le device tree, **sans modifier le driver**.
5. **Pourquoi afficher le compteur dans `remove` et pas dans `exit` ?** Le compteur est dans la structure **propre au device**, allouée dans `probe()` (`devm_kzalloc`) et libérée juste après `remove()`. `exit` ne fait que désenregistrer le driver et n'a pas accès aux devices ; un driver peut aussi gérer plusieurs devices, chacun avec son compteur.

## Problèmes rencontrés (TP3)

| Problème | Cause | Solution |
|---|---|---|
| Chenillard absent après la 1re compilation | projet compilé **avant** l'ajout des broches dans le `.qsf` | ajout des broches, recompilation |
| `scp` bloqué, `Connection timed out` | lien Ethernet instable, puis carte sur un autre réseau : l'IP était passée de `192.168.88.33` à `10.112.x.x` (DHCP) | `cat /sys/class/net/end0/carrier` (1 = câble détecté), `ifconfig end0` **sur la carte** pour lire la nouvelle IP |
| `ifconfig: command not found`, `Device "end0" does not exist` | commandes tapées sur le PC au lieu de la carte | taper dans minicom (`root@de10-wh:~#`) |
| Écrasement possible de la sauvegarde `_orig.dtb` | le sujet refait `cp ... _orig.dtb` à chaque étape | sauvegardes sous des noms différents (`_bridges.dtb`...) |
| `/dev/custom_leds` vide, LEDs sans réaction | deux commandes collées sur une ligne : `> /dev/custom_leds` a créé un **fichier ordinaire** alors que le module n'était pas chargé | `ls -l` (un vrai device commence par `c`), `rm /dev/custom_leds`, puis `insmod` |
| Aucune interruption des boutons | appui sur les boutons du **HPS** au lieu de `KEY0`/`KEY1` (reliés au FPGA) | diagnostic avec un programme qui lit `data`/`edgecapture` via `/dev/mem`, puis appui sur les bons boutons |

---
## Étape 2 : contrôleur HDMI en stand-alone

Projet Quartus séparé, `~/emb/tp4_hdmi`, **sans HPS** : si l'image ne s'affiche pas, le problème est forcément dans la partie HDMI.

| Élément | Rôle |
|---|---|
| **ADV7513** | puce émettrice HDMI de la carte : reçoit les pixels en parallèle (24 bits RGB + synchros HS, VS, DE) et produit le signal HDMI. Configurée par **I2C** au démarrage |
| `adv7513_config.vhd` + `i2c_write3.vhd` (fournis) | envoient 32 écritures I2C (adresse `0x72`, registre, donnée) ; une écriture non acquittée (NACK) est recommencée |
| **PLL** | fabrique l'horloge pixel à partir des 50 MHz |
| `hdmi_generator.vhd` (fourni) | compteurs qui parcourent l'écran : coordonnées x, y et synchros |
| `hdmi_top.vhd` | top-level : PLL + configuration + générateur + **mire** (8 barres, dégradé de gris, cadre blanc) |

**Horloge pixel du 720p60** : 1650 × 750 points par image (zone visible 1280 × 720 + zones de synchronisation) × 60 images/s = **74,25 MHz**.

La PLL obtenue donne **74,242424 MHz** (= 50 × 49/33), soit 0,01 % d'écart (59,99 images/s), sans conséquence pour l'écran. La valeur exacte (50 × 297/200) demanderait un VCO à 1485 MHz, au-delà de ce que permet un FPGA de vitesse -7 en mode entier.

LEDs de diagnostic : **LED1** = PLL verrouillée, **LED2** = horloge pixel active (clignote), **LED0** = ADV7513 configuré (les 32 écritures I2C acquittées).

Affichage sur le PC grâce à un **boîtier de capture HDMI → USB** (MacroSilicon), vu comme une webcam :

```bash
v4l2-ctl --list-devices      # trouver le /dev/videoN du boîtier
ffplay -f v4l2 -input_format mjpeg -video_size 1280x720 -i /dev/videoN
```

Résultat : les 3 LEDs sont correctes et la **mire** s'affiche (1280×720, 60 images/s).

## Étape 3 : IP Sprites

IP **écrite par nous** (`sprites.vhd`), vérifiée en simulation (GHDL) avant d'être testée sur la carte.

### Carte des registres

| Adresse (octets) | Registre |
|---|---|
| `0x000 + 16×i` | position du sprite *i* : X (bits 15–0), Y (bits 31–16) |
| `0x004 + 16×i` | taille : largeur (15–0), hauteur (31–16) |
| `0x008 + 16×i` | couleur RGB (23–0), bit 31 = **visible** |
| `0x00C + 16×i` | réservé |
| `0x400` | `CTRL` : écrire 1 = **COMMIT** ; lecture bit 0 = commit en attente |
| `0x404` | `IRQ` : lecture = interruption en attente ; écrire 1 = acquittement |
| `0x408` | `IRQ_ENABLE` |
| `0x40C` | `FRAME_CNT` : nombre d'images depuis le reset |
| `0x410` | `BG_COLOR` : couleur du fond |

64 sprites × 4 mots = 1 Ko, comme demandé par le sujet ; les registres de contrôle sont placés juste après (espace total : 2 Ko).

### Choix de conception

- **Double tampon** : le HPS écrit dans des registres « shadow », puis écrit COMMIT. La copie vers les registres actifs a lieu au début du **blanking vertical** suivant (période où rien n'est dessiné) : l'image n'est jamais modifiée en cours d'affichage (pas de *tearing*).
- **Deux domaines d'horloge** (Avalon à 50 MHz, pixels à 74,25 MHz) : les signaux de contrôle (COMMIT, top « nouvelle image ») traversent par des **synchroniseurs à 2 bascules**, qui évitent la **métastabilité** ; les données des sprites ne sont copiées que lorsqu'elles sont stables (le logiciel ne les modifie pas pendant un COMMIT en attente). Dans le `.sdc`, `set_clock_groups -asynchronous` indique au Timing Analyzer que les deux horloges sont indépendantes.
- **Rendu en pipeline de 3 étages** : (1) pour les 64 sprites en parallèle, le pixel (x, y) est-il dans le rectangle ? (2) dans chaque groupe de 8, le sprite de plus petit numéro gagne ; (3) entre les groupes, le plus petit numéro gagne, sinon la couleur du fond. D'où `PIXEL_LATENCY => 3` pour `hdmi_generator`, qui retarde HS/VS/DE d'autant.
- Les bords droit et bas (`x + largeur`, `y + hauteur`) sont calculés **au moment du COMMIT**, pour éviter des additions dans le chemin critique des pixels.
- Une **interruption** est levée à chaque nouvelle image (pour le futur `read()` bloquant du jeu).

### Vérification

- **Simulation** : positions et bords exacts, priorité entre sprites, sprite invisible ignoré, rien d'affiché avant COMMIT, interruption et acquittement, déplacement d'un sprite.
- **Timing** : slack de **+9,8 ns** sur l'horloge pixel (période 13,47 ns) et de +16,4 ns sur l'horloge 50 MHz ; 51 chaînes de synchronisation reconnues.
- **Sur la carte**, en stand-alone : un module `sprite_demo.vhd` joue le rôle du HPS (il écrit 2 raquettes et une balle, puis déplace la balle à chaque interruption « nouvelle image »). Résultat : fond bleu nuit, deux raquettes, **balle qui rebondit**.

Remarque : la compilation stand-alone n'utilise que 1088 registres, car `sprite_demo` n'écrit que les sprites 0 à 2 avec des valeurs constantes. Quartus supprime les sprites jamais écrits (**propagation de constantes**). Avec le HPS, les 64 sprites seront conservés.

## Étape 3 bis : intégration dans le GHRD (en cours)

- Composant **Sprites** (`sprites_hw.tcl`) : esclave Avalon de 2 Ko, sortie d'**interruption**, conduit `video` (`pix_clk`, `pix_reset_n`, `pix_x`, `pix_y`, `pix_new_frame`, `pix_rgb`).
- Dans Platform Designer : `sprites_0` à l'adresse **`0x8000`–`0x87ff`** (donc `0xff208000` vu par l'ARM), interruption reliée à **`f2h_irq0`** (IRQ n°3 → SPI 43), conduit exporté (`sprites_0_video`). HDL généré.
- `hdmi_path.vhd` regroupe la PLL, la configuration I2C et le générateur, à placer dans le top-level à côté de `soc_system`.

Reste à faire : brancher `hdmi_path` dans le top-level, compiler, ajouter le nœud `sprites@ff208000` au device tree, écrire le driver (`read()` qui dort jusqu'à la prochaine image, comme dans l'annexe 1 du sujet), puis le jeu.

## Problèmes rencontrés (TP4)

| Problème | Cause | Solution |
|---|---|---|
| `encoder_0 : This module has no ports or interfaces` | Platform Designer avait gardé en mémoire une version **vide** du composant, créée pendant un essai avec le Component Editor | supprimer l'instance, fermer et rouvrir Platform Designer, l'ajouter à nouveau |
| `encoder_0.encoder must be exported` | conduit non exporté | double-clic dans la colonne *Export* |
| L'IP de la carte change à chaque démarrage | adresse attribuée par le DHCP du réseau de l'école | `ifconfig end0 \| grep inet` sur la carte avant chaque `scp` |
| `i2c_write3` introuvable | fichier absent du dépôt du sujet au départ | ajouté ensuite par le professeur dans `tp/assets` |
| Une ligne collée dans le `.qsf` (`-section_id Topset_global_assignment...`) | Quartus n'avait pas mis de retour à la ligne final ; et il **réécrit le `.qsf`** à la fermeture du projet | faire les réglages (fichiers, top-level) dans Quartus : *Project → Add/Remove Files* et *Assignments → Settings → General* |
| La carte affiche toujours l'ancien design | `.rbf` non régénéré après la compilation | comparer les heures du `.sof` et du `.rbf`, et les empreintes `md5sum` sur le PC et sur la carte |
| `ffplay` : boucle `VIDIOC_DQBUF: No such device` | le boîtier de capture s'est réinitialisé et a changé de numéro (`/dev/video0` → `/dev/video1`) | Ctrl+C, `v4l2-ctl --list-devices`, relancer avec le bon numéro |## Étape 2 : contrôleur HDMI en stand-alone

Projet Quartus séparé, `~/emb/tp4_hdmi`, **sans HPS** : si l'image ne s'affiche pas, le problème est forcément dans la partie HDMI.

| Élément | Rôle |
|---|---|
| **ADV7513** | puce émettrice HDMI de la carte : reçoit les pixels en parallèle (24 bits RGB + synchros HS, VS, DE) et produit le signal HDMI. Configurée par **I2C** au démarrage |
| `adv7513_config.vhd` + `i2c_write3.vhd` (fournis) | envoient 32 écritures I2C (adresse `0x72`, registre, donnée) ; une écriture non acquittée (NACK) est recommencée |
| **PLL** | fabrique l'horloge pixel à partir des 50 MHz |
| `hdmi_generator.vhd` (fourni) | compteurs qui parcourent l'écran : coordonnées x, y et synchros |
| `hdmi_top.vhd` | top-level : PLL + configuration + générateur + **mire** (8 barres, dégradé de gris, cadre blanc) |

**Horloge pixel du 720p60** : 1650 × 750 points par image (zone visible 1280 × 720 + zones de synchronisation) × 60 images/s = **74,25 MHz**.

La PLL obtenue donne **74,242424 MHz** (= 50 × 49/33), soit 0,01 % d'écart (59,99 images/s), sans conséquence pour l'écran. La valeur exacte (50 × 297/200) demanderait un VCO à 1485 MHz, au-delà de ce que permet un FPGA de vitesse -7 en mode entier.

LEDs de diagnostic : **LED1** = PLL verrouillée, **LED2** = horloge pixel active (clignote), **LED0** = ADV7513 configuré (les 32 écritures I2C acquittées).

Affichage sur le PC grâce à un **boîtier de capture HDMI → USB** (MacroSilicon), vu comme une webcam :

```bash
v4l2-ctl --list-devices      # trouver le /dev/videoN du boîtier
ffplay -f v4l2 -input_format mjpeg -video_size 1280x720 -i /dev/videoN
```

Résultat : les 3 LEDs sont correctes et la **mire** s'affiche (1280×720, 60 images/s).

## Étape 3 : IP Sprites

IP **écrite par nous** (`sprites.vhd`), vérifiée en simulation (GHDL) avant d'être testée sur la carte.

### Carte des registres

| Adresse (octets) | Registre |
|---|---|
| `0x000 + 16×i` | position du sprite *i* : X (bits 15–0), Y (bits 31–16) |
| `0x004 + 16×i` | taille : largeur (15–0), hauteur (31–16) |
| `0x008 + 16×i` | couleur RGB (23–0), bit 31 = **visible** |
| `0x00C + 16×i` | réservé |
| `0x400` | `CTRL` : écrire 1 = **COMMIT** ; lecture bit 0 = commit en attente |
| `0x404` | `IRQ` : lecture = interruption en attente ; écrire 1 = acquittement |
| `0x408` | `IRQ_ENABLE` |
| `0x40C` | `FRAME_CNT` : nombre d'images depuis le reset |
| `0x410` | `BG_COLOR` : couleur du fond |

64 sprites × 4 mots = 1 Ko, comme demandé par le sujet ; les registres de contrôle sont placés juste après (espace total : 2 Ko).

### Choix de conception

- **Double tampon** : le HPS écrit dans des registres « shadow », puis écrit COMMIT. La copie vers les registres actifs a lieu au début du **blanking vertical** suivant (période où rien n'est dessiné) : l'image n'est jamais modifiée en cours d'affichage (pas de *tearing*).
- **Deux domaines d'horloge** (Avalon à 50 MHz, pixels à 74,25 MHz) : les signaux de contrôle (COMMIT, top « nouvelle image ») traversent par des **synchroniseurs à 2 bascules**, qui évitent la **métastabilité** ; les données des sprites ne sont copiées que lorsqu'elles sont stables (le logiciel ne les modifie pas pendant un COMMIT en attente). Dans le `.sdc`, `set_clock_groups -asynchronous` indique au Timing Analyzer que les deux horloges sont indépendantes.
- **Rendu en pipeline de 3 étages** : (1) pour les 64 sprites en parallèle, le pixel (x, y) est-il dans le rectangle ? (2) dans chaque groupe de 8, le sprite de plus petit numéro gagne ; (3) entre les groupes, le plus petit numéro gagne, sinon la couleur du fond. D'où `PIXEL_LATENCY => 3` pour `hdmi_generator`, qui retarde HS/VS/DE d'autant.
- Les bords droit et bas (`x + largeur`, `y + hauteur`) sont calculés **au moment du COMMIT**, pour éviter des additions dans le chemin critique des pixels.
- Une **interruption** est levée à chaque nouvelle image (pour le futur `read()` bloquant du jeu).

### Vérification

- **Simulation** : positions et bords exacts, priorité entre sprites, sprite invisible ignoré, rien d'affiché avant COMMIT, interruption et acquittement, déplacement d'un sprite.
- **Timing** : slack de **+9,8 ns** sur l'horloge pixel (période 13,47 ns) et de +16,4 ns sur l'horloge 50 MHz ; 51 chaînes de synchronisation reconnues.
- **Sur la carte**, en stand-alone : un module `sprite_demo.vhd` joue le rôle du HPS (il écrit 2 raquettes et une balle, puis déplace la balle à chaque interruption « nouvelle image »). Résultat : fond bleu nuit, deux raquettes, **balle qui rebondit**.

Remarque : la compilation stand-alone n'utilise que 1088 registres, car `sprite_demo` n'écrit que les sprites 0 à 2 avec des valeurs constantes. Quartus supprime les sprites jamais écrits (**propagation de constantes**). Avec le HPS, les 64 sprites seront conservés.

## Étape 3 bis : intégration dans le GHRD (en cours)

- Composant **Sprites** (`sprites_hw.tcl`) : esclave Avalon de 2 Ko, sortie d'**interruption**, conduit `video` (`pix_clk`, `pix_reset_n`, `pix_x`, `pix_y`, `pix_new_frame`, `pix_rgb`).
- Dans Platform Designer : `sprites_0` à l'adresse **`0x8000`–`0x87ff`** (donc `0xff208000` vu par l'ARM), interruption reliée à **`f2h_irq0`** (IRQ n°3 → SPI 43), conduit exporté (`sprites_0_video`). HDL généré.
- `hdmi_path.vhd` regroupe la PLL, la configuration I2C et le générateur, à placer dans le top-level à côté de `soc_system`.

Reste à faire : brancher `hdmi_path` dans le top-level, compiler, ajouter le nœud `sprites@ff208000` au device tree, écrire le driver (`read()` qui dort jusqu'à la prochaine image, comme dans l'annexe 1 du sujet), puis le jeu.

## Problèmes rencontrés (TP4)

| Problème | Cause | Solution |
|---|---|---|
| `encoder_0 : This module has no ports or interfaces` | Platform Designer avait gardé en mémoire une version **vide** du composant, créée pendant un essai avec le Component Editor | supprimer l'instance, fermer et rouvrir Platform Designer, l'ajouter à nouveau |
| `encoder_0.encoder must be exported` | conduit non exporté | double-clic dans la colonne *Export* |
| L'IP de la carte change à chaque démarrage | adresse attribuée par le DHCP du réseau de l'école | `ifconfig end0 \| grep inet` sur la carte avant chaque `scp` |
| `i2c_write3` introuvable | fichier absent du dépôt du sujet au départ | ajouté ensuite par le professeur dans `tp/assets` |
| Une ligne collée dans le `.qsf` (`-section_id Topset_global_assignment...`) | Quartus n'avait pas mis de retour à la ligne final ; et il **réécrit le `.qsf`** à la fermeture du projet | faire les réglages (fichiers, top-level) dans Quartus : *Project → Add/Remove Files* et *Assignments → Settings → General* |
| La carte affiche toujours l'ancien design | `.rbf` non régénéré après la compilation | comparer les heures du `.sof` et du `.rbf`, et les empreintes `md5sum` sur le PC et sur la carte |
| `ffplay` : boucle `VIDIOC_DQBUF: No such device` | le boîtier de capture s'est réinitialisé et a changé de numéro (`/dev/video0` → `/dev/video1`) | Ctrl+C, `v4l2-ctl --list-devices`, relancer avec le bon numéro |