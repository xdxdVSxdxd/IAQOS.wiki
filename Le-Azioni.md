Le Azioni sono le particolari funzionalità di machine learning, deep learning e analisi di linguaggio naturale che si possono attivare sui vari domini.

Su ogni dominio è possibile configurare una azione per volta (per esempio tramite il comando __setactionindomain__ della API).

Le azioni operano sulle cartelle, sui file e sul database di ogni dominio.

Ogni dominio ha una struttura delle cartelle come la seguente:

```
[DIR]	AUDIO/
[DIR]	COORDINATES/
[DIR]	ENTITIES/
[DIR]	IMAGES/	
[DIR]	IMAGES_PROCESSED/
[DIR]	MODELS/
[DIR]	OUTPUTS/
[DIR]	SUBJECTS/
[DIR]	TEXTS/
[DIR]	VIDEO/
```

La cartella _AUDIO_ contiene i file audio che sono stati caricati sul dominio.

La cartella _COORDINATES_ contiene i file geografici che sono stati caricati sul dominio (ad esempio KML, Shapefile).

La cartella _ENTITIES_ contiene i file JSON che sono stati caricati sul dominio.

La cartella _IMAGES_ contiene i file immagine che sono stati caricati sul dominio. Questi vengono subito elaborati per essere ottimizzati per l'elaborazione. Il risultato dell'ottimizzazione viene messo in _IMAGES_PROCESSED_.

La cartella _MODELS_ contiene i modelli di machine/deep learning addestrati.

La cartella _OUTPUTS_ contiene i file generati dall'azione (per esempio le immagini generate da una GAN).

La cartella _SUBJECTS_ contiene dei piccoli file JSON che descrivono le [Named Entities](https://en.wikipedia.org/wiki/Named-entity_recognition) identificate nei testi caricati sul dominio.

La cartella _TEXTS_ contiene i file di testo caricati sul dominio.

La cartella _VIDEOS_ contiene i file video caricati sul dominio.

Ogni azione che viene configurata nei domini:

* prende i dati, i file e le informazioni contenuti nel dominio
* li elabora secondo la specifica funzionalità
* salva il modello della rete  neurale addestrata nella cartella MODELS (per poi quindi riutilizzarlo le volte successive, per portare avanti l'addestramento con l'arrivo di nuovi contenuti)
* salva i risultati nella cartella OUTPUTS

# Come vengono eseguite le azioni

Visto il grande carico computazionale corrispondente ad ogni azione, queste vengono eseguite con un limitato grado di parallelismo.

Ciò vuol dire che se in una istanza di IAQOS dovessero essere presenti, per esempio, 4 domini, ognuno con una azione configurata, e se il livello di parallelismo fosse impostato a 2, solo 2 azioni per volta verrebbero eseguiti.

Nell'ultima parte della [configurazione di IAQOS](https://github.com/xdxdVSxdxd/IAQOS/wiki/Installazione) abbiamo visto come si crei un _crontab_ per automatizzare l'esecuzione dei task ripetitivi. Per esempio abbiamo impostato l'esecuzione automatica delle azioni ogni 15 minuti.

Ciò vuol dire che ogni 15 minuti IAQOS controlla se sta eseguendo un numero di azioni minori a 2. Se ciò fosse vero, IAQOS avvierebbe altre azioni, altrimenti aspetterebbe il prossimo ciclo.

Ciò vuol dire che prima che la n-esima azione venga eseguita potrebbe passare del tempo. Ad esempio, nel caso di Torpignattara, in cui abbiamo dozzine di domini configurati, in un workshop abbiamo impostato i contenuti dell'elaborazione, e abbiamo guardato i risultati la mattina successiva.

# Come è fatta una azione

Ogni azione è composta da due file:

* process_inputs.py
* running.py

Il primo si occupa di preparare gli input (file, database...) per l'elaborazione. È questo il momento in cui le immagini vengono ottimizzate, i video ridimensionati per diminuire il  carico computazionale, eccetera.

Il secondo si occupa di addestrare i modelli di ML/DL, e di usarli per generare gli output.

Il primo dovrebbe completare la sua azione in pochi istanti. Il secondo può impiegare anche diverse ore (o giorni, se stiamo elaborando grandi quantità di dati o se stiamo facendo azioni complesse).

# Quali le azioni disponibili e i loro parametri

Nel seguito si descrivono le azioni  disponibili su IAQOS.

È possibile consultare [l'esempio di configurazione delle azioni sui domini](https://github.com/xdxdVSxdxd/IAQOS/tree/master/IAQOS_Engine/iaqos-examples/examples_templates/set-action-on_domain) per vedere le modalità di configurazione delle singole tipologie.

## gan_image

Implementa una [Generative Adversarial Network](https://en.wikipedia.org/wiki/Generative_adversarial_network), che è una particolare forma di rete neurale profonda divisa in due componenti:

* la prima, date una serie di immagini, si addestra per capire cosa le accomuni, per riconoscere quali immagini sono dello stesso tipo (per esempio, se ho una serie di immagini di cavalli, posso usarla per ottenere un riconoscitore di immagini che contengono cavalli)
* la seconda genera immagini per tentare di "fregare" la prima

Mettendole insieme, quindi, si ottiene un duplice risultato:

* un riconoscitore di immagini di un certo tipo (es: immagini di cavalli)
* un generatore di immagini di un certo tipo (es: un generatore di nuove immagini di cavalli)

La GAN utilizza solo un parametro, che si chiama filtro di convoluzione

## style_transfer

Lo [Style Transfer](https://en.wikipedia.org/wiki/Neural_Style_Transfer) è una particolare tipologia di rete neurale profonda che, data una immagine di riferimento, permette di rielaborare altre immagini per dargli il suo stesso stile (es: se l'immagine di riferimento è uno o più di uno dei quadri di van Gogh, posso trasformare le altre immagini per farle sembrare quadri di van Gogh)

Per lo Style Transfer:

* il parametro 1: URL dell'immagine di cui si vuole copiare lo stile.
* il parametro 2: la dimensione massima a cui si vuole analizzare le immagini (più grandi vuol dire più memoria necessaria e più CPU)

## imagenet

Si utilizza il database [Imagenet](http://www.image-net.org/) per classificare le immagini. Date le immagini caricate sul dominio, quindi, queste verranno elaborate per riconoscere cosa contengono (per esempio in una immagine di un aeroporto si potrebbe riconoscere un aereo, la torre di controllo, una valigia eccetera).
I risultati vengono salvati come piccoli file JSON nella cartella OUTPUTS (ad esempio l'immagine "159.jpg" genererebbe nella cartella OUTPUTS il file "159.json", che contiene gli oggetti riconosciuti nell'immagine, con delle label in inglese, per esempio "airplane", "suitcase" eccetera)

L'azione non prende alcun parametro.

## audio_process

Come la GAN, però applicata all'audio.

I file audio caricati sul dominio vengono usati per addestrare la rete neurale a riconoscere audio dello stesso genere, e il generatore viene utilizzato per generare nuovi file audio dello stesso genere.

Ad esempio si possono usare delle musiche per generare musiche simili, oppure una voce per generare voci simili, o dei soundscape particolari (i suoni della spiagga in una giornata di mare, i suoni delle fabbriche...) per generare soundscape simili.

In aggiunta, se il riconoscitore riconosce del testo negli audio (ad esempio delle persone che parlano, in una delle 54 lingue supportate) trascriverà questo testo in un piccolo file JSON nella cartella output (es: se il file "459.mp3" dovesse contenere delle voci, il testo di quello che dicono verrebbe salvato nella cartella OUTPUTS nel file "459.json").

L'azione non prende alcun parametro. 

## stories

Una rete neurale profonda che prende in ingresso dei testi per alimentare una base di conoscenza, per poi essere in grado di generare testi coerenti con quelli in input. Un "ascoltatore di storie" che poi è in grado di generarne di nuove a partire dalla conoscenza accumulata da quelle in input (una sorta di GAN per testi).

I testi in input generano testi in output sotto forma di file JSON.

È particolarmente interessante utilizzare le funzioni _getTEXTSnetwork_ e _getKnowledgeAboutString_ accoppiate a questo tipo di azione.

L'azione non prende alcun parametro.

# Come implementare una nuova azione

Per implementare una nuova azione è sufficiente:

* creare una nuova cartella nella cartella _actions_ di _iaqos-engine_
* creare al suo interno un file _process_inputs.py_ che contiene uno script in Python che prepara l'input per l'elaborazione
* creare all'interno della cartella un file _running.py_ che addestra il modello (utilizzando Tensorflow, Keras o Human Ecosystems) e produce gli output

Sia __running.py__ che __process_inputs.py__ prendono come parametri:

* dominio
* param1
* param2


