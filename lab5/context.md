#### 1. Fitxa de Context del Lab 5 (ASO — FIB UPC)

Aquest document resumeix el **Lab 5: Backups** d'Administració de Sistemes Operatius (ASO), centrat en el disseny de polítiques de còpies de seguretat, la protecció del medi d'emmagatzematge i la implementació de diferents estratègies de còpia i restauració amb eines estàndard d'UNIX.

* **Objectiu oficial:** Aprendre a dissenyar i implementar còpies de seguretat utilitzant eines bàsiques d'UNIX (`tar` i `rsync`) per poder restaurar el sistema en un temps acceptable davant pèrdues de dades.
* **Blocs estructurals del laboratori:**
1. Disseny de polítiques i estratègies de *backup* (nivells, freqüències, selecció de directoris).
2. Preparació i blindatge de la partició de destí `/backup` en format `btrfs` amb muntatge dinàmic *read-only* / *read-write*.
3. Còpies locals completes i incrementals amb `tar`, exclusions, verificació d'integritat amb `sha512sum` i restauració total o parcial.
4. Còpies remotes per xarxa sobre SSH amb `rsync`: sincronització exacta, *backups* incrementals inversos i *backups* estil *snapshot* basats en *hard links*.


* **Prerequisits assumits (Secció 5.2):** Empaquetat i desempaquetat bàsic amb `tar`, comprensió del concepte de *hard link* i diferència entre copiar un fitxer (`cp file_a file_b`) i crear-ne un enllaç dur (`ln file_a file_b`).
* **Connexió amb labs anteriors:** Reutilitza el particionat i `/etc/fstab` (Lab 1), la gestió de dimonis SSH amb `systemctl` (Lab 1), l'ús de `tar` i enllaços durs (Lab 2), i l'automatització i modificació d'scripts en Bash (Lab 3 i Lab 4).



---

#### 2. Anàlisi Profunda: Què volen que aprenguis (Enfocament d'Examen)

A l'examen pràctic d'ASO, els professors no busquen només que sàpigues llançar un `tar` o un `rsync`, sinó que demostris criteri d'administrador de sistemes davant els riscos reals de pèrdua, corrupció o manipulació de dades. Avaluen **sis competències clau**:

1. **Criteri de política de còpies i selecció crítica:** Saber justificar què s'ha de copiar (dades d'usuari a `/home` i configuració a `/etc`, `/root`) i què seria un malbaratament d'espai i temps (fitxers temporals `/tmp`, binaris del sistema `/bin`, `/sbin` recuperables per paquets), així com adaptar els nivells (0, 1, 2) a la volatilitat de cada servei.
2. **Defensa en profunditat del repositori de *backups*:** Entendre que una còpia de seguretat només serveix si està protegida contra esborrats accidentals, *ransomware* o manipulacions: aïllament en partició pròpia (`btrfs`), permisos exclusius per a `root`, muntatge permanent en mode només lectura (`ro`) excepte durant la finestra d'escriptura (`remount,rw`), i verificació criptogràfica d'integritat (`sha512sum`).
3. **Les trampes ocultes del `tar` incremental (`--newer`):** Dominar dos problemes clàssics d'examen: la **condició de cursa temporal** (si agafes la data de modificació del propi fitxer `.tar` generat, perds els fitxers modificats *mentre* s'estava fent la còpia) i el **problema dels fitxers esborrats** (un `tar` incremental simple amb `--newer` només guarda altes i modificacions, de manera que en restaurar reapareixen fitxers que havien estat esborrats).
4. **Precisió sintàctica en `rsync` (la barra `/` final i `--delete`):** Distingir sense dubtar `rsync /origen /desti` de `rsync /origen/ /desti/`, saber que per defecte `rsync` no esborra fitxers al destí sense `--delete` i entendre el perill de combinar `--delete` amb una ruta equivocada.
5. **Mecànica d'inodes, *hard links* i metadades en *snapshots*:** Entendre per què combinar `cp -al` amb `rsync` trenca els permisos i propietaris històrics de les còpies antigues (perquè tots els enllaços durs apunten al mateix inode i comparteixen les seves metadades), i com `--link-dest` de `rsync` ho resol creant un inode nou quan canvien permisos o propietari.
6. **Lectura crítica d'scripts d'administració:** Saber completar, depurar i corregir petits errors de sintaxi o variables en scripts de *backup* automatitzats (com l'script d'incremental invers o `backup-script-snapshot.sh`).



---

#### 3. Conceptes Teòrics Clau

**Disseny de Polítiques i Estratègies de Backup**

* **Causes de pèrdua de dades:** Fallades de maquinari, errors de programari, acció humana (accidental o malintencionada) i desastres naturals.
* **Variables d'una política:** Selecció del suport físic (capacitat, cost, velocitat, disponibilitat, usabilitat i fiabilitat), selecció de rutes crítiques, freqüència segons variabilitat (bases de dades: diverses vegades al dia; servidor web: un cop al dia; altres sistemes de fitxers: setmanal), ubicació física (al laboratori s'usa el mateix disc per comoditat, però en producció és un punt únic de fallada inacceptable), temps de retenció i velocitat de recuperació.
* **Nivells de còpia:**
* **Nivell 0 (Completa / Full):** Copia tots els fitxers seleccionats. Restauració ràpida, però alt consum de temps, xarxa i disc.
* **Nivell 1, 2... (Incremental):** Copia només els fitxers creats o modificats des de l'última còpia de nivell igual o inferior. Redueix temps i mida de transferència, però complica i alenteix la restauració (cal aplicar la cadena completa en ordre).
* **Models típics:** *Setmanal* (Nivell 0 setmanal + Nivell 1 diari) vs. *Mensual* per a sistemes amb alta taxa de canvi (Nivell 0 mensual + Nivell 1 incremental setmanal + Nivell 2 incremental diari).



**Integritat vs. Compressió en Arxius `tar**`

* **Compressió (`-z`, `-j`, `-J`):** Tot i que estalvia espai, comprimir un arxiu `tar` compromet la recuperabilitat: un sol bit corromput al medi d'emmagatzematge invalida la descompressió de la resta del flux de dades, mentre que un `.tar` sense comprimir permet recuperar la resta de fitxers intactes saltant el bloc malmès.
* **Signatures d'integritat (`sha512sum`):** Genera un resum criptogràfic de 512 bits desat en un fitxer `.asc` que permet detectar qualsevol alteració posterior (accidental o maliciosa) de l'arxiu de còpia.

**Comparativa dels 4 Paradigmes de Còpia Treballats**

| Estratègia / Eina | Com funciona | Avantatge principal | Limitació o risc clau |
| --- | --- | --- | --- |
| **`tar` Incremental (`--newer`)** | Còpia Nivell 0 seguida de còpies incrementals amb fitxers modificats després d'una data/fitxer de referència. | Molt compacte en transferència i compatible amb qualsevol suport seqüencial. | No registra fitxers esborrats (reapareixen en restaurar) i exigeix restaurar tota la cadena en ordre. |
| **`rsync` Mirall (`--delete`)** | Sincronitza un directori destí perquè sigui un clon exacte de l'origen transferint només diferències. | Sempre tens una còpia llesta i immediata de l'estat actual sense empaquetar. | No manté històric: si un fitxer s'esborra o es corromp a l'origen, la còpia també es perd en sincronitzar. |
| **`rsync` Incremental Invers (`--backup-dir`)** | Manté l'última còpia com a completa (`complet`) i mou les versions antigues o esborrades a carpetes amb marca de temps. | La restauració de l'estat més recent és immediata (sense encadenar incrementals) i conserva l'històric de canvis. | Requereix gestionar la rotació i neteja periòdica dels directoris d'històric antics. |
| **`rsync` *Snapshot* (`--link-dest`)** | Crea múltiples directoris (`backup.0`..`backup.3`) que semblen còpies completes usant *hard links* per als fitxers no modificats. | Combina restauració immediata de qualsevol dia amb el consum d'espai d'un sistema incremental. | Només funciona en sistemes de fitxers que suportin *hard links* (no funciona sobre FAT32 o certes unitats de xarxa). |

**Hard Links, Inodes i `cp -al` vs. `rsync --link-dest**`

* Un nom de fitxer és només un punter (*hard link*) cap a un **inode**, que emmagatzema tant els punters als blocs de dades com les metadades (propietari, grup, permisos, marques de temps).
* Si `file_a` i `file_b` comparteixen inode, modificar el contingut o els permisos de `file_a` altera automàticament `file_b`.
* Sobreescriure amb `cp file_c file_a` reutilitza l'inode existent de `file_a` (alterant `file_b`), mentre que `cp --remove-destination file_c file_a` desvincula primer `file_a` i crea un inode nou (deixant `file_b` intacte).
* Per això, fer *snapshots* amb `cp -al backup.0 backup.1` seguit de `rsync` té un defecte greu: si un fitxer només canvia de permisos o propietari, `rsync` modifica l'inode in-situ i altera retroactivament els permisos de `backup.1`, `backup.2` i `backup.3`. L'opció `--link-dest=../backup.1` de `rsync` ho soluciona: només crea un *hard link* si tant el contingut com els atributs coincideixen; si canvien els permisos, crea un inode nou.



---

#### 4. Flux de Procés Pas a Pas (Pipeline del Lab)

1. **Preparació i blindatge de `/backup` (Apartat 5.4):**
* Crear una nova partició a l'espai lliure del disc, formatar-la amb `mkfs.btrfs`, crear `/backup`, muntar-la i restringir permisos (`chmod 700 /backup`, propietari `root:root`).
* Practicar el canvi dinàmic de mode d'accés sense desmuntar amb `mount -o remount,ro` i `mount -o remount,rw`, i configurar `/etc/fstab` perquè arrenqui sempre en `ro`.


2. **Còpies completes i incrementals amb `tar` (Apartats 5.5.1 – 5.5.3):**
* Generar una còpia completa de `/root` incorporant la data dinàmicament al nom mitjançant `$(date ...)`, aplicar un fitxer d'exclusions (`--exclude-from`) i signar l'arxiu amb `sha512sum` (`.asc`).
* Crear un fitxer marca de temps amb `touch` abans de la còpia, modificar `/root` (altes, edicions, `touch`) i fer un primer incremental amb `--newer`.
* Fer una segona ronda de canvis incloent-hi l'**esborrat** de fitxers creats a l'etapa anterior, llançar un segon incremental i signar-lo.
* Verificar contingut contra el directori original (`tar -d`) i integritat de l'arxiu (`sha512sum -c`).
* Simular desastre reanomenant `/root` a `/root.old`, restaurar en ordre cronològic (Complet $\rightarrow$ Inc 1 $\rightarrow$ Inc 2), observar la reaparició dels fitxers esborrats i restaurar només un subdirectori concret.


3. **Configuració d'accés remot per a `rsync` (Apartat 5.6.1):**
* Instal·lar i activar `openssh-server`, habilitar `PermitRootLogin yes` a `/etc/ssh/sshd_config`, reiniciar el servei SSH i assignar contrasenya a `root`.


4. **Sincronització i incremental invers amb `rsync` (Apartats 5.6.2 – 5.6.3):**
* Executar `rsync -avz /root -e ssh root@localhost:/backup/rsync-backup/` i comprovar el comportament en esborrar fitxers, l'ús de `--delete`, `--exclude='*.txt'` i l'efecte de la barra `/` final a l'origen.
* Completar i executar l'script d'incremental invers (`--backup --backup-dir`), verificant com les versions antigues i els fitxers esborrats es desplacen als directoris datats mentre `complet` reflecteix l'estat vigent.


5. ***Snapshots* amb *hard links* i restauració (Apartat 5.6.4):**
* Experimentar amb `ln`, `stat`, `ls -i`, `chmod` i `cp --remove-destination` sobre dos fitxers enllaçats.
* Descarregar i configurar `backup-script-snapshot.sh` (des de `aso_public` del servidor web), executar-lo 4 vegades fent canvis intermedis per generar `backup.0`..`backup.3`, inspeccionar-ne el consum real d'espai amb `du` i restaurar `/root` des de `backup.0`.





---

#### 5. Inventari d'Eines, Comandes i Fitxers Crítics

| Categoria | Comandes / Fitxers del Lab 5 | Funció principal |
| --- | --- | --- |
| **Partició i Muntatge** | `gdisk` / `fdisk`, `mkfs.btrfs`, `mount -o remount,ro`, `mount -o remount,rw`, `chmod 700`, `/etc/fstab` | Crear partició `btrfs`, protegir `/backup` en mode només lectura i automatitzar el muntatge a l'arrencada. |
| **Empaquetat (`tar`)** | `tar -cvf`, `tar -xvf`, `tar -df`, `--newer`, `--exclude-from`, `-z` / `-j` / `-J`, `date +...` | Crear còpies completes i incrementals per data, excloure rutes, comparar diferències i restaurar selectivament. |
| **Integritat** | `sha512sum <fitxer> > <fitxer>.asc`, `sha512sum -c <fitxer>.asc` | Generar i verificar empremtes digitals SHA-512 per detectar manipulacions o corrupció. |
| **Xarxa i SSH** | `apt install openssh-server`, `systemctl restart ssh`, `passwd`, `/etc/ssh/sshd_config` (`PermitRootLogin yes`) | Habilitar el túnel xifrat SSH per a transferències remotes amb `rsync` com a `root`. |
| **Sincronització (`rsync`)** | `rsync -avz -e ssh`, `--delete`, `--exclude`, `--backup --backup-dir`, `--link-dest` | Sincronitzar directoris locals/remots, mantenir històrics inversos i generar *snapshots* deduplicats. |
| **Inodes i Espai** | `ln`, `stat`, `ls -i`, `cp -al`, `cp --remove-destination`, `du -sh`, `touch` | Inspeccionar inodes i comptadors de *hard links*, manipular marques de temps i mesurar l'espai real ocupat. |



---

#### 6. Recull Complet d'Exercicis i Preguntes del Guió (?)

Aquestes són totes les preguntes explícites (`?`) i tasques pràctiques del guió del Lab 5 ordenades per secció, llestes per anar resolent-les pas a pas:

* **5.4 Partició `/backup`:**
1. Quines comandes has fet servir per crear la partició, formatar el sistema de fitxers (`btrfs`), muntar la partició i canviar els permisos del directori `/backup`?
2. Què has de fer perquè aquesta nova partició es munti automàticament en mode només lectura (`ro`) en arrencar el sistema?


* **5.5.1 Còpies completes amb `tar`:**
3. Com pots incloure automàticament la data al nom del fitxer de *backup* usant `date` i `$()`?
4. Quina comanda has utilitzat per fer la còpia completa de `/root`?
5. Quina opció has d'afegir a `tar` si vols comprimir el fitxer de *backup*?
6. Per què no és recomanable, en termes de seguretat/fiabilitat, comprimir l'arxiu de *backup*?
7. Quina opció/comanda has afegit a `tar` per excloure els fitxers llistats al fitxer d'exclusions?
8. Com has utilitzat `sha512sum` per generar la signatura `.asc`?
* **5.5.2 Còpies incrementals amb `tar`:**
9. Quina comanda has utilitzat per fer la primera còpia incremental?
10. Quin problema potencial té fer servir el mateix fitxer de còpia completa per obtenir la data de referència del següent incremental (tenint en compte que el *backup* triga un temps a fer-se), i com ho pots solucionar?
11. Quina comanda has utilitzat per crear la segona còpia incremental?
12. Com pots verificar que el contingut del *backup* coincideix amb el directori original?
13. Com pots verificar amb `sha512sum` la integritat del *backup* (que no s'ha modificat des de la seva creació)?
* **5.5.3 Restauració d'un `tar`:**
14. En quin ordre has de restaurar els tres fitxers de còpia (completa i les dues incrementals) per obtenir el resultat desitjat?
15. Quines comandes has utilitzat per a la restauració completa?
16. Què ha passat amb els fitxers que havies esborrat abans de la segona còpia incremental?
17. Com pots detectar que hi ha fitxers que han estat esborrats, i en quin moment s'eliminaran realment dels *backups*?
18. Quines comandes has utilitzat per recuperar només un fragment (un subdirectori concret) del *backup*?
* **5.6.1 – 5.6.2 `rsync` per xarxa i còpies completes:**
19. Quins passos són necessaris per instal·lar, activar i configurar el servidor SSH (incloent-hi `PermitRootLogin yes`)?
20. Quin és el significat de les opcions `-avz` passades a `rsync`?
21. Què ha passat amb el fitxer esborrat a `/root` després de tornar a executar el `rsync` bàsic?
22. Quina opció de `rsync` permet una sincronització exacta (1:1) entre els dos directoris?
23. Com pots copiar tots els fitxers de `/root` excepte els que tenen extensió `.txt`?
24. Quina diferència hi ha entre executar `rsync /source /destination` i `rsync /source/ /destination/`?
* **5.6.3 Còpies incrementals inverses amb `rsync`:**
25. Què passa al *backup* (executant l'script d'incremental invers) quan es modifica el fitxer nou a l'origen?
26. I què passa quan aquest fitxer s'esborra a l'origen?
* **5.6.4 *Snapshots* amb *hard links*:**
27. Com pots detectar si `file_a` i `file_b` pertanyen al mateix inode?
28. Què passa a `file_b` si es modifica el contingut de `file_a`?
29. Què passa a `file_b` si es modifiquen els permisos de `file_a`?
30. Què passa a `file_b` si sobreescrius `file_a` amb `cp file_c file_a`?
31. I si el sobreescrius amb `cp --remove-destination file_c file_a`?
32. Què passa a `file_b` si s'elimina `file_a`?
33. Com queda la comanda `rsync` dins l'script `backup-script-snapshot.sh` per generar les còpies estil *snapshot*?
34. Què passa a l'estructura de directoris del *backup* després d'executar l'script diverses vegades (fins a tenir l'actual i tres d'anteriors)?
35. Quina mida ocupen `/backup.0` i la resta de directoris de *backup*?
36. On es troben les dades més recents en simular la pèrdua de `/root`?
37. Quina comanda es pot utilitzar per recuperar les dades?



Quan vulguis posar-t'hi, comencem pel bloc 5.4 muntant la partició `/backup` o pel punt on et quedis encallat.
