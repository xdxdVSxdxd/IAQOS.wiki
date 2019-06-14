In questo documento, capiremo come funziona IAQOS.

# Cosa è IAQOS

IAQOS, tecnicamente, è un sistema che può ospitare simultaneamente molteplici processi di [machine](https://en.wikipedia.org/wiki/Machine_learning) e [deep](https://en.wikipedia.org/wiki/Deep_learning) learning  e di [analisi di linguaggio naturale](https://en.wikipedia.org/wiki/Natural_language_processing), applicabili su tanti tipi di dati differenti: tabellari, testi, immagini, video, suoni, coordinate.

Funziona attraverso una [API](https://en.wikipedia.org/wiki/Application_programming_interface) che permette di invocarne le funzionalità tramite protocollo [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol), scambiando dati in formato [JSON](https://en.wikipedia.org/wiki/JSON).

Ciò vuol dire che possiamo utilizzare il nostro browser web o tutti i comandi dei vari linguaggi di programmazione che possono effettuare richieste HTTP per invocare le funzioni di IAQOS.

# Gli utenti di IAQOS

Per utilizzare IAQOS è necessario autenticarsi con un nome utente e una password. Una volta autenticati si ottiene un __token__, uno speciale codice univoco che permette di utilizzare le funzioni disponibili.

## Creazione del primo utente di IAQOS

Nella cartella _iaqos-engine_ si trova il file __createfirstuser_DELETEMEAFTERUSING.php__: serve per creare il primo utente di IAQOS.

Editiamo il file con il comando:

`nano createfirstuser_DELETEMEAFTERUSING.php`

Nel file, modifichiamo le seguenti righe:

`$name = "IAQOS";`

`$role = "admin";`

`$pwd = password_hash('IAQOS',PASSWORD_BCRYPT);`

Mettiamo il nome dell'utente amministratore di IAQOS (in questo caso l'abbiamo chiamato direttamente IAQOS), lasciamo invariato il ruolo (vogliamo creare un primo utente come amministratore, per poter gestire tutto il resto) e sostituiamo lo __IAQOS__ nella riga _$pwd_ con una password sicura (almeno 8-10 caratteri, con minuscole, maiuscole, numeri e simboli).

Salviamo premendo CTRL-X e rispondendo Y alla richiesta di conferma.

Ora possiamo invocare questo file attraverso il nostro browser:

`http://iaqos.online/iaqos-engine/createfirstuser_DELETEMEAFTERUSING.php`

Se abbiamo configurato tutto correttamente, avremo creato il nostro primo utente di IAQOS, con cui fare tutto il resto.

Dalla riga di comando, cancellare il file:

`rm createfirstuser_DELETEMEAFTERUSING.php`

# I Domini

In IAQOS esiste il concetto dei domini.

Un dominio è un contesto. Per esempio, può corrispondere a un progetto: se io voglio fare due cose con IAQOS, per esempio imparare dalle storie che gli raccontano le persone, e generare nuove immagini a partire da un database di immagini esistenti, potrei configurare due domini, chiamandoli per esempio 'storie' e 'generatore_di_immagini'.

__Nota__: i nomi dei domini non possono contenere spazi.

# Come si invocano le funzioni di IAQOS

