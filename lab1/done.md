ASO/ASO-lab> cd lab1/
ASO-lab/lab1> ls
context  done  lab1_install.pdf
ASO-lab/lab1> cat done 
Per fer la practica he començat fent el que demanen. Triar el llenguatge catalan i anar fent.. S'obre una UI basica i ara toca començar a fer coses amb la terminal per fer la instalacio del nou SO.

lspci -> Es el llistat de controladores i interficies interns conctades a al VM (un llistat d'un huevo de coses, models de les maquines i tot)
lsusb -> Son les coses conectades als USB (el root hub)
dmesg -> Et mostra el nom real dels lspci en el /dev !

STA standard -> Aixo de fer servir sd[a-z]?


___
#### 1.4.2 
Ara ens introdueixen a `gdisk`... la IA diu que primer mire el size de la memoria RAM amb `free -h`.
Despres per fer servir gdisk fem `gdisk /dev/sda` per accedir a la eina per fer la particio! Aqui ens ha de sortir lo de command(? help).

gdisk tutorial:

- p: mostrar las taules
- o: per borra la taula de particions(buidar el GUID de GPT) per fer noves particions
- n: crear nova particio
        Per fer servir "n" hi han moltes coses a fer... Perimer ens pregunta el numero, podem deixarho en default per que es fa en ordre, despres first Sector: el deixem en default. Desres el Last Sector, que es fer un +x{K,M,G}..
