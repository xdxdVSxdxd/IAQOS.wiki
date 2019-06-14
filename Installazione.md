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

Per prima cosa, assicuriamoci di avere i software di base nella loro versione più aggiornata.

Dalla riga di comando, eseguite:

`apt-get update`


apt-get install sudo
usermod -a -G sudo demo
nano /etc/ssh/sshd_config
