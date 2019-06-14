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

Le funzioni di IAQOS si invocano con una chiamata HTTP di questo tipo:

`http://[dominio o IP del server]/IAQOS_Engine/iaqos-engine/?q={    "name": "[nome utente]", "pwd": "[password]",  "domain": "[nome dominio]", "function": "[nome funzione]", "params" : [    ]  }`

a __[dominio o IP del server]__ sostituiamo il dominio o l'indirizzo IP pubblico su cui abbiamo installato la nostra istanza di IAQOS.

__Nota__: se avete configurato tutto come nella pagina  Installazione del Wiki, il resto del percorso dell'indirizzo sarà corretto: se, invece, avete modificato la struttura delle cartelle, dovete rispecchiarla anche nell'indirizzo.

a __[nome utente]__ sostituiamo il nome utente di IAQOS che vogliamo utilizzare.

a __[password]__ sostituiamo la password dell'utente di IAQOS che vogliamo utilizzare.

__Nota__: se usiamo il protocollo HTTP, la password viaggerà in chiaro sulla rete. Questa è una falla di sicurezza. Se possibile, cerchiamo di installare una connessione protetta sui nostri server, e di usare il protocollo crittografato HTTPS. Per esempio, per installare HTTPS sul proprio server, si  può seguire [questa guida](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-18-04).

Per esempio, se volessimo usare il dominio web 'iaqos.online', il nome utente 'iaqos' e la password '12345678' per invocare la funzione 'getdomainlist' per vedere quali domini esistono nella mia istanza di IAQOS, potremmo aprire il browser e digitare nella riga dell'indirizzo:

`https://iaqos.online/IAQOS_Engine/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678",  "domain": "", "function": "getdomainlist", "params" : [    ]  }`

Ci verrebbe restituito un documento JSON di questo tipo:

```json
{"token":{"token":"aaaaaaaaaaaa","role":"admin","name":"IAQOS"},"params":{"name":"iaqos","pwd":"12345678","token":"","domain":"","function":"getdomainlist","params":[]},"result":{"domains":["test-domain","the-face-of-IAQOS","guerrilla","provaworkshop","IAQOS-guerrilla"]}}
```

Come si può vedere:

* viene generato un token 
* ci viene restituita la nostra chiamata iniziale (per esempio potremmo usarla per visualizzare la richiesta originale all'utente, o per tenere traccia a quale chiamata ha risposto IAQOS, se ne ho fatta più d'una simultaneamente)
* nel campo _results_ ci viene restituito il  risultato della nostra interazione, in questo caso un array JSON con l'elenco dei domini attivi su IAQOS

Nell'interagire con IAQOS, si possono scambiare files di diversi tipi (immagini, testi, suoni, video). Basta inviarli in modalità [POST](https://en.wikipedia.org/wiki/POST_(HTTP)) sul server nella stessa chiamata: per esempio da una pagina web che contiene un modulo di caricamento file. ([guardare questo esempio](https://github.com/xdxdVSxdxd/IAQOS/tree/master/IAQOS_Engine/iaqos-examples/examples_templates/simple-image-upload))

# Le Funzioni

Ci sono funzioni che possono usare solo gli utenti amministratori (con ruolo _admin_), e altre che possono usare tutti.

Tutte le funzioni ricevono parametri nell'array JSON _params_ che fa parte della richiesta.

Nell'invocare le funzioni si può ogni volta fare l'autenticazione o includendo il token (nei rispettivi campi della richiesta, rispettivamente _name_  e _pwd_, oppure _token_)

## Funzioni per amministratori

### createuser

Aggiunge un utente. 

Parametri:

* name
* pwd
* role

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "createuser", "params" : [  "name": "mariorossi" , "pwd": "1234556" , "role": "user"  ]  }`

### updateuser

Aggiorna un utente. 

Parametri:

* namefrom (il nome da modificare)
* name
* pwd
* role

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "createuser", "params" : [  "namefrom": "mariorossi", "name": "mariorossi" , "pwd": "abcdefg" , "role": "user"  ]  }`


### deleteuser

Rimuove un utente. 

Parametri:

* name

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "createuser", "params" : [  "name": "mariorossi"  ]  }`

## Funzioni per tutti gli utenti

### getdomainlist

Restituisce la lista dei domini attivi. 

Parametri:

* nessuno

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "getdomainlist", "params" : [    ]  }`

### getactionlist

Restituisce la lista delle possibili azioni configurabili sui domini. 

Per vedere cosa sono le Azioni, guardare [la pagina sul Wiki](https://github.com/xdxdVSxdxd/IAQOS/wiki/Le-Azioni).

Parametri:

* nessuno

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "getactionlist", "params" : [   ]  }`

### setactionindomain

Imposta una azione su un dominio.

Si indica un dominio e l'azione da attivarci sopra (per esempio una delle azioni disponibili con _getactionlist_

Parametri:

* domain
* action
* param1
* param2

Ogni tipo di azione ha parametri differenti. Per vedere come configurare i parametri delle varie azioni, [guardare questo esempio](https://github.com/xdxdVSxdxd/IAQOS/tree/master/IAQOS_Engine/iaqos-examples/examples_templates/set-action-on_domain)

Per vedere cosa sono le Azioni, guardare [la pagina sul Wiki](https://github.com/xdxdVSxdxd/IAQOS/wiki/Le-Azioni).

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678",  "domain": "testdomain", "function": "setactionindomain", "params" : [  "domain": "testdomain" , "action": "gan_image", "param1": "48", "param2": ""  ]  }`

### getdomainswithactionslist

Restituisce la lista delle azioni attualmente configurate sui domini.

Per vedere cosa sono le Azioni, guardare [la pagina sul Wiki](https://github.com/xdxdVSxdxd/IAQOS/wiki/Le-Azioni).

Parametri:

* nessuno

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "getdomainswithactionslist", "params" : [   ]  }`

### deactivateactionindomain

Disattiva una azione in un dominio.

Per vedere cosa sono le Azioni, guardare [la pagina sul Wiki](https://github.com/xdxdVSxdxd/IAQOS/wiki/Le-Azioni).

Parametri:

* domain

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "deactivateactionindomain", "params" : [  "domain": "testdomain" ]  }`

### addcontent

Aggiunge un contenuto a un dominio.

Parametri:

* domain
* content che è un qualsiasi contenuto rappresentabile con del testo, oppure una codifica BASE-64 di un contenuto multimediale (per esempio una immagine)
* type il [mime-type](https://en.wikipedia.org/wiki/Media_type) del contenuto
* label (opzionale: una etichetta da dare al contenuto)

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678z",  "domain": "", "function": "addcontent", "params" : [  "domain": "testdomain", "content": "questo è un contenuto testuale", "type": "text/plain" , "label" : "questa è l'etichetta che do al testo" ]  }`

### getTEXTSnetwork

Restituisce il network semantico del dominio.

Un network semantico in  IAQOS è rappresentato attraverso una struttura JSON che descrive i nodi (gli elementi del network) e i link (i loro collegamenti e relazioni). 

Viene rappresentato in JSON nel seguente modo:

```JSON
{
    nodes: [
        {
            id:	"1",
            domain: "test-domain",
            name: "ricchezza",
            weight: "8"
        }
        ...
    ],
    links: [
        {
            source: "132",
            target: "75",
            sourcename: "automobili",
            targetname: "traffico",
            weight: "4"
        }
        ...
    ]
}
```

__Nota__: i puntini di sospensione indicano che ci sono altri elementi negli array, dello stesso formato dei precedenti.

Parametri:

* nessuno, si indica solo il domain nella chiamata

Esempio: 

`https://iaqos.online/iaqos-engine/?q={    "name": "iaqos", "pwd": "12345678",  "domain": "testdomain", "function": "getTEXTSnetwork", "params" : [  ]  }`

### getKnowledgeAboutString

Data una stringa di testo, restituisce cosa IAQOS sa su di essa.

Parametri:

* string , una  qualsiasi stringa di testo
* limit (opzionale) per limitare i risultati a un certo numero, includendo solo i più rilevanti

Esempio: 

`https://iaqos.online/iaqos-engine/?q={"name": "iaqos", "pwd": "12345678","domain": "", "app": "", "function": "getKnowledgeAboutString", "params" : [  [ "string" , "cavolfiore"], [ "limit" , "50"]  ]  }`