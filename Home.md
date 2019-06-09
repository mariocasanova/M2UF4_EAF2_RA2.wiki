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

phpinstall

crearsv

dins

---

# **3 Carregar un fitxer .sql**

---

Per importar fitxers .sql amb una seqüència d’instruccions sql es pot fer de dues formes
diferents. Des de el nostre sistema utilitzant l’ordre

`$psql postgres -f arxiu.psql ( on postgres es el nom del bd a executar el fitxer arxiu.sql)`

I des-de dintre del nostre SGBD utilitzant la comanda \i nom_fitxer.psql :

Heu de copiar i inserir ( Bases de dades) les pàgines de 22 i 23. Per això primer heu de
copiar i crear un fitxer .sql amb les instruccions. Executeu el fitxer d’alguna de les formes que hem
vist. 

Axí tindreu les taules productes, proveidors, preus i guanys amb alguns registres.

scriptafegit

consultadmin

Per què seveix la instrucció \! pwd ? Per que pot ser útil ?

- Serveix per executar una comanda dins del servidor. Per a la carrega de arxius `.sql` desde path relatiu.