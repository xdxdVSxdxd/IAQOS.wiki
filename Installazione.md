# Inizio

Per condurre una istanza autonoma di IAQOS (ovvero per crearne una propria, non per usare una versione che qualcuno ha già predisposto), occorre avere a disposizione un proprio server, collegato in rete e a cui si possa accedere tramite l'interfaccia a riga di comando (CLI, command line interface) del sistema operativo, oltre a poter gestire interamente il sistema operativo tramite un utente _root_ (il super utente amministrativo del sistema operativo, con pieno potere di controllo e gestione del sistema).

Ci sono tanti provider che mettono a disposizione servizi del genere in cloud, oppure, se si hanno a disposizione le strutture necessarie, se ne può configurare uno anche fisicamente, predisponendo un server con abbastanza capacità, e accoppiandolo a un indirizzo IP pubblico di Internet.

Per quanto riguarda le caratteristiche del server, per assicurare che IAQOS funzioni con tutte le caratteristiche e con dei tempi di risposta sostenibili, si raccomandano le seguenti caratteristiche __minime__:

* sistema operativo Linux (per esempio Debian)
* 16 GB di memoria RAM
* almeno 8 o 16 CPU
* almeno 1 GPU con almeno 4GB di memoria veloce dedicata
* spazio di archiviazione dipendente dall'uso che se ne vuole fare (si caricheranno tante immagini? video? suoni? allora è bene dotarsi di tanto spazio); nell'istanza di Torpignattara abbiamo predisposto 
  * 512 GB di spazio di archiviazione SSD (Solid State Drive), per ospitare i file di sistema
  * 2 TB di spazio di archiviazione standard, per i contenuti

# Installazione

Accendete il vostro server. Se serve, installate il sistema operativo (noi abbiamo usato un Debian nella sua versione più recente, che può essere scaricato [QUI](https://www.debian.org/distrib/)), riavviate e aprite un terminale per accedere alla riga di comando del sistema operativo.

__NOTA Importante__: durante l'installazione vi troverete a creare nomi utente, a scegliere password e credenziali di autenticazione (i vari software, nel loro processo di installazione, vi chiederanno queste informazioni. -**PRENDETE NOTA DI TUTTI QUESTI ELEMENTI**_, perché ci serviranno lungo la procedura di installazione. __NON CONDIVIDETE QUESTI DATI ONLINE__, perché ciò costituirebbe una grave falla di sicurezza.

Per prima cosa, assicuriamoci di avere i software di base nella loro versione più aggiornata.

Dalla riga di comando, eseguite:

`apt-get update`

Alcuni comandi richiederanno di essere eseguiti "facendo le veci" dell'amministratore di sistema. Per questo useremo il comando "sudo" (che sta per SuperUser Do). In alcune installazioni, per motivi di sicurezza, il comando sudo non è installato di default. Se questo fosse il vostro caso, installatelo con i seguenti comandi:

`apt-get install sudo`

`usermod -a -G sudo demo`

Se vi dovete collegare al vostro server da una postazione remota, vi consigliamo di farlo utilizzando una connessione sicura e protetta dalla crittografia, come per esempio utilizzando il protocollo SSH. Per sapere come installare e configurare SSH sul proprio server, si possono consultare guide come [QUESTA](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-debian-9).

## Il Web Server

Per far funzionare IAQOS, avremo bisogno di un web server, come [Apache](https://httpd.apache.org/). Possiamo installarlo sul nostro server accedendo come root (il super utente amministratore), ed eseguendo il comando:

`apt install apache2`

Per evitare problemi di sicurezza, è bene installare un firewall, e configurarlo per accettare solo le connessioni esterne strettamente necessarie, ad esempio installando il software __[ufw](https://help.ubuntu.com/community/UFW)__. Eseguiamo quindi i seguenti comandi:

`apt-get install ufw`

possiamo vedere quali tipi di connessioni sono abilitate tramite il seguente comando:

`ufw app list`

(inizialmente dovrebbe essere una lista vuota)

Consentiamo l'accesso web (WWW) e con la console protetta (SSH)

`ufw allow 'WWW'`

`ufw allow 'SSH'`

Infine controlliamo lo stato del firewall e facciamolo partire:

`ufw status`

`ufw enable`

Vediamo lo status del nostro web server Apache:

`systemctl status apache2`

A questo punto, occorre creare la struttura delle cartelle di IAQOS, per permettere al web server di farcele vedere. Nei sistemi linux, i file serviti dal web server si trovano nella cartella __/var/www__.

Nel seguito, dovremo configurare il nostro web server per reagire alle chiamate indirizzate al nostro dominio web.

Noi abbiamo utilizzato il dominio "iaqos.online". Voi ne avrete un altro. _**Nel seguito, quindi, dovunque trovate "iaqos.online" nei comandi e nelle configurazioni, sostituitelo col nome del vostro dominio**_.

Creiamo quindi la cartella web di IAQOS, e impostiamone i permessi di lettura e scrittura:

`mkdir -p /var/www/iaqos.online/html`

`chown -R $USER:$USER /var/www/iaqos.online/html`

`chmod -R 755 /var/www/iaqos.online`

Creiamo un file HTML nella cartella, per poter testare l'installazione. Eseguiamo il comando:

`nano /var/www/iaqos.online/html/index.html`

Si aprirà un piccolo editor testuale: scriviamo qualcosa (per esempio "prova", o "viva IAQOS!") nel file, e poi premiamo CTRL-X (o  COMMAND-X se siete su Mac) per salvare. Rispondiamo "Y" o "S" alla richiesta di conferma.

Con lo stesso editor, prepariamo un file di configurazione su Apache. (come dicevamo: per noi il file si chiama _iaqos.online.conf_ perché il nostro dominio di chiama iaqos.online. Se il vostro dominio si chiamasse "machebellaintelligenzaartificiale.net" editereste il file _machebellaintelligenzaartificiale.net.conf_, invece.

Prepariamo il file con  questo comando:

`nano /etc/apache2/sites-available/iaqos.online.conf`

Nel file copiamo queste righe:

`<VirtualHost *:80>`

    `ServerAdmin info@iaqos.online`

    `ServerName iaqos.online`

    `ServerAlias www.iaqos.online`

    `DocumentRoot /var/www/iaqos.online/html`

    `ErrorLog ${APACHE_LOG_DIR}/error.log`

    `CustomLog ${APACHE_LOG_DIR}/access.log combined`

`</VirtualHost>`

Salviamo con la solita combinazione di tasti CTRL-X o COMMAND-X.

Abilitiamo il sito con il comando:

`a2ensite iaqos.online.conf`

## I Database

IAQOS utilizza due database:

* un database relazionale standard (noi usiamo MySQL)
* un database di tipo noSQL, capace di trattare documenti JSON (noi usiamo MongoDB)

Installiamo MySQL con il comando:

`apt-get install mysql-server php-mysql`

E poi assicuriamoci che la nostra installazione di MySQL rispetti gli standard di sicurezza attraverso il seguente comando, e interagendo con le domande che ci pone quando lo eseguiamo:

`mysql_secure_installation`

Proviamo ad entrare nel nostro database. Quando ci viene richiesta la password, usiamlo quella che abbiamo scelto nelle domande durante l'installazione.

`mysql -u root -p`

Installiamo MongoDB con i seguenti comandi:

`apt install curl`

`curl https://www.mongodb.org/static/pgp/server-4.0.asc | apt-key add -`

`nano /etc/apt/sources.list.d/mongodb-org-4.0.list`

`/etc/apt/sources.list.d/mongodb-org-4.0.list`

`apt update`

`apt-get install mongodb-org`

## I linguaggi di programmazione

IAQOS utilizza PHP e Python, che devono essere installati sul server e che devono essere collegati al web server.

Installiamo PHP:

`apt-get install php-common libapache2-mod-php php-cli`

`service apache2 restart`

`apt install phpmyadmin php-mbstring php-gettext`

E poi installiamo Python:

`apt-get -y upgrade`

`apt-get install -y python3-pip`

`apt-get install build-essential libssl-dev libffi-dev python-dev`

## Il Machine / Deep Learning

IAQOS utilizza:

* [Tensorflow](https://www.tensorflow.org/)
* [Keras](https://keras.io/) (che si appoggia a Tensorflow)
* alcune componenti di AI che sono incluse nella piattaforma [Human Ecosystems v3](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/wiki/Install-Config), per esempio sulla parte di Natural Language Processing, che ci permette di operare in 54 lingue

Per questo, dobbiamo:

* [installare uno Human Ecosystem seguendo le indicazioni del wiki](https://github.com/xdxdVSxdxd/HumanEcosystemsv3/wiki/Install-Config)
* e dopo installare Tensorflow e Keras

Per installare Tensorflow e Keras:

`pip3 install keras`

Per collegare il tutto al web server, occorre che Apache possa eseguire i file Python, con l'interfaccia CGI, che installeremo attraverso i seguenti comandi (installiamo anche alcune altre librerie di utilità):

`pip3 install bottle`

`a2enmod cgi`

`pip3 install tqdm`

`pip3 install opencv-python`

`pip3 install Pillow`

`pip3 install matplotlib`

`pip3 install mysql-connector`

`pip3 install nltk`

`apt install default-libmysqlclient-dev`

`pip3 install pattern`

`apt-get install sendmail`

Dalla riga di comando, eseguire:

`python3`

Dal prompt di Python, eseguire:

`import nltk`

`nltk.download()`

A questo punto ci viene chiesto di scaricare alcuni dataset di esempio, per poter fare delle prove con il machine learning. Facciamolo, scegliendo i dataset:

* punkt
* stopwords
* averaged_perceptron_tagger

_(corrispondono alla lettera D)_

# Copiamo di file di IAQOS sul server

A questo punto abbiamo tutto il software di base che ci serve installato sul server.

Possiamo quindi procedere a installare IAQOS.

I file necessari si trovano in [questo repository su GitHub](https://github.com/xdxdVSxdxd/IAQOS).

Sempre dall'utente root, spostarsi nella cartella di iaqos:

`cd /var/www/iaqos.online/html`

e inserire questo comando:

`wget https://github.com/xdxdVSxdxd/IAQOS/archive/master.zip`

Questo comando scaricherà il software di IAQOS (e degli esempi d'utilizzo) sul server.

Eseguito il comando, nella cartella sarà stato salvato il file "master.zip", che contiene tutto il software.

Lo possiamo estrarre dall'archivio con:

`unzip master.zip`

e poi possiamo ripulire un po' le cartelle dai file che non ci servono più e impostare i permessi di accesso sui file in maniera sicura:

`rm master.zip`

`mv IAQOS-master/IAQOS_Engine .`

`chown -R www-data:www-data IAQOS_Engine`

A questo punto non ci rimane che creare il database di IAQOS sul MySQL.

Durante l'installazione di MySQL il software vi avrà chiesto di scegliere almeno un nome utente e una password: inseriteli in questa schermata di login. Per semplicità di esposizione, nel seguito useremo 'admin' come nome utente e '12345' come password, voi usate quelli che avete impostato.

Dalla riga di comando, digitate il comando:

`mysql`

Vi ritroverete sul prompt dei comandi del database.

Digitate il comando:

`create database iaqos;`

Ora dobbiamo creare un utente per il database:

`grant all privileges on iaqos.* to '[utente]'@'localhost' identified by '[password]';`

Dove al posto di [utente] e [password] dobbiamo sostituire il nome utente e la password che vogliamo creare.

Ora possiamo indicare a MySQL che vogliamo utilizzare il database che abbiamo appena creato:

`use iaqos;`

Ora abbiamo tutti gli elementi necessari per importare il database, attraverso il file __iaqosdb.sql__ che è nella cartella __database__ dei file che abbiamo appena scaricato:

`\. iaqosdb.sq`

(potrebbe essere necessario indicare il percorso nel file system per arrivare al file, a meno che non vi siate posizionati nella sua stessa cartella prima di aver eseguito il comando mysql).

Ora abbiamo tutti gli elementi necessari.

Usciamo da mysql con:

`exit`

e cancelliamo il file e la cartella con l'import del database:

`rm -r database`


# Configurazione

Per configurare IAQOS ci occorre semplicemente indicare nel file di configurazione le coordinate del database.

Il file di configurazione si trova nella cartella __iaqos-engine__ e si chiama __configuration.ini__.

Il file contiene le seguenti configurazioni:

`[default]`

`DB_NAME = "[DATABASE NAME]"`

`DB_USER = "[DATABASE USER]"`

`DB_PWD = "[DATABASE PASSWORD]"`

`DB_HOST = "[DATABASE HOST]"`

`TOKENEXPIRYINTERVAL = "2 HOUR"`

`ADMIN_ROLE = "admin"`

`USER_ROLE = "user"`

`DOMAINS_DIR = "./domains/"`

Nel file sostituiamo a [DATABASE NAME] il nome del database che abbiamo creato, a [DATABASE USER] e [DATABASE PASSWORD] il nome utente e la password che abbiamo appena creato con il comando grant, a [DATABASE HOST] l'indirizzo del database: se abbiamo una configurazione semplice, con  solo un server, possiamo metterci __localhost__.

Manca solo di configurare il collegamento con lo Human Ecosystem che avete installato nei passi precedenti. Non utilizzate quello degli esempi, che non  è configurato per le diverse installazioni e, quindi, non funzionerà per voi.

Dalla riga di comando, spostatevi nella cartella web di IAQOS:

`cd /var/www/iaqos.online/html`

Ora digitate questo comando:

`grep -rnw '.' -e '164.132.225.138/~SLO'`

Vi verranno elencati una serie di file che fanno riferimento all'istanza di Human Ecosystems. Dovete editare questi file (come abbiamo visto prima, con __nano__ per avere un editor di testo, o con l'editor che preferite) e sostituire a __164.132.225.138/~SLO__ l'indirizzo web e la cartella che puntano alla vostra istanza di Human Ecosystems.

Ad esempio: se il nostro Human Ecosystems fosse all'indirizzo __http://www.qualcosa.com/strumenti/HEv3__ dovremmo sostituire tutte le occorrenze di __164.132.225.138/~SLO__ con __www.qualcosa.com/strumenti__.

# Esecuzione automatica

Per far sì che le funzionalità di IAQOS vengano eseguite automaticamente appena gli utenti le configurano, occorre configurare un [crontab](https://it.wikipedia.org/wiki/Crontab) per far sì che alcuni script in Python vengano eseguiti periodicamente.

Dalla riga di comando digitare:

`crontab -e`

(la prima volta che si esegue, vi verrà richiesto di scegliere un editor: scegliete _nano_)

Verrà aperto un file testuale di configurazione. In fondo al file aggiungere le seguenti righe:

```
0 * * * * cd /var/www/iaqos.online/html/IAQOS_Engine/iaqos-engine/ && python3 process_actions.py | bash >/dev/null 2>&1
*/17 * * * * cd /var/www/iaqos.online/html/IAQOS_Engine/iaqos-engine/ && python3 process_data.py >/dev/null 2>&1
```

__Nota__: di nuovo, prestate particolare attenzione ai percorsi dei file; se avete configurato tutto come indicato nel wiki, saranno quelli dell'esempio; se avrete fatto qualche personalizzazione la riga di crontab va modificata per rispecchiare l'effettiva posizione dei file sul vostro server

La prima riga indica che il comando viene eseguito al minuto 0 di ogni ora.

La seconda riga indica che il comando viene eseguito ogni 17 minuti.

È possibile scegliere altre temporizzazioni usando la sintassi di crontab (ad esempio si può utilizzare un [crontab generator](https://crontab-generator.org/) )

__Nota__: è particolarmente importante tarare questi cicli temporali sulla capacità del proprio server. Se questi cicli fossero troppo brevi si rischierebbe di richiedere al server di avviare troppi processi contemporaneamente  (es: il precedente non è ancora finito e invoco quello successivo perché è scattato il timer). Questo può portare a errori di sistema (es: finisce la memoria). Se, al contrario, fossero troppo lunghi, si rischierebbe di allungare eccessivamente (e inutilmente) i tempi di  esecuzione.

# FINE! 

Salviamo tutto: abbiamo finito! :)