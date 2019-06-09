Welcome to the M2UF4_EAF2_RA2 wiki!

# **1 Configurar aplicació i compte Heroku**

---

**1** – Coneixeu què és una Plataforma de Servei( Paas) al núvol ? Expliqueu breument el
 concepte i la utilitat:

**2** – Ens centrarem en la Plataforma Heroku ja que té un pla gratuït que només cal registar-se
 i és una de les plataformes més utilitzades darrere de AWS i Google App Engine. A més
 te suport per les bases de dades Postgres. Expliqueu característiques i beneficis de la
 plataforma Heroku.

**3** – Anem a configurar la nostra base de dades a Heroku. Aneu a Heroku
 https://www.heroku.com/postgres. Heu de crar un compte amb el pla gratuït, instal.lar o
crear una aplicació ( des de el Dashboard ) i després heu de crear una base de dades (
en les propietats de la vostra app heu d’afegir l’add-on Heroku Postgres :: Database
triant el pla gratuït Hobby Free.

- Anirem a la pagina web, i si no tenim cap compte el crearem
pagina

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/compteheroku.png)

- Crearem la nostra app

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/createapp.png)

- Afegirem els addons corresponents, en aquest cap `Heroku Postgres`
- Per fer aixo anirem a configurar i instalar els addons a:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/configuraddons.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/installherokupostgres.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/addonsafegit.png)

**4** – Al final us quedarà alguna cosa semblant a:
_Nota:_ recordeu primer heu de crear una aplicació i després instal.lar l’addon base de dades
Postgres.

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/bdheroku.png)

---

# **2 Connectar-nos a la nostra base de dades**

---

Provarem diferents vies per comunicar-nos amb la nostra base de dades. Primer de tot em
de tindre molt clar les credencials de la nostra base de dades ( aquestes dades ens permetran
comunicar-nos amb ella des de qualsevol lloc. Les trobareu en la base de dades, Settings i
Database Credentials. Trobeu en la imatge un exemple del que us ha de sortir.
Utilitzarem aquestes dades per connectar-nos.

**1** – Des de la consola del nostre terminal: Utilitzant la instrucció ( substituint els valors
corresponents pels de la nostra base de dades):

`$ psql -h myhost -d mydb -U myuser`

( si no us demanen el password pot ser que utilitzeu : `psql -h myhost -d mydb -U myuser -W` )
Proveu que us heu connectat mirant les taules que hi ha i les bases de dades. 

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/dadesheroku.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/conexcio.png)

- Proveu de crear una taula i inserir algunes dades.

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/createtable.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/insertable.png)

**2** – Des del programa pgAdmin3. Per aix`heu d’instl.lar el programa amb la instrucció:

`$ sudo apt-get install pgadmin3`

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/pgadmininstall.png)

En la configuracio aneu Add connection to a server ( representat a la toolbar amb un endoll). I
a les propietats heu d’omplir els camps de forma adient. Us ha de quedar alguna cosa semblant a:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/pdadminconnect.png)

De nou comproveu la connexió i mireu les taules i podeu crear una taula o inserir algun element.

- Botó marcat en blau per obrir `Query` i realitzar consultes.

- Creació taula `TREBALLADOR`

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/addtaula.png)

- Inserció taula `TREBALLADOR`

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/inserttreball.png)

- Consulta taula `TREBALLADOR`

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/consultatreball.png)

# **3. Pgadmin3 es troba desfasat i fa un any va sortir la versió 4. Proveu d’instal.lar en un sistema Windows i proveu com funciona.**

---

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/pagina1.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/instalacio.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/phpinstall.png)

crearsv

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/dins.png)

---

# **3 Carregar un fitxer .sql**

---

Per importar fitxers .sql amb una seqüència d’instruccions sql es pot fer de dues formes
diferents. Des de el nostre sistema utilitzant l’ordre

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/scriptafegit.png)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/consultadmin.png)

`$psql postgres -f arxiu.psql ( on postgres es el nom del bd a executar el fitxer arxiu.sql)`

I des-de dintre del nostre SGBD utilitzant la comanda \i nom_fitxer.psql :

Heu de copiar i inserir ( Bases de dades) les pàgines de 22 i 23. Per això primer heu de
copiar i crear un fitxer .sql amb les instruccions. Executeu el fitxer d’alguna de les formes que hem
vist. 

Axí tindreu les taules productes, proveidors, preus i guanys amb alguns registres.

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/psqlscript.png)


Per què seveix la instrucció \! pwd ? Per que pot ser útil ?

- Serveix per executar una comanda dins del servidor. Per a la carrega de arxius `.sql` desde path relatiu.

# **4 Instruccions psql**

Llegiu la documentació de L’IOC ( Bases de dades) les pàgines de 20-25. Entreu a la consola
d’una base de dades Postgres.

**1** - Executeu l’ordre i expliqeu el significat de cada variable.

\echo :DBNAME :ENCODING :HOST :PORT :USER ;

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/comandapostgres.png)

- Aquesta comanda ens retorna:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/retorn .png)

**2** – Formats de sortida:

 - 1 – Especificant directament el fitxer destí al finalitzar una sentencia:

   Ex: select * form productes where part = “Processador” \g /your_path.../productes.txt

 - SELECT * FROM GENT WHERE nom = 'mario' \g /home/mario/Escritorio/que.sql

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/queryg.png)

 - 2 – Mitjançant ordre \o: indicant la sortida de sentències d’ara endavant. ( tornar a
       executar \o per la sortida estandar)
   Ex: \o /your_path/prova.txt
   
   `\o`

   Diverses instruccions que la seva sortida serà al que.sql

Tornem a la sortida estandar (normal per pantalla).

Feu al menys 3 proves canviant la sortida (fitxer, sortida estandar)

- `SELECT * FROM GENT WHERE nom = 'mario' \g /home/mario/Escritorio/prova1.sql`

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/prova1.png)

- `SELECT * FROM GENT WHERE nom = 'mario' \o /home/mario/Escritorio/prova1.sql`
- `SELECT * FROM GENT;`

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/prova2.png)

**3** – Especificar formats de sortida amb l’ordre pset. Els formats de sortida són aligned,
unaligned, html i làtex ( especial interès aquests dos darrers).

Ex: `\pset format html`

(per defecte heu de tornar al format aligned)
Feu al menys 5 proves canviant el format de sortida. Podeu utilitzar diferents
paràmetres de format taula, border, camp separador etc...
Feu al menys 5 proves canviant el format de sortida.

- Format `html`:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/fhtml.png)

- Format `latex`:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/flatex.png)

- Format `unaligned`:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/funaligned.png)

- Format `aligned`:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/faligned.png)

- Format `wrapped`:

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/fwrapped.png)


**4** – Combinar els apartats anteriors. Canviant format de sortida i
sortida.

**5** Per que serveixen les orders ( des de consola de postgres):

`\l`

- Mostra una llista de totes les base de dades.

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/llista.png)

`\d` : Ficar només `\d` i `\d nom_taula` ( ex: proveidors).

L 'ordre `\d` és útil per mostrar informació sobre l'SGBD: taules, índexs,

- Mostra informació sobre les taules (schema,name,owner)

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/list2.png)

- Mostra informació sobre aquella taula especificada

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/list3.png)

**6** – Creeu una base de dades nova : provaAlmata.

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/creardb.png)

**7** – Us podeu conectar des de consola a la nova base de dades.

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/terminalbd.png)

**8** – Mireu els usuaris : \du. Quin son ? Tenen alguna similitut amb els
vostres usuaris de la vostra base de dades

![](https://github.com/mariocasanova/M2UF4_EAF2_RA2/blob/master/usuaris.png)

**9** – Torneu a la vostra base de dades.

`\c gent`

# **5 Instal.lar pgAdmin4**

Aneu a la página web: https://www.pgadmin.org/

**1** – En un entorn Windows ( ja sigui el vostre ordinador o una màquina virtual amb qualsevol
sistema Windows ): Aneu a la secció Downloads i seguiu les instruccions. Un cop instal.lat
connecteu a la vostra Base de Dades Heroku. Mirar les taules i executeu algún script.

