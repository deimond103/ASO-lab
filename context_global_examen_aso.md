# Context Global d'Examen — ASO (FIB UPC)

> **Propòsit d'aquest document:** Context mestre per enganxar a l'inici de nous xats d'IA durant els exàmens de prova i l'examen pràctic d'Administració de Sistemes Operatius (ASO). Defineix exactament l'entorn, el temari cobert als 6 laboratoris, les eines explicades i les trampes habituals.

---

## 0. Instruccions per a la IA (Perfil i Entorn)

* **Assignatura:** Administració de Sistemes Operatius (ASO) — FIB UPC.
* **Entorn principal (Labs 1–5):** Màquina virtual **Debian/Linux (Intel x86-64, UEFI/GPT)** sobre **OpenNebula** (`virtech.fib.upc.edu`), disc virtual `/dev/sda` (~30 GB), usuari base `aso` amb `sudo`, accés per consola VNC o SSH. Servidor intern de recursos: `https://asoserver.ac.upc.edu/` (sovint requereix `wget --no-check-certificate`).
* **Entorn Cloud (Lab 6):** **AWS Academy Learner Lab** (Vocareum, regió `us-east-1`, sessió de 4h, rol IAM fix `LabRole`, clau SSH `vockey` / `labuser.pem`).
* **Com has de respondre:** Ves directe al gra, amb comandes exactes llestes per copiar, verificacions curtes i avisant de possibles *edge cases*. Cenyir-te a les eines i mètodes vistos als 6 labs (no proposis eines externes com Ansible, Docker, Terraform o ZFS si no es demanen).
* **Convenció:** `$` = usuari normal; `#` = `root` / `sudo`.

---

## 1. Mapa Global del Temari (Els 6 Labs)

| Lab | Títol | Focus Principal | Eines / Serveis Clau |
| :--- | :--- | :--- | :--- |
| **Lab 1** | Installation of the OS | Instal·lació manual Debian, arrencada UEFI/GPT, xarxa, `systemd`, SSH | `gdisk`, `mkfs`, `mount -B`, `chroot`, `grub-install`, `ip`, `systemctl`, `journalctl`, `blkid` |
| **Lab 2** | Application Management | Gestió de paquets, X11, binaris externs (`/opt`) i compilació C | `dpkg`, `apt`, `tar`, `ln -s`, `$PATH`, `./configure`, `make`, `make install` |
| **Lab 3** | Scripts | Automatització en Bash, usuaris invàlids/inactius i quotes de disc | Bash (`case`, `shift`, bucles), `find`, `ps`, `last`/`lastlog`, `du`, `awk`, `.bash_profile` |
| **Lab 4** | User Management | Cicle de vida d'usuaris, matriu de grups, baixes segures, `sudo` | `vipw`/`vigr`, `useradd`, `chsh`, `chmod` (SGID), `umask`, `xargs -0`, `visudo`, `asosh` |
| **Lab 5** | Backups | Polítiques, partició `btrfs` blindada, `tar` incremental i `rsync` | `mkfs.btrfs`, `remount,ro/rw`, `tar --newer`, `sha512sum`, `rsync` (`--delete`, `--backup-dir`, `--link-dest`) |
| **Lab 6** | Cloud públic (AWS) | Contrast IaaS+DBaaS (WordPress) vs. Serverless (Web + API) | EC2, RDS (MariaDB), Security Groups, S3, API Gateway, Lambda (Python), IAM (`LabRole`) |

---

## 2. Síntesi Tècnica per Laboratori

### Lab 1: Instal·lació del SO, Arrencada, Xarxa i `systemd`
* **Cadena d'arrencada:** Firmware **UEFI** $\rightarrow$ taula **GPT** $\rightarrow$ partició **ESP** (`EF00`, **FAT32/`vfat`** muntada a `/boot/efi`) $\rightarrow$ **GRUB** (`/boot/grub/grub.cfg`) $\rightarrow$ Kernel + `/etc/fstab` (per **UUID**) $\rightarrow$ PID 1 (**`systemd`**).
* **Particionament tipus (`/dev/sda`):** `sda1` (512M, `EF00`, `vfat`, `/boot/efi`), `sda2` (10G+, `8304`, `ext4`, `/`), `sda3` (6G, `8300`, `ext4`, `/usr/local`), `sda4` (7G, `8302`, `ext4`, `/home`), `sda5` (4G, `8200`, `swap`), `sda6` (espai lliure reservat per al Lab 5). Refrescar amb `partprobe /dev/sda`.
* **Instal·lació via `chroot`:**
  1. Muntar `/` a `/linux` **primer**, després crear subcarpetes i muntar `boot/efi`, `usr/local`, `home`.
  2. Bolcar sistema base en *pipe*: `wget --no-check-certificate -O- <URL> | tar xJf -`.
  3. *Bind mounts* obligatoris: `for i in /dev /dev/pts /proc /sys /run; do mount -B $i /linux/$i; done`.
  4. Configurar `/linux/etc/fstab`, entrar amb `chroot /linux`, reconfigurar *locales*/teclat (`dpkg-reconfigure`), instal·lar GRUB (`grub-install --target=x86_64-efi /dev/sda && update-grub`), canviar contrasenyes (`passwd`), sortir, `umount -R /linux` i reiniciar.
* **Efímer vs. Persistent:**
  * *Xarxa efímera:* `ip link set dev <IF> up`, `ip address add <IP>/24 dev <IF>`, `ip route add default via <GW>`, `dhclient <IF>`.
  * *Xarxa persistent:* `/etc/network/interfaces` (`static` o `dhcp`) aplicat amb `ifdown`/`ifup`, i DNS a `/etc/resolv.conf`.
  * *Discs:* `blkid` per passar `/etc/fstab` a `UUID="..."` (validar amb `mount -a` o `findmnt --verify`). `tune2fs -i 28d /dev/sda2` per intervals de `fsck`.
* **Sistema i Serveis:** Maquinari (`lspci`, `lsusb`, `dmesg`, `free`), bàners (`/etc/issue` pre-login, `/etc/motd` post-login), privilegis (`usermod -a -G sudo aso` requereix re-login), `systemctl` (`status`, `cat`, `list-dependencies`, `start/stop/restart`, `enable/disable`, `mask`) i `journalctl` (`-u`, `--since`, `-n`, `--disk-usage`).

---

### Lab 2: Gestió d'Aplicacions i Compilació
* **Paqueteria Debian (`.deb`):**
  * **`dpkg` (baix nivell, NO resol dependències):** `-i` (instal·lar), `-r` (desinstal·lar conservant configs), `-P` (purgar tot incloent configs), `-l` (llistar instal·lats), `-L` (fitxers d'un paquet), `dpkg-reconfigure <paquet>`.
  * **`apt` (alt nivell, usa `/etc/apt/sources.list`):** `update`, `upgrade`, `install`, `search`, `list`, `info`, `clean` (esborra tota la cau de `.deb`) vs. `autoclean` (només versions obsoletes).
* **Entorn Gràfic X11:** Model Client/Servidor (**X.org**). Capes: **WM** (finestres: `xfwm4`, `kwin`, `gnome-shell`, `openbox`), **DM** (login gràfic com a servei `systemd`: `LightDM`, `SDDM`, `GDM`, `LXDM`), **DE** (escriptori complet via metapaquets `task-<entorn>-desktop`).
* **Binaris externs (`/opt`) i multi-versió:** Ex. Java 25 descomprimit a `/opt/java1.25` convivint amb `openjdk-21-jre` d'`apt`. Gestió d'accés amb `$PATH` o enllaços simbòlics (`ln -s`) a `/usr/local/bin/java1.25` i `java1.21`.
* **Compilació des de codi font (estàndard GNU):**
  1. Descomprimir a `$HOME/src`.
  2. `./configure --prefix=/usr/local/<app>` (com a usuari normal). Si falla una llibreria (ex. `ncurses` a `moon-buggy`), instal·lar el paquet de capçaleres **`-dev`** (ex. `libncurses-dev`).
  3. `make` (usuari normal) $\rightarrow$ `sudo make install` (només per escriure al sistema).
  4. Manteniment: `make clean` (esborra temporals) i `make uninstall` (desinstal·la).

---

### Lab 3: Bash Scripting d'Administració
* **Processament d'arguments:** Validar `$#`, iterar amb `while [ $# -gt 0 ]`, `case $1 in` i consumir paràmetres amb `shift` (doble `shift` si l'opció porta argument com `-t 2d` o `-g users`).
* **Bases d'identitat:** `/etc/passwd` (`usuari:x:UID:GID:GECOS:HOME:shell`, camps separats per `:`) i `/etc/group`. Filtrar sempre amb ancoratge `grep "^$user:"` per evitar falsos positius.
* **Script 1 (`BadUsers.sh`):**
  * *Sense opcions:* Usuaris sense fitxers propis al seu `$home` (`find "$home" -type f -user "$user" | wc -l`).
  * *`-p` (dimonis):* Exclou els qui tenen processos actius (`ps -u "$user" --no-headers 2>/dev/null | wc -l`).
  * *`-t <període>` (inactius, ex. `2d`, `4m`):* Sense processos actius **I** sense *login* recent (`last` / `lastlog`) **I** sense fitxers modificats dins el període (`find ... -mtime`).
* **Script 2 (`disk-usage.sh [-g group] <space_limit>`):**
  * Calcula l'espai d'usuari **a tot el sistema (`/`)** (no només `/home`), gestionant `2>/dev/null` i evitant virtuals (`/proc`, `/sys`).
  * Conversió d'unitats (`K`, `M`, `G`) a unitat base per comparar amb `-gt`.
  * Si supera el límit, afegeix avís a `~/.bash_profile` amb instruccions clares per eliminar-lo.
  * Amb `-g <group>`, filtra membres (grup primari + secundaris) i mostra total individual + total del grup.

---

### Lab 4: Gestió d'Usuaris, Permisos i Seguretat
* **Entorn i Perfils:** `/etc/skel` (plantilla per a nous `HOME`), `export PATH=$PATH:/usr/local/bin`, personalització del *prompt* amb `PS1`.
* **Creació manual vs. automàtica:**
  * *Manual:* `vipw` (`/etc/passwd`), `vigr` (`/etc/group`), `vipw -s` (`/etc/shadow`) — eviten *race conditions* bloquejant el fitxer. Crear `HOME`, copiar `/etc/skel`, ajustar `chown -R` i `chmod`, `passwd`/`chage`, `chfn`, `chsh`.
  * *Automàtica:* `useradd` / `adduser`.
* **Matriu de Grups i Herència Automàtica:**
  * Assignar grups primaris/secundaris perquè `teachers` vegi tothom, `students` vegi tothom menys `teachers`, `admin` només el seu grup i `asoXX` ningú.
  * **Clau d'herència:** Bit **SGID** als directoris (`chmod g+s <dir>`) perquè els fitxers nous heretin el grup del directori + **`umask 002`** (o adient) perquè heretin permisos d'escriptura/lectura de grup.
* **Desactivació i Baixa Segura:**
  1. Bloquejar accés canviant la *shell* a `/usr/local/bin/failed-login.sh` (amb `+x` i afegit a `/etc/shells`).
  2. Cercar fitxers de l'usuari a tot `/` (incloent `/tmp`, `/var/mail`, `cron`/`at`), fer-ne *backup* i esborrar-los gestionant espais als noms (`find / -user "$u" -print0 | xargs -0 ...` o `find ... -exec ...`).
* **Mínim Privilegi i *Hardening*:**
  * *Shell* restringida `asosh`: restringir permisos del binari perquè només l'usuari `asosh` (o el seu grup) el pugui executar.
  * `sudo` via `visudo` (`/etc/sudoers`): `%admin ALL=(ALL:ALL) ALL` i `%teachers` acotat a l'script de baixes i `/usr/local/teachers/bin/*`.
  * **Desactivar `root`:** Només després de comprovar que `admin` pot fer `sudo` correctament.

---

### Lab 5: Còpies de Seguretat (`tar` i `rsync`)
* **Política i Blindatge de `/backup`:**
  * Copiar `/home`, `/etc`, `/root` (NO `/tmp`, `/proc`, `/sys`, binaris recuperables). Nivells: 0 (Full), 1/2 (Incremental).
  * Partició pròpia formatada amb `mkfs.btrfs`, permisos `chmod 700 /backup` (`root:root`).
  * Muntada sempre en només lectura (`ro` a `/etc/fstab`); canvi dinàmic al vol: `mount -o remount,rw /backup` $\rightarrow$ fer còpia $\rightarrow$ `mount -o remount,ro /backup`.
* **Còpies amb `tar`:**
  * Data al nom: `$(date +%Y%m%d)`. Exclusions: `--exclude-from=<fitxer>`.
  * **No comprimir** (`-z`/`-j`/`-J`) en backups crítics: un sol bit corromput invalida tota la resta del flux; sense comprimir es pot saltar el bloc malmès.
  * **Integritat:** `sha512sum fitxer.tar > fitxer.tar.asc` i verificar amb `sha512sum -c fitxer.tar.asc`. Comparar contra disc: `tar -df`.
  * **Incremental (`--newer`):** Crear un fitxer marca amb `touch` **abans** d'iniciar el `tar` (evita perdre fitxers modificats durant la còpia). **Limitació:** `tar --newer` no registra fitxers esborrats (reapareixen en restaurar). Restaurar sempre en ordre: Nivell 0 $\rightarrow$ Inc 1 $\rightarrow$ Inc 2.
* **Còpies amb `rsync` sobre SSH:**
  * Requereix `openssh-server` i `PermitRootLogin yes` a `/etc/ssh/sshd_config` + `systemctl restart ssh`.
  * Opcions base: `rsync -avz -e ssh` (`-a` archive, `-v` verbose, `-z` compressió en trànsit).
  * **Barra `/` final:** `rsync /origen /desti` crea `/desti/origen`; `rsync /origen/ /desti/` copia el *contingut* d'`origen` dins `desti`.
  * **Mirall exacte:** Afegir `--delete` (esborra al destí el que ja no és a l'origen). Excloure: `--exclude='*.txt'`.
  * **Incremental Invers:** `--backup --backup-dir=<dir_datat>` manté `complet` al dia i mou fitxers vells/esborrats a carpetes datades.
  * ***Snapshots* amb *Hard Links*:** `cp -al` + `rsync` té un defecte (si canvien permisos d'un fitxer, s'altera l'inode compartit i modifica *snapshots* antics). **`rsync --link-dest=../backup.1`** ho resol creant un inode nou si canvien metadades o contingut. Inspecció d'inodes: `ls -i` i `stat`.

---

### Lab 6: Cloud Públic (AWS)
* **Arquitectura 1 — IaaS + DBaaS (WordPress):**
  * **EC2:** Ubuntu Server `t3.micro`, parell de claus `vockey` (`ssh -i labuser.pem ubuntu@<IP>`, amb `chmod 400 labuser.pem`). Security Group: obrir **22 (SSH)** i **80 (HTTP)**. Instal·lar `apache2`, `php`, `libapache2-mod-php`, `php-mysql`, `mysql-client`.
  * **RDS:** MariaDB (plantilla Sandbox). Security Group: obrir **3306 (MySQL/Aurora)** des d'EC2. Connectar des d'EC2 (`mysql -h <ENDPOINT> -P 3306 -u admin -p`) i crear BD/usuari `wordpress`.
  * **WordPress:** Descarregar a `/var/www/html` (`wget https://wordpress.org/latest.tar.gz -O- | sudo tar -xzvf -`). A `wp-config.php`, posar credencials, endpoint RDS, *salts* i SSL obligatori: `define('MYSQL_CLIENT_FLAGS', MYSQLI_CLIENT_SSL);`.
* **Arquitectura 2 — Serverless (S3 + API Gateway + Lambda):**
  * **Lambda:** Python 3.x, Execution Role **`LabRole`**, retornar JSON amb capçalera CORS `'Access-Control-Allow-Origin': '*'`. Prémer **Deploy**.
  * **API Gateway:** HTTP API integrada amb Lambda, ruta `GET /random`, stage `$default` $\rightarrow$ copiar *Invoke URL*.
  * **S3:** Crear *bucket* únic, desbloquejar accés públic, pujar `index.html` (amb `fetch("<INVOKE_URL>/random")`), activar **Static website hosting** i aplicar **Bucket Policy** de lectura pública (`s3:GetObject` per `"Principal": "*"`).

---

## 3. Trampes Clàssiques d'Examen (Red Flags)

1. **Ordre de muntatge a `/linux` (Lab 1):** Muntar `/dev/sda2` a `/linux` *abans* de crear `/linux/boot/efi`, `/linux/home`, etc., o quedaran ocults.
2. **`su` sense `-` a Debian (Lab 1):** Sense `su -` no es carrega `/sbin` ni `/usr/sbin` al `$PATH` i `dpkg`/`apt` fallen.
3. **Canvis de grup (Lab 1 & 4):** `usermod -a -G` no s'aplica fins a fer *logout* i *login* complet.
4. **Certificat d'`asoserver` (Lab 1 & 2):** Usar sempre `wget --no-check-certificate`.
5. **Noms de fitxer amb espais en Bash (Lab 3 & 4):** Mai fer `for f in $(find ...)`; usar `find ... -print0 | xargs -0` o `find ... -exec ... \;`.
6. **Grup primari vs. secundari (Lab 3 & 4):** Un usuari pot pertànyer a un grup només pel seu GID a `/etc/passwd` (no apareix a `/etc/group`). Usar `id -Gn "$user"` o comprovar tots dos fitxers.
7. **Desactivar `root` (Lab 4):** No bloquejar `root` sense haver testejat abans `sudo` des d'un usuari d'`admin`.
8. **Condició de cursa i esborrats a `tar --newer` (Lab 5):** Usar fitxer marca `touch` creat *abans* del backup, i saber que els fitxers esborrats reapareixen en restaurar.
9. **Barra `/` final i `--delete` a `rsync` (Lab 5):** Una barra mal posada amb `--delete` pot buidar un directori destí.
10. **Inodes compartits en *snapshots* (Lab 5):** `cp file_c file_a` sobreescriu l'inode compartit (cal `cp --remove-destination`); `cp -al` corromp permisos històrics (cal `rsync --link-dest`).
11. **Pressupost AWS Academy (Lab 6):** En acabar les 4h, EC2 s'atura sol però **RDS segueix encès** consumint crèdit; aturar-lo/eliminar-lo manualment.