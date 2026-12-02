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
# Proviamo, ad esempio, a cercare la parola "expression":

help.search("expression")

# Lo stesso risultato può essere ottenuto utilizzando l'operatore `??`:

??expression

# Se la ricerca è formata da più parole, è opportuno inserirla tra virgolette:

??"linear model"

# I risultati vengono generalmente riportati nel formato:

# nome_pacchetto::nome_funzione

# Il simbolo `::` separa quindi:
#
# - il nome del pacchetto;
# - il nome della funzione o dell'argomento documentato.
#
# Accanto a ogni risultato viene riportata anche una breve descrizione.

# --> domanda per te: prova a cercare nella documentazione di R la parola:

??matrix

# --> domanda per te: osserva i risultati.
#
#     In quali pacchetti si trovano?
#
#     Quali funzioni sembrano più pertinenti alla ricerca?


## Cercare aiuto in rete

# Se la documentazione di R non è sufficiente, possiamo utilizzare un motore
# di ricerca e descrivere con precisione il problema che vogliamo risolvere.
#
# Ad esempio, potremmo cercare:

# "come rinominare righe e colonne di un data frame in R"

# Spesso una ricerca in inglese restituisce un numero maggiore di guide,
# discussioni tecniche ed esempi. La stessa domanda può essere formulata così:

# "how to rename rows and columns of a data frame in R"

# Quando effettui una ricerca, prova a includere:
#
# - il linguaggio che stai utilizzando: R;
# - il tipo di oggetto coinvolto: vector, matrix, list o data frame;
# - l'operazione che vuoi eseguire;
# - l'eventuale messaggio di errore ricevuto.

# Ad esempio, una ricerca generica come:

# "non funziona data frame"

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


## Usare i video tutorial

# Se trovi difficile leggere la documentazione tecnica, puoi cercare anche
# video tutorial dedicati a R.
#
# Su YouTube sono disponibili tutorial di diverso livello, da quelli
# introduttivi fino ad argomenti più avanzati.
#
# Un esempio è disponibile qui:
#
# https://youtu.be/3RWb5U3X-T8
#
# Ricorda però che un video può riferirsi a una versione precedente di R
# o di un pacchetto. Quando possibile, confronta le informazioni trovate
# con la documentazione ufficiale.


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
#
# Esistono, ad esempio, pacchetti per:
#
# - importare e organizzare dati;
# - creare grafici;
# - eseguire analisi statistiche;
# - lavorare con dati biologici;
# - produrre mappe;
# - analizzare testi;
# - costruire applicazioni interattive.
#
# L'elenco dei pacchetti disponibili su CRAN può essere consultato qui:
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
# Il nome del pacchetto deve essere scritto tra virgolette:

install.packages("A3")

# L'installazione:
#
# - scarica il pacchetto da un repository, generalmente CRAN;
# - salva il pacchetto sul computer;
# - richiede normalmente una connessione a Internet;
# - deve essere eseguita soltanto la prima volta.
#
# Potrebbe essere necessario ripeterla se:
#
# - il pacchetto è stato rimosso dal computer;
# - utilizziamo R su un altro computer;
# - vogliamo installare una versione aggiornata.
#
# NOTA: l'installazione può essere effettuata soltanto in un ambiente nel
# quale disponiamo dei permessi necessari. In alcuni computer condivisi o
# gestiti da un'organizzazione tali permessi potrebbero essere limitati.


## Passaggio 2: caricare un pacchetto

# Dopo aver installato il pacchetto, dobbiamo caricarlo nella sessione
# di lavoro utilizzando la funzione `library()`:

library(A3)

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

# install.packages("A3")  # una volta sola: installa il pacchetto sul computer
# library(A3)             # a ogni nuova sessione: carica il pacchetto in R

# --> domanda per te: quale dei due comandi richiede che il nome del
#     pacchetto sia scritto tra virgolette?
#
# --> domanda per te: quale comando dovrai ripetere dopo avere chiuso
#     e riaperto R?


## Che cosa succede se un pacchetto non è installato?

# Se proviamo a caricare un pacchetto che non è stato ancora installato:

library(A3)

# R potrebbe restituire un messaggio simile a:

# Error in library(A3) : there is no package called 'A3'

# In questo caso dobbiamo prima installare il pacchetto:

install.packages("A3")

# e poi caricarlo:

library(A3)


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


## Consultare la documentazione di un pacchetto

# Per ottenere informazioni generali su un pacchetto già installato puoi
# utilizzare:

help(package = "A3")

# Per vedere l'elenco dei file di documentazione e delle funzioni esportate
# dal pacchetto puoi anche scrivere:

library(help = "A3")

# Molti pacchetti contengono inoltre documenti introduttivi più estesi,
# chiamati vignette.
#
# Per vedere le vignette disponibili per tutti i pacchetti installati:

vignette()

# Per cercare le vignette di un pacchetto specifico:

vignette(package = "A3")

# Non tutti i pacchetti contengono una vignetta. In quel caso R potrebbe
# non mostrare alcun documento.


## Cercare informazioni sull'installazione dei pacchetti

# Anche per imparare a installare e caricare i pacchetti possiamo applicare
# i metodi di ricerca appena incontrati.
#
# Ad esempio, possiamo cercare in rete:

# "come installare e caricare pacchetti in R"

# oppure, in inglese:

# "how to install and load packages in R"

# --> domanda per te: confronta i risultati delle due ricerche.
#
#     Quale delle due produce più risultati?
#
#     Hai trovato la differenza tra `install.packages()` e `library()`?


## Piccola esercitazione finale

# 1. Consulta la documentazione della funzione `head()`.

?head

# 2. Individua l'argomento con cui puoi scegliere il numero di righe
#    da visualizzare.

# 3. Usa `head()` per stampare le prime otto righe del dataset `USArrests`.

# Scrivi qui sotto il tuo comando:


# 4. Cerca nella documentazione di R le pagine che contengono la parola
#    "package".

??package

# 5. Come controllare quali pacchetti stai utilizzando nella sessione di lavoro
#
# A volte, soprattutto per garantire la futura riproducibilità del codice che stai scrivendo,
# è utile sapere quali pacchetti R stai utilizzando nella tua sessione di lavoro
# e in quale versione. In R esiste la funzione `sessionInfo()` per ottenere in output
# queste informazioni (cioè, l'elenco dei pacchetti che hai caricato nella tua sezione di lavoro
# e la loro versione).

sessionInfo()

# Domanda per te: 


# 6. Scegli un pacchetto disponibile su CRAN e individua:
#
#    - lo scopo del pacchetto;
#    - la sua pagina di documentazione;
#    - le eventuali vignette;
#    - almeno una funzione messa a disposizione dal pacchetto.


```
