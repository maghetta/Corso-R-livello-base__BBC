---
title: Aiuto e Pacchetti in R
---

```markdown
## Ottenere aiuto e utilizzare i pacchetti in R

# In questo tutorial imparerai:
#
# - come consultare la documentazione di una funzione R di cui conosci il nome;
# - come cercare una funzione quando non ne conosci ancora il nome;
# - che cosa sono i pacchetti di R;
# - come installare e caricare un pacchetto;
# - come controllare quali pacchetti stai utilizzando nella sessione di lavoro.


## Ottenere aiuto su una funzione R di cui conosci il nome

# R è un linguaggio molto ben documentato ed è supportato da una comunità
# di utenti ampia e attiva. Immagina di conoscere già il nome di una funzione R
# che vuoi usare, pensa ad esempio alle funzioni R che hai conosciuto nei tutorial
# svolti fin qui, ma di avere dubbi su come utilizzarla, o su come modificarne il
# comportamento di default. Ad esempio, di non sapere quali argomenti accetta.

# In questo caso puoi aprire la relativa pagina di documentazione digitando:
# `?<nome_della_funzione>`. Così ad esempio, per aprire la pagina di documentazione
# della funzione `row.names()` puoi utilizzare il comando:
?row.names

# Domanda per te:
# 1. quale comando R useresti per consultare la documentazione della funzione `round()`?
# 2. cosa fa questa funzione?
# 3. utilizza la funzione `round()` per stampare a video il valore di pi greco (3.1415926535)
#    arrotondato alla 3a cifra decimale


# Esiste anche un altro modo per consultare la pagina di documentazione
# di una data funzione R di tuo interesse.
# Ad esempio, puoi aprire la documentazione della funzione `row.names()` digitando il comando:
help(row.names)

# Domanda per te: utilizzando la funzione `help()` in modo simile a quanto appena visto qui sopra, quale comando R useresti per
#  accedere alla documentazione della funzione `sum()` ?



# Entrambi i comandi appena visti aprono la stessa pagina di documentazione.


## Come leggere la documentazione di una funzione

# A una prima lettura, la documentazione di una funzione R potrebbe sembrare
# piuttosto complessa.
#
# Non ti spaventare! Non è necessario comprendere immediatamente ogni riga.
#
# Per iniziare, concentrati soprattutto sulle seguenti sezioni:

# 1. Description
#    Fornisce una breve descrizione di ciò che fa la funzione.

# 2. Usage
#    Mostra la sintassi generale della funzione e l'ordine dei suoi argomenti.

# 3. Arguments
#    Descrive gli argomenti che la funzione può ricevere in input.

# 4. Value
#    Spiega quale risultato viene restituito dalla funzione.

# 5. Examples
#    Contiene esempi di utilizzo della funzione.
#    In genere si trova nella parte finale della pagina.

# --> domanda per te: consulta la documentazione di `sum()`.
#
#     Qual è lo scopo della funzione?
#
#     Quali argomenti può ricevere?
#
#     Riesci a individuare almeno un esempio di utilizzo?


## Eseguire gli esempi presenti nella documentazione

# Se vuoi visualizzare ed eseguire gli esempi associati a una funzione,
# puoi utilizzare `example()` specificando il nome della funzione:

example(sum)

# R eseguirà nella console gli esempi presenti nella relativa documentazione.

# --> domanda per te: puoi passare alla funzione `sum()` argomenti diversi?
#     ad esempio, potresti sommare: x=5 e y=c(45,89,567)? se si, con quale comando?


## Cercare aiuto quando non conosci il nome della funzione

# A volte sappiamo che cosa vogliamo fare, ma non conosciamo il nome della
# funzione R da utilizzare.
#
# In questo caso possiamo seguire diverse strade.


## Cercare una parola chiave nella documentazione di R

# La funzione `help.search()` cerca una o più parole chiave nelle pagine
# della documentazione disponibili nella nostra installazione di R.
#
# Proviamo, ad esempio, a cercare tutte le funzioni R legate alla parola "clustering":

help.search("clustering")

# Lo stesso risultato può essere ottenuto utilizzando l'operatore `??`:

??clustering

# Se la ricerca è formata da più parole, è opportuno inserirla tra virgolette:

??"violin plot"

# I risultati vengono generalmente riportati nel formato:

# nome_pacchetto::nome_funzione

# Il simbolo `::` separa quindi:
#
# - il nome del pacchetto (a sx del simbolo `::`);
# - il nome della funzione o dell'argomento documentato (a dx del simbolo `::`).
#
# Accanto a ogni risultato viene riportata anche una breve descrizione.

# --> domanda per te: modificando uno dei due esempi appena mostrai (`??"violin plot"`
# o `help.search("clustering")`), prova a cercare tutte le funzioni R legate alla parola
# "heatmap".
#    Nel risultato che hai ottenuto con la tua ricerca, sai individuare quale
# funzione R puoi usare per creare una heatmap (in inglese, "draw a heatmap")?



## Cercare aiuto in rete

# Se la documentazione di R non è sufficiente, possiamo utilizzare un motore
# di ricerca e descrivere con precisione il problema che vogliamo risolvere,
# oppure rivolgere la nostra domanda direttamente ad una intelligenza artificaile.
#
# Ad esempio, potremmo cercare:

# "come rinominare righe e colonne di un data frame in R"
# oppure "come creare un violin plot in R"

# In linea generale, quando effettui una ricerca per ottenere aiuto
# con un comando o codice di programmazione, prova a specificare sempre:
#
# - il linguaggio di programmazione che stai utilizzando (es. R);
# - l'operazione che vuoi eseguire;
# - l'eventuale messaggio di errore ricevuto e che vuoi risolvere.

# Ad esempio, una ricerca generica come:

# "non funziona il data frame"

# sarà probabilmente poco efficace.
#
# Una ricerca più precisa potrebbe invece essere:

# "R error undefined columns selected data frame"

# --> domanda per te: cerca in rete come visualizzare le prime otto righe
#     di un data frame in R.
#
#     Quale funzione hai trovato?
#
#     Quale argomento permette di richiedere esattamente otto righe?



## Che cosa sono i pacchetti di R?

# R mette a disposizione un insieme di funzioni di base, utilizzabili subito
# dopo l'avvio del programma.
#
# I pacchetti sono collezioni aggiuntive di:
#
# - funzioni;
# - dataset;
# - documentazione;
# - esempi;
# - strumenti dedicati a compiti specifici.


# Esistono, ad esempio, pacchetti per:
#
# - importare e organizzare dati;
# - creare grafici;
# - eseguire analisi statistiche;
# - lavorare con dati biologici;
# - produrre mappe;
# - analizzare testi;
# - costruire applicazioni interattive.
# - [...e per tantissimi altri scopi...]

# L'elenco completo dei pacchetti aggiuntivi che puoi installare in R è
# disponibile sul sito ufficiale denominato The Comprehensive R Archive Network (CRAN):
#
# https://cloud.r-project.org/web/packages/available_packages_by_name.html


## Installare e caricare un pacchetto: due operazioni diverse

# Per utilizzare un pacchetto dobbiamo distinguere due passaggi:
#
# 1. installare il pacchetto sul computer;
# 2. caricare il pacchetto nella sessione di R in corso.
#
# Queste due operazioni non sono equivalenti.


## Passaggio 1: installare un pacchetto

# Per installare un pacchetto utilizziamo la funzione `install.packages()`.
#
# Il nome del pacchetto deve essere scritto tra virgolette. Ad esempio,
# per installare un pacchetto R che si chiama `AcademicThemes` utilizzeremo il comando:

install.packages("AcademicThemes")

# L'installazione:
#
# - scarica il pacchetto da un repository, generalmente CRAN;
# - salva il pacchetto sul computer locale su cui si sta lavorando;
# - richiede una connessione a Internet funzionante;
# - deve essere eseguita soltanto la prima volta che si utilizza un pacchetto.


## Passaggio 2: caricare un pacchetto

# Dopo aver installato il pacchetto, per utilizzarlo
# dobbiamo caricarlo nella sessione di lavoro R attiva.
# Per caricare un pacchetto R nella nostra sessione di lavoro
# utilizzando la funzione `library()`.
# Ad esempio, per carcare il pacchetto `AcademicThemes` utilizzeremo il comando:

library(AcademicThemes)

# In `library()` il nome del pacchetto viene normalmente scritto senza
# virgolette.
#
# Il caricamento:
#
# - rende disponibili le funzioni del pacchetto;
# - vale soltanto per la sessione di R in corso;
# - deve essere ripetuto ogni volta che riavviamo R e vogliamo utilizzare
#   nuovamente quel pacchetto.

# Riassumendo:

# install.packages("AcademicThemes")  # una volta sola: installa il pacchetto sul computer
# library(AcademicThemes)             # a ogni nuova sessione: carica il pacchetto in R

# --> domanda per te: quale dei due comandi qui sopra richiede che il nome del
#     pacchetto sia scritto tra virgolette?
#
# --> domanda per te: quale dei due comandi qui sopra dovrai ripetere dopo avere chiuso
#     e riaperto il programma R/RStudio?


## Che cosa succede se un pacchetto non è installato?

# Se proviamo a caricare un pacchetto che non è stato ancora installato:

library(A3)

# R potrebbe restituire un messaggio simile a:

# Error in library(A3) : there is no package called 'A3'

# In questo caso dobbiamo prima installare il pacchetto con il comando 'install.packages()',
e poi caricarlo nella sessione di lavoro R con il comando 'library()'


## Utilizzare una funzione indicando esplicitamente il pacchetto

# È possibile richiamare una funzione di un pacchetto anche senza caricare
# l'intero pacchetto con `library()`.
#
# La sintassi generale è:

# nome_pacchetto::nome_funzione()

# Ad esempio:

utils::head(USArrests)

# Questa sintassi è particolarmente utile quando:
#
# - vogliamo indicare chiaramente da quale pacchetto proviene una funzione;
# - pacchetti differenti contengono funzioni con lo stesso nome;
# - vogliamo utilizzare una sola funzione senza caricare tutto il pacchetto.


## Controllare i pacchetti della sessione di lavoro

# A volte, soprattutto per garantire la futura riproducibilità del codice che stai scrivendo,
# è utile sapere quali pacchetti R stai utilizzando nella tua sessione di lavoro
# e in quale versione. In R esiste la funzione `sessionInfo()` per ottenere in output
# queste informazioni (cioè, l'elenco dei pacchetti che hai caricato nella tua sezione di lavoro
# e la loro versione).

# La funzione `sessionInfo()` mostra informazioni sulla sessione corrente,
# tra cui:
#
# - la versione di R;
# - il sistema operativo;
# - le impostazioni locali;
# - i pacchetti collegati alla sessione;
# - altri pacchetti caricati nello spazio dei nomi.

sessionInfo()

# --> domanda per te: esegui `sessionInfo()` e individua la versione di R
#     che stai utilizzando.
#
# --> domanda per te: riesci a individuare i pacchetti attualmente collegati
#     alla tua sessione?



## [extra] Piccola esercitazione finale

# 1. Scrivi il comando R per accedere alla documentazione della funzione `head()`.

# 2. Individua quale è l'argomento della funzione `head()` con cui
#    puoi scegliere il numero esatto di righe da visualizzare.

# 3. Scrivi il comando R per stampare a video le prime nove righe del dataset `USArrests`.

# 4. Cerca nella documentazione di R le pagine che contengono la parola
#    "package".

# 5. Scrivi il comando R che ti permette di controllare quali pacchetti stai utilizzando nella sessione di lavoro


# Domanda per te: 


# 6. Scegli un pacchetto disponibile su CRAN e individua:
#
#    - lo scopo del pacchetto;
#    - la sua pagina di documentazione;
#    - le eventuali vignette;
#    - almeno una funzione messa a disposizione dal pacchetto.


```
