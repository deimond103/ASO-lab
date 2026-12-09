#### 1. Fitxa de Context del Lab 2 (ASO — FIB UPC)

Aquest document resumeix el **Lab 2: Application Management** d'Administració de Sistemes Operatius (ASO), dissenyat per desplegar programari sobre el sistema base Debian instal·lat al Lab 1.

* **Objectiu final:** Dominar els dos grans paradigmes d'instal·lació de programari a Linux: la instal·lació de binaris llestos per executar (tant via paquets del sistema com binaris precompilats externs) i la compilació manual des del codi font.


* **Els 4 nivells d'instal·lació treballats:**
1. Gestió de paquets `.deb` a baix nivell amb `dpkg`.


2. Gestió automatitzada de repositoris i dependències amb `apt`, incloent-hi el desplegament d'un entorn gràfic complet (X-Window + Desktop Environment).


3. Desplegament de binaris precompilats externs a `/opt` i coexistència de múltiples versions (`PATH` i enllaços).


4. Compilació i instal·lació des del codi font amb l'estàndard GNU (`./configure`, `make`, `make install`).




* **Prerequisits assumits (Secció 2.2):** Descàrrega de fitxers des de servidors web (`wget`), manipulació d'arxius empaquetats i comprimits (`tar` amb `.tar`, `.tar.gz`, `.tar.bz2`), creació d'enllaços durs i simbòlics (`ln` vs `ln -s`) i funcionament de la variable d'entorn `PATH`.


* **Convenció del guió:** `$` indica execució com a usuari normal; `#` indica privilegis de superusuari (`root` o `sudo`).



---

#### 2. Anàlisi Profunda: Què volen que aprenguis (Enfocament d'Examen)

A diferència del Lab 1 (centrat en l'arrencada i l'emmagatzematge), el Lab 2 avalua la capacitat d'administrar l'ecosistema de programari d'un servidor Linux sense trencar-ne l'estabilitat. De cara a l'examen pràctic, els professors busquen que dominis **cinc competències clau**:

1. **Gestió de dependències i diferència entre *runtime* i capçaleres (`-dev`):** Entendre que els binaris moderns usen biblioteques dinàmiques compartides. Per *executar* un programa només cal la biblioteca compilada (p. ex. `libncurses6`), però per *compilar-ne* un de nou des del codi font calen els fitxers de capçalera (`.h`), que Debian separa en paquets acabats en `-dev` (p. ex. `libncurses-dev`).


2. **Jerarquia entre `dpkg` i `apt`:** Saber que `apt` és un *front-end* d'alt nivell que resol dependències i descarrega paquets dels repositoris, però per sota sempre crida a `dpkg`. A l'examen has de saber instal·lar un `.deb` a mà, diagnostiar un error de dependències no satisfetes, diferenciar entre desinstal·lar (`remove`) i purgar configuracions (`purge`), i reparar paquets trencats amb `dpkg-reconfigure`.


3. **Arquitectura modular de l'entorn gràfic UNIX:** Distingir clarament les capes del subsistema gràfic: el servidor base (**X.org / X11**), el gestor de finestres (**Window Manager**), el gestor d'inici de sessió (**Display Manager**, controlat com a servei per `systemctl`) i l'entorn d'escriptori complet (**Desktop Environment**).


4. **Convivència de versions i resolució de rutes (`PATH` i `/opt`):** Saber instal·lar programari que no ve als repositoris oficials sense col·lidir amb les versions del sistema, controlant quin executable s'invoca mitjançant la variable `PATH`, enllaços simbòlics a `/usr/local/bin` o l'eina `update-alternatives`.


5. **Cicle de compilació C/UNIX i principi de mínim privilegi:** Interioritzar el flux `./configure --prefix=...` $\rightarrow$ `make` $\rightarrow$ `sudo make install`, entenent per què la configuració i la compilació s'han de fer com a usuari normal i només el bolcat final als directoris del sistema requereix `root`.



---

#### 3. Conceptes Teòrics Clau

##### Paquets Debian (`.deb`) i Dependències

Instal·lar programari consisteix essencialment a copiar els fitxers de l'aplicació als directoris adequats i, opcionalment, ajustar-ne els paràmetres de configuració.

* **Dependències:** Són biblioteques o altres paquets que han d'estar instal·lats prèviament perquè la nova aplicació funcioni.


* **Estructura d'un `.deb`:** Internament és un arxiu `ar` (similar a un `tar.gz`) que empaqueta binaris, biblioteques, fitxers de configuració, pàgines de manual (`man`), documentació i les metadades de dependències amb altres paquets.



##### L'Entorn Gràfic UNIX: X-Window (X11)

El sistema **X-Window** (X11 o X) és un protocol per mostrar gràfics i proporcionar un marc base per construir interfícies gràfiques (GUI), sent **X.org** la seva implementació habitual a Linux.

* **Model Client/Servidor:** El **Servidor X** (local o remot per xarxa) rep peticions de sortida gràfica (finestres) dels **programes client** (les aplicacions) i els retorna les entrades dels perifèrics (teclat, ratolí).


* **Window Manager (WM):** Controla la ubicació, mida i aparença de les finestres (p. ex. `kwin`, `gnome-shell`, `xfwm4`, `openbox`).


* **Display Manager (DM):** Pantalla gràfica d'inici de sessió que valida usuari i contrasenya (fa la funció de `getty` i `login` als terminals de text). És un servei del sistema gestionat amb `systemctl`.


* **Desktop Environment (DE):** Proporciona una experiència unificada (icones, barres d'eines, fons, aplicacions pròpies) integrant un WM, un DM i una biblioteca gràfica (`GTK+` o `QT`).



| Desktop Environment | Window Manager | Display Manager | Biblioteca Gràfica |
| --- | --- | --- | --- |
| **GNOME** | `gnome-shell` | GDM | GTK+ |
| **KDE** | `Kwin` | SDDM | QT |
| **XfCE** | `Xfwm4` | LightDM | GTK+ |
| **LXDE** | `Openbox` | LXDM | QT |



##### Repositoris APT, Metapaquets i Jerarquia de Directoris

* **Repositoris (`/etc/apt/sources.list`):** Origens locals o remots d'on `apt` descarrega els `.deb` i els índexs de dependències.


* **Metapaquets (`tasks`):** Paquets agrupadors que no contenen programari propi, sinó una llista de dependències per instal·lar d'un sol cop conjunts complets (com un entorn d'escriptori sencer: `task-<entorn>-desktop`).


* **Rutes estàndard per a aplicacions:** `/usr/bin` per a paquets gestionats per Debian, `/opt` per a programari precompilat extern autocontingut (ex. `/opt/java1.25`) i `/usr/local` com a prefix per defecte del programari compilat manualment per l'administrador.



---

#### 4. Flux de Procés Pas a Pas (Pipeline del Lab)

1. **Instal·lació manual amb `dpkg` (Apartat 2.4.1):**
* Descarregar el paquet `make_4.4.1-2_amd64.deb` des de `[https://asoserver.ac.upc.edu/aso_public/](https://asoserver.ac.upc.edu/aso_public/)` amb `wget` i instal·lar-lo amb `dpkg -i <fitxer.deb>`.


* Descarregar `lynx` i `lynx-common` del servidor d'ASO; provar d'instal·lar primer només `lynx` per observar l'error de dependència, instal·lar `lynx-common` per resoldre-ho i verificar executant `lynx`.




2. **Configuració d'APT i instal·lació de X-Window (Apartat 2.4.2):**
* Configurar `/etc/apt/sources.list` amb la línia `deb [http://ftp.es.debian.org/debian/](http://ftp.es.debian.org/debian/) stable main non-free contrib` i actualitzar l'índex local amb `# apt update`.


* Instal·lar el servidor X base amb `# apt install x-window-system`.


* Cercar els metapaquets d'escriptori disponibles (`apt list` / `grep` / `apt search`) i instal·lar-ne un (p. ex. `task-xfce-desktop`, `task-kde-desktop` o `task-gnome-desktop`).


* Conèixer `# dpkg-reconfigure <paquet>` per regenerar la configuració d'un paquet (com el servidor X) si es malmet.




3. **Preparació de l'entorn de compilació i neteja de cau (Apartat 2.4.3):**
* Instal·lar el compilador C, les capçaleres estàndard i el navegador: `# apt install gcc libc6-dev firefox`.


* Alliberar l'espai dels fitxers `.deb` descarregats executant `# apt clean`.




4. **Instal·lació de binaris precompilats: Java multi-versió (Apartat 2.4.4):**
* Descarregar `openjdk-25_linux-x64_bin.tar.gz` de `aso_public/java`, descomprimir amb `tar` i moure el directori resultant a `/opt/java1.25`.


* Verificar la instal·lació executant `/opt/java1.25/bin/java -version`.


* Instal·lar la versió 21 des dels repositoris amb `sudo apt install openjdk-21-jre` i comprovar quina versió respon per defecte a `java -version`.


* Configurar la variable `PATH` o crear enllaços simbòlics (`ln -s`) perquè totes dues versions siguin accessibles directament mitjançant les comandes `java1.25` i `java1.21`.




5. **Compilació i instal·lació des del codi font: `moon-buggy` (Apartat 2.5):**
* Descarregar `moon-buggy-1.1.0.tar.gz` del directori `sources` del servidor web d'ASO i descomprimir-lo dins `$HOME/src`.


* Revisar `README` / `INSTALL` i executar `./configure --prefix=/usr/local/moon-buggy`.


* Diagnosticar l'error de biblioteques que falten (`ncurses`), localitzar el paquet de desenvolupament (`-dev`) amb `apt search` i instal·lar-lo.


* Tornar a executar `./configure --prefix=/usr/local/moon-buggy`, compilar amb `$ make` (com a usuari normal) i instal·lar al destí final amb `$ sudo make install`.


* Verificar l'execució de `moon-buggy`, netejar els fitxers objecte temporals de compilació (`make clean`) i identificar la regla per desinstal·lar (`make uninstall`).





---

#### 5. Inventari d'Eines, Comandes i Fitxers Crítics

| Categoria | Comandes / Fitxers del Lab 2 | Funció principal |
| --- | --- | --- |
| **Prerequisits i Sistema** | `wget`, `tar` (`-tf`, `-xf`, `-xzf`, `-xjf`), `ln`, `ln -s`, `$PATH` | Descarregar d'HTTP/HTTPS, llistar/extreure arxius comprimits, crear enllaços durs/simbòlics i definir rutes d'executables |
| **Paqueteria Baix Nivell** | `dpkg` (`-i`, `-r`, `-P`, `-l`, `-L`, `-c`), `dpkg-reconfigure` | Instal·lar, desinstal·lar, purgar, inspeccionar i reconfigurar paquets `.deb` individuals |
| **Gestor APT** | `apt update`, `apt upgrade`, `apt install`, `apt search`, `apt list`, `apt info`, `apt clean`, `apt autoclean` | Actualitzar índexs, cercar/instal·lar paquets amb dependències, consultar metadades i netejar la memòria cau |
| **Compilació C/GNU** | `./configure --prefix=...`, `make`, `make install`, `make clean`, `make uninstall` | Verificar entorn/biblioteques, compilar codi font, instal·lar binaris, netejar temporals i revertir instal·lació |
| **Fitxers i Directoris Clau** | `/etc/apt/sources.list`, `/opt/`, `/usr/local/`, `$HOME/src`, `Makefile`, `INSTALL`, `README` | Configuració de repositoris, allotjament de binaris externs/compilats i guies/regles de construcció |



---

#### 6. Recull Complet d'Exercicis i Preguntes del Guió (`?`)

Aquestes són totes les preguntes, taules i comprovacions explícites del PDF que convé tenir resoltes i documentades al teu repositori Git:

* **2.2 Prerequisits (Before you start):**
* Quina comanda permet descarregar fitxers d'un servidor web?
* Com es llista el contingut d'un fitxer `tar`? Què canvia si està comprimit amb `gzip`?
* Com s'extreu un fitxer `.tar`, un `.tar.gz` i un `.tar.bz2`?
* Com es crea un *hardlink* i com es crea un *softlink* (enllaç simbòlic)?
* Quina utilitat té la variable d'entorn `PATH`?


* **2.4.1 Instal·lació manual amb `dpkg` (Taula 2.2):**
* Completar la **Taula 2.2** amb opcions i arguments de `dpkg` per a: *Install* (`-i`), *Uninstall*, *Purge*, *List installed packages* i *List files in a package*.
* Quina diferència hi ha entre desinstal·lar (*uninstall*) i purgar (*purge*) un paquet?
* Quina comanda has fet servir per instal·lar `lynx` i com has resolt la dependència `lynx-common`?


* **2.4.2 Gestió amb `apt` i X-Window:**
* Quina comanda (i paràmetres) actualitza tots els paquets instal·lats a la versió més recent?
* Quines comandes has fet servir per: instal·lar `x-window-system`, llistar tots els paquets disponibles, filtrar els que comencen per `task` (usant `grep` i el caràcter d'inici de línia `^`), filtrar el patró `task-[flavor]-desktop`, cercar escriptoris amb `apt search` i instal·lar l'escriptori triat?


* **2.4.3 Eines de compilació i neteja:**
* Llistar les comandes per instal·lar `gcc`, `libc6-dev` i `firefox`.
* Què fa exactament la comanda `apt clean` i en què es diferencia d'`apt autoclean`?


* **2.4.4 Binaris precompilats (Java 1.25 i 1.21):**
* Quines comandes has utilitzat per descomprimir `openjdk-25_linux-x64_bin.tar.gz`, en quin directori s'ha extret i com l'has mogut a `/opt/java1.25`?
* Quines comandes has fet servir per aconseguir que `java1.25` i `java1.21` es puguin invocar directament des de qualsevol ruta?


* **2.5 Instal·lació des del codi font (`moon-buggy`):**
* Quina comanda has usat per descomprimir el codi font dins `$HOME/src`?
* Quins paràmetres has passat a `./configure` per instal·lar-lo a `/usr/local/moon-buggy`?
* Quin error reporta `./configure`, quin n'és el motiu i com l'has solucionat (quin paquet `-dev` has instal·lat)?
* Quina comanda del `Makefile` esborra els fitxers temporals de compilació i quin argument permet desfer tota la instal·lació?





Ja tens el bolcat complet a punt per copiar-lo al teu repositori o a altres xats; quan vulguis començar la pràctica amb la màquina virtual, digues-m'ho i anem pas a pas resolent cada apartat i documentant les respostes.
