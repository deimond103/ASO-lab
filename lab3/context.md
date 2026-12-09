#### 1. Fitxa de Context del Lab 3 (ASO — FIB UPC)

Aquest document resumeix el **Lab 3: Scripts** d'Administració de Sistemes Operatius (ASO), centrat en l'automatització de tasques recurrents d'administració mitjançant **Bash shell scripting** sobre el sistema Linux.

* **Objectiu final:** Aprendre a automatitzar tasques habituals d'administració de sistemes combinant ordres UNIX/Linux amb estructures de control de Bash, reduint el temps d'execució i eliminant errors humans.


* **Estructura del laboratori:**
1. **Anàlisi, compleció i ampliació (`BadUsers.sh`):** Completar un esquelet en Bash per detectar usuaris invàlids al sistema (sense fitxers propis), filtrar els dimonis amb processos actius (`-p`) i ampliar-lo per detectar usuaris inactius (`-t`).


2. **Disseny des de zero (`disk-usage.sh`):** Crear un script que calculi l'espai de disc consumit per cada usuari a tot el sistema, notifiqui els infractors al seu `.bash_profile` si superen un llindar i permeti filtrar/agregar per grup (`-g`).




* **Els 5 principis d'un bon script (Garrels, TLDP):**
1. Ha d'executar-se sense errors.


2. Ha de fer exactament la tasca per a la qual s'ha dissenyat.


3. La lògica del programa ha d'estar clarament definida.


4. No ha de fer feina innecessària (eficiència).


5. Els scripts han de ser reutilitzables.




* **Prerequisits assumits:** Programació bàsica en Bash (variables, condicionals `[ ... ]`, bucles `for`/`while`, `case`, funcions, *command substitution* `$(...)`, *pipes* `|` i redireccions `>` / `>>`).



---

#### 2. Anàlisi Profunda: Què volen que aprenguis (Enfocament d'Examen)

A l'examen pràctic d'ASO, l'objectiu no és només que un script funcioni amb un cas feliç (*happy path*), sinó que demostris criteri d'administrador de sistemes davant dades reals i casos límit. Els professors avaluen **sis competències clau**:

1. **Processament robust d'arguments de línia d'ordres (`$#`, `$1`, `shift`, `case`):** Saber validar el nombre d'arguments, gestionar opcions amb paràmetre associat (com `-t 2d` o `-g users`) i entendre com `shift` desplaça els paràmetres posicionals per consumir flags de manera neta.


2. **Extracció precisa de metadades del sistema (`/etc/passwd` i `/etc/group`):** Entendre el format delimitat per dos punts (`:`) dels fitxers d'identitat de UNIX (camp 1 = nom d'usuari, camp 3 = UID, camp 4 = GID primari, camp 6 = directori `HOME`) i evitar falsos positius amb expressions regulars ancorades (`^$user:`).


3. **Diferència entre usuari invàlid, dimoni del sistema i usuari inactiu:** Saber traduir conceptes administratius a comprovacions del sistema:
* *Invàlid:* existeix a `/etc/passwd` però no té fitxers.


* *Dimoni (`-p`):* no té fitxers propis, però manté processos actius en execució (`ps` / `pgrep`).


* *Inactiu (`-t`):* triple condició simultània — sense processos actius, sense inicis de sessió recents (`last` / `lastlog`) i sense modificacions recents als seus fitxers (`find` amb filtres temporals).




4. **Cerca i recompte a tot el sistema de fitxers vs. un sol directori:** Mentre que `BadUsers.sh` inspecciona el directori `$home` de l'usuari, `disk-usage.sh` exigeix calcular l'espai utilitzat **a tot el sistema** (`/`), on un usuari pot tenir fitxers fora del seu `/home` (p. ex. a `/tmp`, `/var`, etc.) i on cal gestionar errors de permisos (`2>/dev/null`) i directoris virtuals (`/proc`, `/sys`).


5. **Conversió i aritmètica d'unitats d'emmagatzematge:** Saber convertir llindars passats per l'usuari amb sufixos humans (`600M`, `500K`, `G`) a una unitat base comuna (bytes o kilobytes) per poder comparar numèricament amb `-gt` en Bash, i tornar a formatar la sortida (`567 MB`, `128 KB`).


6. **Automatització segons el cicle d'inici de sessió (`.bash_profile`):** Entendre per què el missatge d'avís s'escriu a `~/.bash_profile` (s'executa en *login shells* interactives), cuidar els permisos/propietat del fitxer quan l'script s'executa com a `root` i incloure instruccions clares perquè l'usuari pugui esborrar l'avís sense trencar el seu entorn.



---

#### 3. Conceptes Teòrics Clau

* **Per què llenguatges de *scripting* en lloc de C/Java per a administració?**
* Permeten combinar directament ordres natives del sistema operatiu amb estructures de control pròpies del llenguatge.


* Faciliten la manipulació de fluxos de text, llistes i directoris sense compilació prèvia.


* Garanteixen eficiència (sense intervenció humana), fiabilitat (mateixa execució cada cop) i consistència (programables periòdicament, per exemple amb `cron`).


* Es divideixen entre els associats a la *shell* (`Bash`, `csh`) i llenguatges amb funcionalitats més avançades (`Perl`, `Python`).




* **Estructura de `/etc/passwd`:** Cada línia representa un compte i té 7 camps separats per `:`:
`usuari:contrasenya(x):UID:GID:GECOS:directori_home:shell`.


* El camp 1 (`-f1`) identifica el nom de l'usuari.


* El camp 6 (`-f6`) conté el ruta del directori `$home`.




* **Mètriques d'activitat d'un usuari a Linux:**
* **Processos en curs:** Un usuari actiu o un dimoni té entrades a la taula de processos del nucli (`/proc`), consultables via `ps -u "$user"` o `pgrep -u "$user"`.


* **Historial d'accessos:** El sistema registra els *logins* a `/var/log/wtmp` (consultable amb `last`) i l'últim accés de cada compte a `/var/log/lastlog` (consultable amb `lastlog`, que admet `-b <dies>` o `-t <dies>`).


* **Activitat en fitxers:** `find` permet filtrar per temps de modificació de dades (`-mtime`), accés (`-atime`) o canvi d'estat/metadades (`-ctime`), amb signe `-N` (fa menys de N dies) o `+N` (fa més de N dies).




* **Fitxers d'inicialització de Bash (`.bash_profile`):** Quan un usuari inicia una sessió de *login* (SSH o consola TTY), Bash llegeix `~/.bash_profile` (si existeix) abans de mostrar el *prompt*, convertint-lo en el punt estàndard per mostrar avisos administratius per usuari.



---

#### 4. Desglossament Tècnic dels Scripts del Lab

##### A. Script 1: `BadUsers.sh` (Detecció d'usuaris invàlids i inactius)

* **Sintaxi i sortides esperades:**
* `./BadUsers.sh` $\rightarrow$ Llista usuaris de `/etc/passwd` sense fitxers propis al seu `$home` (p. ex. `daemon`, `bin`, `sys`, `sync`, `games`, `lp`, `mail`, `news`, `rserral`, `emorancho`, `proxy`, `backup`).


* `./BadUsers.sh -p` $\rightarrow$ Exclou els usuaris anteriors que tenen algun procés en execució (com `daemon`, `sys`, `mail`, `emorancho`).


* `./BadUsers.sh -t <període>` (p. ex. `-t 2d` per a 2 dies o `-t 4m` per a 4 mesos) $\rightarrow$ Mostra els usuaris sense processos, sense *login* dins del període i sense fitxers modificats dins del període (p. ex. `alvarez`, `aduran`, `xavim`, `marcg`).




* **Anàlisi de l'esquelet Bash (Secció 3.4.2):**
* **Inicialització i ajuda (línies 1–14):** Defineix `p=0`, la funció `print_help` (rep `$0` com a `$1`) i comprova que `$#` no superi el màxim d'arguments permesos abans de sortir amb `exit`.


* **Bucle de parseig d'opcions (línies 16–24):** `while [ $# -gt 0 ]; do case $1 in "-p") p=1; shift;; *) ... exit 1;; esac; done`. Cal ampliar aquest `case` a la secció 3.4.3 per acceptar `-t` i capturar el següent argument (`$2`) fent doble `shift`.


* **Bucle d'inspecció d'usuaris (línies 26–43):**
* Obté la llista d'usuaris: `for user in $(cut -d: -f1 /etc/passwd); do`.


* Extreu el `$home` amb `grep "^$user:" | cut -d: -f6`.


* Si `[ -d "$home" ]` és cert, compta fitxers regulars propietat de l'usuari amb `find "$home" -type f -user "$user" | wc -l` (nota: al PDF apareix un error tipogràfic d'OCR `wc -1`, és la lletra ela `wc -l`); si el directori no existeix, assigna `num_fich=0`.


* Si `$num_fich -eq 0`: si `$p -eq 1`, compta processos de l'usuari (`user_proc=$(ps -u "$user" --no-headers 2>/dev/null | wc -l)`) i només l'imprimeix si `$user_proc -eq 0`; si `-p` no està actiu, l'imprimeix directament.







##### B. Script 2: `disk-usage.sh` (Gestió d'espai de disc per usuari i grup)

* **Sintaxi i funcionalitat:**
* `./disk-usage.sh <space_limit>` (ex: `./disk-usage.sh 600M`).


* `./disk-usage.sh [-g group] <space_limit>` (ex: `./disk-usage.sh -g users 500K`).




* **Requisits funcionals clau:**
1. Calcular l'espai total ocupat per cada usuari **a tot el sistema** (no només al seu `$home`).


2. Mostrar per pantalla cada usuari i el seu consum en unitats llegibles (`567 MB`, `128 KB`, `23 MB`, etc.).


3. Si el consum d'un usuari supera `<space_limit>`, escriure un missatge d'avís al seu fitxer `.bash_profile` demanant-li que esborri o comprimeixi fitxers, acompanyat explícitament d'instruccions sobre com identificar i eliminar aquest missatge sense problemes.


4. Amb l'opció `-g <group>`, filtrar l'anàlisi als usuaris que pertanyen al grup indicat (tant grup primari a `/etc/passwd` com secundari a `/etc/group`), mostrant el consum individual de cadascun i el **consum total agregat de tot el grup**.





---

#### 5. Inventari d'Eines, Comandes i Fitxers Crítics

| Categoria | Comandes / Fitxers del Lab 3 | Funció principal al laboratori |
| --- | --- | --- |
| **Control de flux Bash** | `if [ ... ]`, `while`, `for`, `case ... esac`, `function`, `shift`, `exit` | Estructurar la lògica, iterar llistes i consumir paràmetres posicionals (`$1`, `$2`, `$#`)

 |
| **Filtres i text** | `cat`, `grep "^$user:"`, `cut -d: -f...`, `wc -l`, `awk`, `tr`, `sed` | Extreure camps de `/etc/passwd` i `/etc/group`, comptar línies i formatar unitats

 |
| **Cerca i emmagatzematge** | `find` (`-type f`, `-user`, `-mtime`/`-atime`, `-printf`/`-exec`), `du`, `stat` | Localitzar fitxers per propietari, filtrar per antiguitat i sumar mides en disc a tot `/`

 |
| **Processos i sessions** | `ps`, `pgrep`, `last`, `lastlog` | Verificar processos actius d'un usuari (`-p`) i comprovar l'últim inici de sessió (`-t`)

 |
| **Usuaris i grups** | `id`, `getent` (`passwd`, `group`), `groups` | Resoldre membres d'un grup (`-g`) i obtenir directoris `HOME` de forma fiable

 |
| **Fitxers del sistema** | `/etc/passwd`, `/etc/group`, `~/.bash_profile`, `/var/log/wtmp`, `/var/log/lastlog` | Bases de dades d'usuaris/grups, registre de sessions i perfil d'inici de Bash

 |

---

#### 6. Recull Complet d'Exercicis, Preguntes (`?`) i Requisits del Guió

Aquestes són totes les preguntes explícites i entregables del PDF que convé tenir resolts i documentats al teu repositori Git:

1. **Pregunta 1 — `shift` (Secció 3.4.2, línia 20):** Quin és el propòsit de la comanda `shift` a la línia 20 de `BadUsers.sh`?


2. **Pregunta 2 — `grep` i ancoratge `^` (Secció 3.4.2, línia 27):** Quin és el significat de la comanda `grep` a la línia 27 (`grep "^$user:"`) i per què cal especificar el caràcter `^` (i els dos punts `:`)?


3. **Compleció de l'esquelet `BadUsers.sh` (Secció 3.4.2):** Omplir els espais en blanc de les línies 26, 27, 28, 29, 35, 36 i 37 perquè funcioni tant `./BadUsers.sh` com `./BadUsers.sh -p`.


4. **Ampliació d'usuaris inactius `-t` (Secció 3.4.3):** Modificar `BadUsers.sh` per suportar `./BadUsers.sh -t <període>` (amb unitats com `d` per dies i `m` per mesos), combinant processos actius, `last`/`lastlog` i opcions de temps de `find`.


5. **Creació de `disk-usage.sh` (Secció 3.5 — Versió base):** Implementar `./disk-usage.sh <space_limit>` que calculi l'ús total de disc per usuari a tot el sistema, mostri els resultats i escrigui un avís amb instruccions d'eliminació al `.bash_profile` dels usuaris que superin el límit.


6. **Ampliació per grups `-g` (Secció 3.5 — Versió final):** Estendre `disk-usage.sh` per acceptar `./disk-usage.sh [-g group] <space_limit>`, mostrant l'ús individual de cada membre del grup i la suma total del grup.



Ja tens el bolcat complet del Lab 3 llest per copiar al teu repositori Git o a altres xats; quan vulguis començar a picar codi i provar-ho a la màquina virtual, per quin dels dos scripts prefereixes arrencar (`BadUsers.sh` o `disk-usage.sh`)?
