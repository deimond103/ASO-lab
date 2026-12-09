#### 1. Fitxa de Context del Lab 6 (ASO — FIB UPC)

Aquest document resumeix el **Lab 6: Iniciació al Cloud públic (AWS)** d'Administració de Sistemes Operatius (ASO), centrat a passar de l'administració d'un servidor Linux local o virtualitzat on-premise al desplegament d'arquitectures reals al núvol públic mitjançant **Amazon Web Services (AWS)**.

* **Objectiu oficial:** Familiaritzar-se amb les funcionalitats bàsiques d'AWS i l'administració de màquines, bases de dades i serveis al núvol públic utilitzant l'entorn educatiu **AWS Academy Learner Lab**.


* **Blocs estructurals del laboratori:**
1. **Gestió de l'entorn AWS Academy (Vocareum):** Accés, lectura de restriccions, control de pressupost i cicle de sessió de 4 hores.


2. **Arquitectura clàssica IaaS + DBaaS (WordPress al núvol):** Desplegament d'una instància virtual **EC2** (Ubuntu + Apache + PHP) connectada a una base de dades gestionada **MariaDB** a **Amazon RDS**.


3. **Emmagatzematge d'objectes i computació sense servidor:** Introducció a **Amazon S3** i **AWS Lambda**.


4. **Arquitectura Serverless completa:** Web estàtica allotjada a **S3** que consulta una API REST/HTTP exposada amb **API Gateway** i executa lògica en Python sobre **AWS Lambda**.




* **Restriccions crítiques de l'entorn (Sandbox real):** Tot i disposar d'un crèdit virtual limitat (50 $segons l'enunciat / 100$ al panell de Vocareum), la infraestructura subjacent és real a tots els efectes, però amb permisos acotats (per exemple, no es poden crear rols IAM nous i cal usar `LabRole`).


* **Connexió amb labs anteriors:** Reutilitza l'accés remot per SSH i la gestió de paquets amb `apt` (Labs 1 i 2), les *pipes* amb `wget` i `tar` (Lab 2), i la configuració de tallafocs/xarxa aplicats ara a *Security Groups* al núvol.



---

#### 2. Anàlisi Profunda: Què volen que aprenguis (Enfocament d'Examen)

Aquest laboratori tanca l'assignatura contrastant dos paradigmes d'infraestructura al núvol. A l'examen pràctic o teòric-pràctic, els professors busquen avaluar **sis competències crítiques**:

1. **Contrast entre IaaS tradicional i Serverless (FaaS):** Saber diferenciar desplegar una aplicació monolítica gestionant el sistema operatiu, el servidor web i les dependències a mà (**EC2 + Apache + RDS**) enfront d'una arquitectura desacoblada sense administració de servidors (**S3 + API Gateway + Lambda**).


2. **Aïllament de xarxa al núvol (*Security Groups*):** Entendre que al núvol públic res no és accessible per defecte. Has de saber configurar regles d'entrada (*Inbound rules*) a dos nivells:


* Al **Security Group d'EC2**, obrint **SSH (port 22)** per administrar la màquina i **HTTP (port 80)** per servir la web al món.


* Al **Security Group d'RDS**, obrint el **port 3306 (MySQL/Aurora)** perquè la instància EC2 es pugui connectar a la base de dades.




3. **Autenticació asimètrica amb parells de claus (.pem):** Interioritzar com AWS gestiona l'accés inicial a màquines Linux sense contrasenya mitjançant la clau pública `vockey` injectada a la VM i la clau privada `labuser.pem` descarregada des de Vocareum (`ssh -i labuser.pem ubuntu@[IP]`).


4. **Connexió segura entre capa web i capa de dades (RDS + SSL):** Saber separar el servidor d'aplicacions (EC2) del servidor de dades gestionat (RDS MariaDB), creant l'esquema remotament amb el client `mysql` i configurant `wp-config.php` amb l'endpoint RDS i l'obligatorietat de xifratge SSL (`MYSQLI_CLIENT_SSL`).


5. **Gestió de permisos i seguretat al núvol (IAM i Polítiques de Bucket):**
* En entorns acadèmics/corporatius restringits, delegar permisos a serveis assignant un rol existent (`LabRole` a Lambda).


* Entendre que un *bucket* d'S3 és privat per defecte: per allotjar una web estàtica cal activar *Static website hosting*, desbloquejar l'accés públic i definir explícitament una **Bucket Policy** de lectura pública.




6. **Comunicació Web desacoblada i CORS:** Comprendre com un navegador carrega HTML/JS des d'un domini (S3) i fa una petició `fetch()` a un altre domini (API Gateway), motiu pel qual la funció Lambda ha de retornar explícitament la capçalera `'Access-Control-Allow-Origin': '*'`.



---

#### 3. Conceptes Teòrics Clau

##### Models de Servei al Núvol treballats al Lab

* **IaaS (Infrastructure as a Service) — Amazon EC2:** Lloguer de màquines virtuals (instàncies com `t3.micro`) on l'administrador controla el sistema operatiu (Ubuntu), les actualitzacions (`apt`), el servidor web (`apache2`) i la seguretat interna.


* **DBaaS (Database as a Service) — Amazon RDS:** Servei gestionat de bases de dades relacionals (MariaDB, MySQL, PostgreSQL, Aurora) que automatitza el aprovisionament i manteniment del motor de BD, exposant un *endpoint* DNS al port 3306.


* **Object Storage — Amazon S3:** Emmagatzematge d'objectes (fitxers dins de *buckets*) dissenyat per a alta escalabilitat, disponibilitat i durabilitat, capaç també de servir fitxers estàtics (HTML, CSS, JS) directament per HTTP.


* **FaaS / Serverless — AWS Lambda + API Gateway:** Execució de funcions sota demanda (esdeveniments) sense mantenir servidors encesos 24/7. **API Gateway** actua com a porta d'entrada HTTP que tradueix rutes (`GET /random`) en invocacions a la funció Lambda.



##### Particularitats de l'Entorn AWS Academy Learner Lab

* **Temporitzador de sessió (4 hores):** Cada sessió dura un màxim de 4 hores; prémer *Start Lab* reinicia el comptador. El semàfor al costat d'`AWS` passa de vermell a groc i finalment a **verd** quan la consola és operativa.


* **Persistència i consum de crèdit en acabar la sessió:** Quan s'acaba el temps de sessió, els recursos creats no s'esborren; les instàncies **EC2 s'aturen automàticament** per estalviar, però **les bases de dades RDS segueixen en execució** i consumint pressupost fins que es tornen a aturar o eliminar. Si s'esgota el crèdit, es perd l'accés a l'entorn i a tota la feina.



---

#### 4. Processos i Fluxos Pas a Pas (Resum Operatiu)

##### Fase 0: Preparació de l'Entorn i Clau SSH

1. Entrar a AWS Academy $\rightarrow$ *Contenidos* $\rightarrow$ *Lanzamiento del Laboratorio* (obrirà Vocareum Workbench).


2. Llegir la documentació lateral (*Region restriction*, *Preserving your budget*, *SSH Access*) i prémer **Start Lab** fins que l'indicador `AWS` estigui en **verd**.


3. Des d'**AWS Details** (a Vocareum), descarregar la clau privada **`labuser.pem`** (i ajustar permisos amb `chmod 400 labuser.pem` si treballes des de Linux/macOS).


4. Clicar sobre **`AWS`** per obrir la consola web d'administració (per defecte a `us-east-1` / N. Virginia).



##### Fase 1: Desplegament de WordPress (EC2 + RDS MariaDB)

1. **Crear instància EC2:**
* *EC2* $\rightarrow$ *Launch instance*: nom descriptiu, imatge **Ubuntu Server**, tipus **`t3.micro`**, parell de claus **`vockey`**.


* *Network settings*: crear un **Security Group** nou permetent trànsit **SSH** (port 22) i **HTTP** (port 80).


* Copiar la **IP pública** de la instància un cop arrencada.




2. **Connectar i instal·lar dependències PHP/MySQL a EC2:**
```bash
ssh -i labuser.pem ubuntu@[IP_PUBLICA_EC2]
sudo apt update
sudo apt install mysql-client php php-fpm php-mysql

```


*(Nota: instal·lem el client de MySQL per poder administrar la BD remota des d'EC2)*.


3. **Crear Base de Dades a Amazon Aurora and RDS:**
* Cercar *Aurora and RDS* $\rightarrow$ *Create database* $\rightarrow$ motor **MariaDB** $\rightarrow$ plantilla **Sandbox**.


* Definir usuari administrador (p. ex. `admin`) i contrasenya.


* **Pas crític de xarxa:** Un cop creada, entrar a la configuració de la BD, clicar el seu **Security Group** i editar les *Inbound rules* per acceptar connexions al port **3306** des de la instància EC2 (o des de la seva IP/Security Group).




4. **Inicialitzar l'esquema WordPress a RDS (des d'EC2):**
```bash
mysql -h [RDS_ENDPOINT_HOSTNAME] -P 3306 -u admin -p

```


Dins del client SQL:
```sql
CREATE DATABASE wordpress;
CREATE USER 'wordpress' IDENTIFIED BY 'contrasenya_segura';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress';
FLUSH PRIVILEGES;
EXIT;

```


*(Cal substituir la contrasenya d'exemple per una de pròpia)*.


5. **Instal·lar Apache i descarregar WordPress a EC2:**
```bash
sudo apt install apache2 libapache2-mod-php
cd /var/www/html
wget https://wordpress.org/latest.tar.gz -O- | sudo tar -xzvf -

```


*(Comprovar prèviament que `http://[IP_PUBLICA_EC2]` mostra la pàgina per defecte d'Apache)*.


6. **Configurar `wp-config.php`:**
```bash
cd /var/www/html/wordpress
sudo cp wp-config-sample.php wp-config.php

```


Editar `wp-config.php` (`sudo nano` o `sudo vi`) per configurar:
* `DB_NAME`: `"wordpress"`, `DB_USER`: `"wordpress"`, `DB_PASSWORD` i `DB_HOST` (el *hostname* d'RDS).


* Afegir la línia de connexió SSL obligatòria per a RDS:
```php
define('MYSQL_CLIENT_FLAGS', MYSQLI_CLIENT_SSL);

```


* Substituir les claus d'autenticació (*salts*) generades des de l'URL oficial de WordPress (`[https://api.wordpress.org/secret-key/1.1/salt/](https://api.wordpress.org/secret-key/1.1/salt/)`).




7. **Verificació:** Accedir des del navegador (i des d'un segon ordinador) a `http://[IP_PUBLICA_EC2]/wordpress` i completar l'assistent d'instal·lació.



##### Fase 2: Arquitectura Serverless (Lambda + API Gateway + S3)

1. **Crear la funció AWS Lambda:**
* *Lambda* $\rightarrow$ *Create function* $\rightarrow$ Nom: `RandomStringHandler`, Runtime: **Python 3.x**.


* *Permissions / Execution role*: seleccionar **Use an existing role / Custom Execution Role** $\rightarrow$ triar **`LabRole`**.


* Enganxar el codi Python (amb capçalera CORS `Access-Control-Allow-Origin: *`) i prémer **Deploy**.




2. **Exposar la funció amb Amazon API Gateway:**
* *API Gateway* $\rightarrow$ *Create API* $\rightarrow$ triar **HTTP API**.


* Afegir integració tipus **Lambda** apuntant a `RandomStringHandler`.


* Configurar la ruta **`GET /random`** i mantenir l'stage **`$default`**.


* Copiar la **Invoke URL** generada.




3. **Allotjar el frontal web a Amazon S3:**
* Crear un fitxer local `index.html` substituint `URL_DE_LA_TEVA_API` per la *Invoke URL* copiada (`URL_DE_LA_TEVA_API/random`).


* Anar a **Amazon S3** $\rightarrow$ *Create bucket* amb nom globalment únic (desmarcant el bloqueig d'accés públic si cal) i pujar `index.html`.


* A *Properties* del bucket, activar **Static website hosting** (indicant `index.html` com a document índex).


* A *Permissions*, configurar una **Bucket Policy** que permeti lectura pública (`s3:GetObject` per a `"Principal": "*"`) sobre tots els objectes del bucket.


* Obrir l'URL de *Static website hosting* per comprovar que el botó crida l'API i mostra un missatge aleatori.





---

#### 5. Inventari d'Eines, Serveis AWS, Comandes i Fitxers Crítics

| Categoria | Servei / Comanda / Fitxer | Funció principal al Lab 6 |
| --- | --- | --- |
| **Serveis AWS** | **EC2**, **Aurora & RDS**, **S3**, **AWS Lambda**, **API Gateway**, **IAM (`LabRole`)** | Màquina virtual (IaaS), BD MariaDB gestionada, hosting estàtic, funció Python serverless, endpoint HTTP i rol de permisos predefinit |
| **Xarxa i Accés** | **Security Groups**, `vockey`, `labuser.pem`, `ssh -i` | Tallafocs virtuals (ports 22, 80, 3306) i autenticació per clau asimètrica a Ubuntu |
| **Eines Linux / Web** | `apt`, `apache2`, `php`, `php-mysql`, `libapache2-mod-php`, `wget -O-`, `tar -xzvf -` | Gestió de paquets, servidor web, intèrpret PHP i descàrrega/descompressió en *pipeline* |
| **Base de Dades** | `mysql -h ... -P 3306 -u ... -p`, `CREATE DATABASE`, `CREATE USER`, `GRANT ALL PRIVILEGES`, `FLUSH PRIVILEGES` | Connexió remota a RDS MariaDB i creació de la BD i usuari per a WordPress |
| **Fitxers i Codi** | `/var/www/html/wordpress/wp-config.php`, `MYSQLI_CLIENT_SSL`, `RandomStringHandler` (Python), `index.html` (JS `fetch`), *S3 Bucket Policy* | Configuració de connexió BD+SSL de WordPress, lògica backend amb CORS, client web asíncron i permisos públics d'S3

 |

---

#### 6. Recull Complet d'Exercicis, Codi Base i Preguntes del Guió (?)

##### Preguntes explícites del PDF (`?`)

* **Secció 6.3.2 — Flux de descàrrega i descompressió (`wget [https://wordpress.org/latest.tar.gz](https://wordpress.org/latest.tar.gz) -O- | sudo tar -xzvf -`):**
1. **Què fa el flag `-O` (amb guió `-O-`) al `wget`?** Redirigeix la sortida del fitxer descarregat cap a la sortida estàndard (`stdout`) en lloc de desar-lo com a fitxer al disc, permetent passar el flux directament a través d'una canonada (`|`).


2. **Què fa el flag `-` al `tar`?** Indica a `tar` que llegeixi l'arxiu comprimit des de l'entrada estàndard (`stdin`) en lloc de buscar un fitxer al sistema de fitxers.





##### Llistats de codi del Cas Pràctic Serverless (Secció 6.6)

* **Listing 6.1 — Funció AWS Lambda (`RandomStringHandler`, Python 3.x):**
```python
import json
import random

def lambda_handler(event, context):
    # Llista de missatges possibles
    llista_strings = [
        "AWS es genial",
        "Serverless es el futur",
        "Hola des de Lambda!",
        "Python es molt potent",
        "Cloud Computing 2026"
    ]
    text_escollit = random.choice(llista_strings)

    return {
        'statusCode': 200,
        'headers': {
            'Access-Control-Allow-Origin': '*',  # Permet CORS
            'Content-Type': 'application/json'
        },
        'body': json.dumps({'missatge': text_escollit})
    }

```


*(Requereix rols d'execució `LabRole` i prémer **Deploy**)*.


* **Listing 6.2 — Pàgina web estàtica (`index.html` per pujar a Amazon S3):**
```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>Laboratori AWS</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; }
        #resultat { font-weight: bold; color: #2c3e50; margin-top: 20px; }
    </style>
</head>
<body>
    <h1>Generador de Missatges Aleatoris</h1>
    <button onclick="cridarLambda()">Obtenir Missatge</button>
    <p id="resultat">Prem el boto per veure el resultat...</p>
    <script>
        async function cridarLambda() {
            const api_url = "URL_DE_LA_TEVA_API/random";
            try {
                const response = await fetch(api_url);
                const data = await response.json();
                document.getElementById("resultat").innerText = data.missatge;
            } catch (error) {
                document.getElementById("resultat").innerText = "Error en la crida";
                console.error(error);
            }
        }
    </script>
</body>
</html>

```


*(Recorda substituir `URL_DE_LA_TEVA_API` per la Invoke URL de l'API Gateway abans de pujar-lo al bucket d'S3 i aplicar la Bucket Policy de lectura pública)*.



##### Entregables i Comprovacions Pràctiques del Lab 6

1. **Entorn AWS Academy operatiu:** Haver completat la lectura de documentació, llançat el Learner Lab i descarregat `labuser.pem`.


2. **Site WordPress funcional al núvol:** Instància EC2 + BD MariaDB a RDS operatives, accessible públicament des d'un altre ordinador a través de `http://[IP_o_DNS]/wordpress`.


3. **Tutorials recomanats (exploració guiada):** Seguiment dels tutorials oficials d'AWS sobre còpies de fitxers a **Amazon S3** i primers passos amb **AWS Lambda**.


4. **Aplicació Serverless funcional:** Web estàtica servida des de l'URL de *Static website hosting* d'S3 que invoca `GET /random` a API Gateway i mostra la resposta JSON de `RandomStringHandler` sense errors de CORS ni de permisos `403 Forbidden`.



Amb aquest document ja tens tancat el recull complet dels 6 laboratoris d'ASO per al teu repositori Git. Quan obris l'entorn d'AWS Academy per començar a muntar-ho pas a pas, avisa'm i anem resolent junts qualsevol configuració de Security Groups, RDS, S3 o Lambda.
