Aquest examen (**Tardor 25-26**, 1h 50 min) toca tots els 6 laboratoris, però **el pes gros recau en la recuperació de sistema del Lab 1 (3,5 punts)** i l'administració clàssica de paquets/usuaris/backups (2,5 punts), deixant fora les parts més complexes del Lab 5 (`rsync`/snapshots) i del Lab 6 (RDS i Serverless).

## Mapa de l'examen d'una ullada

| Exercici | Pes | Lab(s) | Objectiu principal | Eines / Conceptes clau |
| --- | --- | --- | --- | --- |
| **1. Núvol (AWS)** | **1,5 pts** | Lab 6 | Desplegar web en EC2 restringit a xarxa UPC i pujar captura | EC2 (`t3.small`, Ubuntu 24.04), Security Group (`147.83.0.0/16`), `lighttpd`, `sftp` |
| **2. Recuperació SO** | **3,5 pts** | Lab 1 + 5 | Arrencar disc ja instal·lat però sense GRUB, afegir partició `btrfs` i DHCP | GParted (`F2`), `gdisk`, `mkfs.btrfs`, `/etc/fstab`, `chroot`, `grub-install`, `passwd`, `/etc/network/interfaces` |
| **3. Usuaris i Backups** | **2,5 pts** | Lab 2, 4, 5 | Arreglar error d'`apt`/`sudo`, crear usuaris + carpeta compartida i fer backup de `/etc` | `apt`, `visudo`, `useradd`/`groupadd`, bit SGID (`chmod g+s`), `find -mtime -7` + `tar -czf` |
| **4. Compilació App** | **1,5 pts** | Lab 2 | Clonar i compilar `2048.cpp` des de GitHub i instal·lar-lo a `/usr/local/games` | `git`, eines de compilació C++ (`g++`/`cmake`/`make`), treballar com a `aso` |
| **5. Script Bash** | **1,0 pt** | Lab 3 | Script de quotes: espai dins de `/home` vs. fitxers propis fora de `/home` | `/etc/passwd`, `du`, `find`, format estricte amb `:`

 |

---

## Desglossament ràpid per bloc

* **Ex 1 — AWS EC2 (1,5 pts):** Crear una `t3.small` amb **Ubuntu 24.04** en subxarxa pública, comprovar si hi ha res al port 80, instal·lar `lighttpd`, crear `/var/www/html/index.html` amb HTML exacte (`Examen ASO`), limitar l'entrada del port 80 **només a `147.83.0.0/16**` i enviar captura per `sftp` a `asoserver.pc.ac.upc.edu:submit`.
* **Ex 2 — Recuperació del sistema a Virtech (3,5 pts):** Plantilla `examASO_2025_12` que entra en bucle d'arrencada. Des de GParted Live: descobrir les particions existents i punts de muntatge, configurar `swap` a `fstab`, crear una partició nova ($\ge 3\text{ GB}$) en `btrfs` muntada a `/backups`, reparar **GRUB** via `chroot`, canviar contrasenyes d'`aso` i `root`, i deixar la xarxa en DHCP permanent sense reiniciar.
* **Ex 3 — Administració i Backup (2,5 pts):** Actualitzar paquets i resoldre un error provocat en instal·lar `sudo`, donar permisos totals de `sudo` a `aso`, crear `stu1`/`stu2`/`stu3` al grup `students`, muntar `/shared` amb herència automàtica de grup, i fer un *one-liner* de `tar.gz` a `/backups` amb els fitxers de `/etc` modificats els últims 7 dies i data `YYYYMMDD-HHMM`.
* **Ex 4 — Compilació des de font (1,5 pts):** Com a usuari `aso`, instal·lar `git`, clonar `2048.cpp`, instal·lar les dependències/compilador necessaris, compilar-lo i instal·lar-lo a `/usr/local/games` (requereix signatura del professor).
* **Ex 5 — Script d'ocupació de disc (1,0 pt):** Variante directa del `disk-usage.sh` del Lab 3: per a cada usuari amb `HOME` dins `/home`, imprimir `User:Home directory:Mida home directory:Ocupació externa a /home` (requereix signatura del professor).



---

## Trampes i detalls crítics d'aquest examen

* **NO descomprimeixis l'`aso-install` a l'Ex 2:** El disc ja té el sistema instal·lat; només li falta el GRUB. Si el tornes a bolcar, t'ho carregues tot.
* **Bucle d'arrencada a Virtech:** Cal picar **`F2`** repetidament en iniciar la VM per triar el DVD-ROM (GParted).
* **Canvi de servidor i teclat:** El servidor d'examen és **`asoserver.pc.ac.upc.edu`** (no el del lab) i si el teclat surt americà, `# loadkeys es`.
* **Validació automàtica estricta a l'Ex 1:** El contingut d'`index.html` ha de ser exacte al caràcter i el nom de la captura ha de ser `NomCognoms_IPPública.png` (sense espais, extensió `.png` en minúscules). A la contrasenya d'`sftp`, el `00` són dues `O` majúscules (`AssOOssa31`).
* **Error intencionat a l'Ex 3.1:** L'enunciat ja avisa que `apt install sudo` **fallarà** (clàssic: o el `sources.list` està trencat/apunta a CD-ROM, o has entrat amb `su` sense `-` i falta `/usr/sbin` al `$PATH`, o falta `apt update`).
* **Obligatori usar `aso` a l'Ex 4:** Si compiles o clones com a `root`, et posen un 0 a tot l'exercici.



Com vols fer el simulacre: ataquem els exercicis per ordre des de l'**Ex 1**, o anem directes al bloc gros (**Ex 2**) i me'ls vas responent tu com si estiguessis al laboratori mentre jo faig de corrector?
