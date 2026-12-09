## 1. Fitxa de Context del Lab 4 (ASO — FIB UPC)

Aquest document resumeix el **Lab 4: User Management** d'Administració de Sistemes Operatius (ASO), centrat en el cicle de vida complet dels comptes d'usuari, el control d'accés basat en grups i la delegació segura de privilegis en un sistema Linux.

* **Objectius oficials:** Crear nous comptes d'usuari i modificar-ne les propietats; desactivar i eliminar comptes d'usuari de manera segura.


* **Blocs estructurals del laboratori:**
1. Entorn de sessió i perfils de Bash (`PATH`, `PS1`, `/etc/skel`).
2. Creació manual d'usuaris i grups a baix nivell (`vipw`, `vigr`, `/etc/shadow`, `chown`, `chmod`, `chfn`, `chsh`).
3. Creació automatitzada (`useradd`/`adduser`) i disseny d'una jerarquia de permisos per grups amb herència automàtica.
4. Desactivació, còpia de seguretat, eliminació completa de fitxers escampats pel sistema i script d'automatització.
5. Usuaris especials amb *shell* restringida (`asosh`) i delegació granular amb `sudo` (`/etc/sudoers`) fins a desactivar `root`.




* **Prerequisits assumits (Secció 4.2):** Coneixement dels fitxers de bases de dades d'usuaris, contrasenyes i grups; assignació de UIDs; comandes per canviar propietaris i permisos de fitxers i directoris de forma recursiva.


* **Connexió amb labs anteriors:** Reutilitza el *scripting* en Bash del Lab 3 (creació de scripts de gestió i baixes d'usuari) i fa referència a la *shell* restringida `asosh` del Lab 2.



---

## 2. Anàlisi Profunda: Què volen que aprenguis (Enfocament d'Examen)

De cara a l'examen pràctic d'ASO, aquest laboratori és un dels més importants perquè combina administració pura, seguretat i *scripting*. Els professors busquen que dominis **cinc competències fonamentals**:

1. **Anatomia real d'un compte d'usuari (per què fer-ho a mà abans que automàtic):** El nucli (*kernel*) no entén de noms, només d'enters (**UID** / **GID**). Fer la creació manual t'obliga a interioritzar que un compte no és una sola línia, sinó la sincronització entre les bases de dades (`/etc/passwd`, `/etc/group`, `/etc/shadow`), el bloqueig contra condicions de cursa (`vipw`/`vigr`), l'esquelet inicial (`/etc/skel`), el directori `HOME` i la seva propietat/permisos.


2. **Arquitectura de permisos per grups i herència automàtica (clàssic d'examen):** L'exercici de `teachers`, `students`, `admin` i `asoXX` avalua si saps dissenyar una matriu d'accés només jugant amb **grups primaris i secundaris**, sense haver d'anar tocant permisos fitxer a fitxer. La clau és combinar el bit especial **SGID** als directoris (per heretar el grup) amb una **`umask`** adequada (per heretar els permisos de grup als fitxers nous).


3. **Baixes segures, integritat de fitxers i *edge cases* de Bash:** Eliminar un usuari no és fer `rm -rf /home/usuari`. Un usuari pot tenir fitxers fora del seu `HOME` (`/tmp`, `/var/mail`, treballs `cron`/`at`, cues d'impressió). A l'examen avaluen que sàpigues desactivar el compte *abans* d'esborrar res, fer un *backup* complet cercant per UID/propietari i gestionar el parany clàssic dels **noms de fitxer amb espais** (usant `-print0` amb `xargs -0`, o bé `-exec` de `find`).


4. **Principi de mínim privilegi i *hardening* (eliminar `root`):** A Linux mai s'hauria de treballar com a `root` directament. El lab t'ensenya dues estratègies complementàries:


* **Aïllament mitjançant *shell* dedicada (`asosh`):** Permetre tasques administratives concretes (com `shutdown`) restringint tant la *shell* del compte com els permisos d'execució del binari perquè cap altre usuari el pugui llançar directament.


* **Delegació granular amb `sudo`:** Configurar `/etc/sudoers` de forma segura amb `visudo` (per evitar errors de sintaxi que bloquegin el sistema) diferenciant privilegis totals (`admin`) de privilegis acotats a un script o directori (`teachers`).




5. **Detalls crítics i punts d'atenció a Debian per a la pràctica:**
* **Fitxers de perfil i comandes al guió:** El PDF anomena `/etc/bash_profile` i `vipws`; a Debian, el perfil global de login acostuma a ser `/etc/profile` (o `/etc/bash.bashrc` per a no-login) i l'edició segura de `/etc/shadow` es fa amb `vipw -s`. Convindrà verificar l'estat real de la teva VM quan fem la pràctica.


* **Rutes de `/etc/shells`:** En crear `/usr/local/bin/failed-login.sh`, cal assegurar-se que el *shebang* (`#!/usr/bin/bash` vs `#!/bin/bash`) existeixi realment al sistema, que tingui permisos `+x` i que la ruta absoluta consti a `/etc/shells`.


* **Regla d'or abans de tancar `root`:** No desactivar mai el compte `root` sense haver verificat abans en una sessió real que un usuari d'`admin` pot escalar privilegis amb `sudo`.





---

## 3. Conceptes Teòrics Clau

### Comptes d'Usuari, UID i Bases de Dades

* **Identificació al nucli:** El *kernel* identifica cada usuari mitjançant un enter únic anomenat **UID** (*User Identifier*).


* **Bases de dades del sistema:** Associen cada UID amb un nom textual (*username*), el camí al directori personal (`HOME`), el nom complet i l'intèrpret de comandes (*shell*). Un usuari ha de pertànyer com a mínim a un grup (grup primari) i opcionalment a múltiples grups secundaris per segmentar privilegis.


* **Separació de contrasenyes (`/etc/shadow`):** Per motius de seguretat, les contrasenyes xifrades (*hashes*) i els seus paràmetres d'expiració/política no es guarden a la base de dades pública d'usuaris (`/etc/passwd`, llegible per tothom), sinó al fitxer protegit `/etc/shadow`.



### Entorn d'Usuari i Perfils de Bash

* **Seqüència de càrrega en *login* interactiu:** En iniciar sessió, Bash executa primer la configuració global (`/etc/bash_profile` segons el guió) per definir l'entorn comú (com el `PATH`) i després el fitxer personal de l'usuari (`~/.bash_profile`) per personalitzacions individuals (`PATH`, *prompt*, etc.).


* **Plantilla d'entorn (`/etc/skel`):** Directori que conté els fitxers de configuració base que s'han de copiar al `HOME` de cada usuari nou en el moment de crear-lo.


* **Exportació de variables:** La comanda interna `export` (p. ex. `export PATH=$PATH:/usr/local/bin`) modifica la variable i la fa heretable pels processos fills de la *shell*.



### Gestió Segura de Baixes, *Shells* Especials i `sudo`

* **Bloqueig vs. Eliminació:** Desactivar un compte (invalidant la contrasenya o canviant la *shell* per un script informatiu com `failed-login.sh` registrat a `/etc/shells`) és un pas previ obligatori de seguretat abans de moure o esborrar dades.


* **Inventari de rastres d'un usuari:** Una baixa completa implica revisar bústies de correu (*mailboxes*), cues d'impressió, tasques programades (`cron` i `at`), tots els fitxers propietat de l'usuari repartits per tot l'arbre de directoris i, finalment, les entrades a les bases de dades d'usuaris i grups.


* **Delegació amb `sudo`:** Permet que usuaris o grups concrets executin comandes específiques amb privilegis de superusuari segons les regles definides a `/etc/sudoers`, evitant compartir o utilitzar directament el compte `root`.



---

## 4. Flux de Procés Pas a Pas (Pipeline del Lab)

1. **Configuració de l'entorn base i *prompt* (Apartat 4.4):**
* Modificar la plantilla de `~/.bash_profile` a `/etc/skel` per assegurar que `PATH` inclou `/usr/local/bin` mitjançant `export PATH=$PATH:/usr/local/bin`.
* Personalitzar la variable del *prompt* (`PS1`) perquè per a l'usuari `aso` mostri el format: `aso: CWD date $` (on `date` té format `dia/mes hora:minut`).


2. **Creació manual dels usuaris del grup de laboratori (Apartat 4.5):**
* Planificar els paràmetres (UID, Username, HOME, Shell, Groups) a la Taula 4.1 per a cada membre del grup, assignant-los al grup `admin`.
* Afegir les entrades manualment amb `vipw` (usuaris) i `vigr` (grups), provant què passa en obrir dues sessions simultànies de `vipw`.
* Mantenir els comptes desactivats mentre dura el procés de creació.
* Crear manualment els directoris `HOME`, copiar el contingut de `/etc/skel` i ajustar propietari, grup i permisos.
* Assignar contrasenyes i gestionar els paràmetres de `/etc/shadow`; completar metadades amb `chfn` i `chsh`.


3. **Creació automàtica i política d'accés per grups (Apartat 4.6):**
* Crear amb `useradd`/`adduser` els comptes de professors (`emorancho`, `rserral`), estudiants (`student`) i 4 grups de laboratori (`asoXX`).
* Dissenyar l'assignació de grups per complir la matriu d'accés:
* **Teachers:** accés de grup a tots els fitxers de tots els usuaris definits.
* **Students:** accés de grup a tots els fitxers de tots els usuaris excepte professors.
* **Administrators:** accés de grup només als fitxers del seu propi grup.
* **Other users (`asoXX`):** cap accés de grup a fitxers de cap grup.


* Configurar l'herència automàtica de permisos i grup als directoris (permisos especials de directori + `umask`).


4. **Còpia de seguretat, desactivació i baixa automatitzada (Apartat 4.7):**
* Crear l'script `/usr/local/bin/failed-login.sh` (missatge d'avís + `read`), donar-li permisos d'execució i afegir-ne la ruta completa a `/etc/shells`.
* Desactivar un usuari `asoXX` assignant-li aquesta *shell* amb `chsh` i verificar que no pot entrar.
* Dissenyar les comandes de cerca, *backup* i eliminació global de fitxers d'un usuari gestionant noms amb espais (`find`, `xargs`).
* Programar un script unificat que, donat un *username*, faci el *backup* de tots els seus fitxers, els elimini i li canviï la *shell* a `/usr/local/bin/failed-login.sh`.


5. **Usuari especial restringit `asosh` (Apartat 4.8):**
* Crear l'usuari `asosh` amb contrasenya i configurar la seva entrada perquè en fer *login* executi únicament la *shell* restringida `asosh`.
* Ajustar els permisos del binari `asosh` per impedir que qualsevol altre usuari del sistema el pugui executar directament.


6. **Configuració de `sudo` i desactivació de `root` (Apartat 4.9):**
* Editar `/etc/sudoers` amb `visudo` perquè:
* Els membres del grup `admin` puguin executar totes les comandes com a superusuari.
* Els usuaris del grup `teachers` puguin executar l'script de baixa d'usuaris de l'apartat 4.7 i tots els binaris dins `/usr/local/teachers/bin`.


* Verificar el funcionament provant d'executar `vipw` mitjançant `sudo`.
* Un cop validat l'accés administratiu del grup `admin`, desactivar el compte `root` perquè no s'hi pugui iniciar sessió.





---

## 5. Inventari d'Eines, Comandes i Fitxers Crítics

| Categoria | Comandes / Fitxers del Lab 4 | Funció principal |
| --- | --- | --- |
| **Bases de Dades i Edició Segura** | `vipw`, `vigr`, `vipws` (o `vipw -s`), `/etc/passwd`, `/etc/group`, `/etc/shadow` | Emmagatzematge i edició amb bloqueig segur d'usuaris, grups i contrasenyes |
| **Entorn i *Shells*** | `export`, `PATH`, `PS1`, `umask`, `/etc/bash_profile`, `~/.bash_profile`, `/etc/skel`, `/etc/shells` | Configuració de l'entorn de sessió, variables heretables, plantilles de `HOME` i *shells* vàlides |
| **Creació i Modificació d'Usuaris** | `useradd`, `adduser`, `chfn`, `chsh`, `passwd` / `chage` | Alta automatitzada, canvi d'informació personal, canvi de *shell* i gestió de paràmetres de contrasenya |
| **Permisos i Cerca de Fitxers** | `chown`, `chgrp`, `chmod` (incloent SGID), `find` (`-exec`), `xargs` | Assignació de propietat/permisos, herència en directoris i localització/*backup*/esborrat segur amb espais |
| **Privilegis i Seguretat** | `sudo`, `visudo`, `/etc/sudoers`, `shutdown`, `asosh`, `/usr/local/bin/failed-login.sh` | Delegació granular de privilegis, *shell* restringida d'administració i bloqueig informatiu de comptes |



---

## 6. Recull Complet d'Exercicis i Preguntes del Guió (`?`)

Aquest és el llistat íntegre de totes les qüestions, taules i scripts demanats al PDF per documentar-los al teu repositori Git:

* **4.2 Prerequisits (*Before you start*):**
* En quins fitxers es defineixen les bases de dades d'usuaris, contrasenyes i grups?
* Com es poden assignar/mapejar els UIDs per a nous usuaris?
* Quines comandes es fan servir per canviar els propietaris i els permisos d'un fitxer? I de tots els fitxers d'un directori?


* **4.4 Perfil i entorn d'usuari:**
* Analitzar i explicar com funciona la comanda `export PATH=$PATH:/usr/local/bin`.
* Quins canvis has aplicat a la variable `PATH`?
* En quina variable d'entorn es defineix el *prompt*?
* Quins canvis has aplicat a la variable del *prompt* perquè mostri `aso: CWD date $` (amb data `day/month hour:minute`)?


* **4.5 Creació manual d'usuaris:**
* **Taula 4.1:** Definir UID, Username, HOME directory, Shell i Groups per a User 1 i User 2 (dins el grup `admin`).
* Quina diferència hi ha entre usar `vipw` i editar la base de dades directament amb `vi`? (Prova d'obrir dues sessions `vipw` simultànies).
* Quins grups has creat i quins usuaris en formen part?
* Com es pot desactivar un compte d'usuari perquè no pugui fer *login*?
* Quines comandes i paràmetres has utilitzat per canviar el propietari del directori `HOME`?
* Quines comandes has fet servir per canviar els permisos dels fitxers?
* Quins riscos de seguretat comporta desar la contrasenya a la base de dades d'usuaris (`/etc/passwd`)?
* Quina comanda permet editar de forma segura el fitxer `/etc/shadow`?
* Quin significat tenen els paràmetres de contrasenya definits a `/etc/shadow`?
* Quina comanda es pot utilitzar per modificar aquests paràmetres de contrasenya?


* **4.6 Creació automàtica i permisos de grup:**
* Justificar els noms d'usuari i directoris escollits per a `emorancho`, `rserral`, `student` i els quatre `asoXX`, i estructurar els grups segons la matriu de visibilitat (Teachers, Students, Administrators, `asoXX`).
* Com es poden configurar els permisos d'un directori perquè els fitxers creats dins seu heretin automàticament els permisos/grup? (*Hint*: permisos de directori a nivell de grup i `umask`).


* **4.7 Eliminació i desactivació d'usuaris:**
* Quina comanda (o comandes) pots utilitzar per fer una còpia de seguretat de tots els fitxers d'un usuari? (*Hint*: `xargs`).
* Quin problema hi ha amb els fitxers que contenen espais al nom i com es resol? (*Hint*: opcions de `xargs` o `-exec` de `find`).
* Quina comanda pots fer servir per cercar tots els fitxers d'un usuari i eliminar-los?
* Com pots comprovar que el compte `asoXX` ha quedat desactivat amb `/usr/local/bin/failed-login.sh`?
* Quin és el contingut complet de l'script que, donat un *username*, fa el *backup* de tots els seus fitxers, els esborra i li canvia la *shell* pel script anterior?


* **4.8 Usuaris especials (`asosh`):**
* Crear el compte `asosh` amb contrasenya adequada.
* Quin conjunt de permisos requereix l'aplicació `asosh` per evitar que qualsevol usuari la pugui executar directament?
* Quins són els valors adequats per a l'entrada d'`asosh` a la base de dades d'usuaris?


* **4.9 `sudo` i desactivació de `root`:**
* Quins canvis cal fer a `/etc/sudoers` perquè `admin` pugui executar-ho tot com a superusuari i `teachers` pugui executar l'script de baixa d'usuaris i tots els binaris dins `/usr/local/teachers/bin`? (Verificar amb `vipw`).
* Quins passos cal seguir per desactivar definitivament el compte `root`?





Quan vulguis posar-te amb la màquina virtual a resoldre aquest Lab 4, per quin bloc prefereixes arrencar: les preguntes prèvies i l'entorn (4.2–4.4), la creació manual o directament el disseny de la matriu de grups i l'script de baixes?
