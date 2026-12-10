# LAB 1
En aquest LAB es fa tot el tema de instalacio..: Dels que he fet per a repassar per el examen es el que mes he mirat. Es clau pillarlo

___
### Part 1 (intalacio inicial):

Per fer la practica he començat fent el que demanen. Triar el llenguatge catalan i anar fent.. S'obre una UI basica i ara toca començar a fer coses amb la terminal per fer la instalacio del nou SO.

lspci -> Es el llistat de controladores i interficies interns conctades a al VM (un llistat d'un huevo de coses, models de les maquines i tot)
lsusb -> Son les coses conectades als USB (el root hub)
dmesg -> Et mostra el nom real dels lspci en el /dev !

STA standard -> Aixo de fer servir sd[a-z]?

### 1.4.2 
Ara ens introdueixen a `gdisk`... la IA diu que primer mire el size de la memoria RAM amb `free -h`.
Despres per fer servir gdisk fem `gdisk /dev/sda` per accedir a la eina per fer la particio! Aqui ens ha de sortir lo de command(? help).

gdisk tutorial:

- p: mostrar las taules
- o: per borra la taula de particions(buidar el GUID de GPT) per fer noves particions
- n: crear nova particio

>Per fer servir "n" hi han moltes coses a fer... Perimer ens pregunta el numero, podem deixarho en default per que es fa en ordre, despres first Sector: el deixem en default. Desres el Last Sector, que es fer un +x{K,M,G}... on x el el valor i diem que volem, si GB, MB...

Ara al fer el p veurem tot com toca si seguim el que ens diuen. !!!! RECORDA FER W PER GUARDAR!

"partprobe" serveix per esegurarnos que s'ha refresvat el partition device.. per verificarho, fem "partprobe /dev/sda" i ja esta! (la ia tambe ha mencionat "lsblk /dev/sda".. pero no se el que fa del tot, mostra les partions)


##### Resum dels codis hexadecimals GPT (`gdisk`)

En una taula de particions **GPT**, cada partició té un identificador intern (GUID) que indica al firmware UEFI i al nucli de Linux quina funció té. L'eina `gdisk` resumeix aquests identificadors llargs en codis hexadecimals de 4 caràcters:

| Codi | Tipus de partició | Funció al sistema |
| --- | --- | --- |
| **`EF00`** | EFI System Partition (ESP) | Reserva l'espai (en format FAT32) on el firmware UEFI busca els carregadors d'arrencada `.efi` (com GRUB) en encendre la màquina. |
| **`8304`** | Linux x86-64 root (`/`) | Marca específicament la partició arrel del sistema operatiu per a arquitectura x86 de 64 bits. |
| **`8300`** | Linux filesystem (genèric) | Identifica qualsevol partició estàndard de dades Linux (com `/usr/local` o la futura `sda6`) pensada per contenir un sistema de fitxers com `ext4`. |
| **`8302`** | Linux `/home` | Indica que la partició està dedicada als directoris personals dels usuaris, separant les dades d'usuari dels binaris del sistema. |
| **`8200`** | Linux swap | Avisa el nucli que la partició no conté un sistema de fitxers muntable, sinó memòria d'intercanvi (*swap*) en cru. |


El seguent que hem de fer son el File systems del SO en les partricions que hem fet! per ferho farem:
```bash
// 1. Partició EFI (ESP): OBLIGATÒRIAMENT en FAT32 (vfat).
// El firmware UEFI només sap llegir sistemes FAT per carregar el bootloader GRUB.
mkfs -t vfat /dev/sda1

// 2. Particions de dades Linux: formatades en ext4 (estàndard de facto a Linux, amb journaling).
mkfs -t ext4 /dev/sda2   # Futura arrel (/)
mkfs -t ext4 /dev/sda3   # Futur /usr/local
mkfs -t ext4 /dev/sda4   # Futur /home

// 3. Àrea d'intercanvi (Swap): no porta sistema de fitxers, només s'inicialitza la capçalera swap.
mkswap /dev/sda5
```


Despres de aixo fem el wget anantlo a buscar en el serveraso... OJO, ens diu que s'ha expirat el certificat i que es not trusted... aixi que passem a fer que no verifiqui els certificats amb 1 flag:

```
cd /linux
wget --no-check-certificate -O- https://asoserver.ac.upc.edu/aso-install.tar.xz | tar xJf -
```
Abans de res el que hem de fer es fer el Bind-mount per els directoris aquests raros... Esta en el tutorial de AA_EXAMENS
```bash
for i in /dev /dev/pts /proc /sys /run; do
  mount -B $i /linux/$i
done
```
Ara passem a fer coses amb el **linux/etc/fstab** Per a acabar de configurar els dispositius!

```bash
#swap:
device none swap defaults 0 0

#root:
device / ext4 defaults 0 1

#others:

device mountpoint fstype defaults 0 2
```

### Config teclat
```
dpkg-reconfigure locales
dpkg-reconfigure console-data
dpkg-reconfigure keyboard-configuration
```

### Intsallacio final:
Ara ja anem al boot i fem boot del SO:
```
chroot /linux
grub-install --target=x86_64-efi /dev/sda
update-grub
```

Despres l'unic que falta es posar el usuari aso i fer un reboot:

```
passwd
passwd aso
exit
umount -R /linux
shutdown -r now
```
___

### Post Configuration
```
su root
...
exit

o
su -c "..."
```

#### Tunef:
(copy paste de apunts)
Cambiar la frecuencia de chequeo a 28 dias en /dev/sda2:

tune2fs -i 28d /dev/sda2

Pregunta: "What other parameters can be adjusted with tune2fs?"
Respuesta (algunos):
  -c N   numero maximo de montajes entre chequeos
  -i     intervalo de tiempo entre chequeos
  -L     etiqueta (label) del sistema de ficheros
  -m     porcentaje de bloques reservados para root
  -r     numero de bloques reservados
  -e     comportamiento ante errores (continue, remount-ro, panic)
  -U     UUID del sistema de ficheros
  -O     activar/desactivar caracteristicas (features)
  -o     opciones de montaje por defecto
  -l     listar el contenido del superbloque
  -j     anadir un journal (ext2 -> ext3)

Verificació: Executa tune2fs -l /dev/sda2 | grep -i "Check interval" i comprova que mostra 2419200 (4 weeks).Resposta ? del guió: Amb tune2fs també es pot ajustar el nombre màxim de muntatges abans d'un fsck (-c), el percentatge de blocs reservats per a root (-m), l'etiqueta del volum (-L), l'UUID (-U) o el comportament davant errors (-e).


#### menu LogIn i coses:
sudo blkid /dev/sda*
/etc/issue per el banner de login
/etc/motd per mail de contacte


#### IP manual i dinamica:

> es clabe eñ `ip -br a`
Manual:
```bash
# Reinicia la interfície i assigna IP, ruta per defecte i DNS
ip link set dev <IF> down
ip link set dev <IF> up
ip address add 10.4.X.Y/24 dev <IF>
ip route add default via 10.4.X.1
echo "nameserver 147.83.41.104" > /etc/resolv.conf

# Prova de connectivitat
ping -c 3 upc.edu
```

Recordatori de que /etc/resolv.conf te info del DNS

Automatica:
(aixo no me ha funcionat! Ns mirate la IA joanet)
sudo blkid /dev/sda*
```bash
# 1. Esborra la IP manual i comprova-ho
ip address del 10.4.X.Y/24 dev <IF>
ip address show

# 2. Configura IP estàtica a /etc/network/interfaces
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto <IF>
iface <IF> inet static
    address 10.4.X.Y
    network 10.4.X.0
    netmask 255.255.255.0
    gateway 10.4.X.1
EOF

# Aplica i verifica la configuració estàtica
ifdown <IF> && ifup <IF>
ping -c 2 upc.edu

# 3. Baixa la interfície i canvia a DHCP (Resposta ? final de 1.6.3)
ifdown <IF>
cat << 'EOF' > /etc/network/interfaces
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto <IF>
iface <IF> inet dhcp
EOF

ifup <IF>
```

#### Sudo 
```
apt update
apt install -y sudo
usermod -a -G sudo aso
```
S'ha de reiniciar ojo... Tencar i tornar a entarr amb exit 

### Systemd

systemctl list-units
systemctl list-units --all
systemctl list-units --type service
systemctl list-units --failed
systemctl status cron.service
systemctl cat ssh.service
systemctl list-dependencies ssh.service
systemctl show ssh.service
systemctl stop|start|restart|enabsudo blkid /dev/sda*le|disable <unidad>
systemctl edit <unidad>

journalctl --since "1 hr ago"
journalctl -n 20
journalctl --disk-usage
journalctl -u systemd-logind.service


...

### Canviar discos
Aixo m'ho he petat per que es una merda i al final es nomes fer un:
```bash
sudo blkid /dev/sda*
```
i de aqui treure els UUID per despres canviar el fstab:

```
# Exemple d'estructura (posa-hi els teus UUIDs reals de blkid)
UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  none        swap  defaults  0  0
UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  /           ext4  defaults  0  1
UUID="XXXX-XXXX"                             /boot/efi   vfat  defaults  0  2
UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  /usr/local  ext4  defaults  0  2
UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  /home       ext4  defaults  0  2
```
