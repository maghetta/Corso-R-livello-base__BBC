---
title: Ottenere dati di espressione dalla banca dati NCBI GEO in R
---

```markdown
# Questo tutorial ti insegna i passaggi di base per ottenere dati di espressione dalla banca dati NCBI GEO
# utilizzando il pacchetto `GEOquery` di R/BIOCONDUCTOR

# Passaggio N.1: installare il pacchetto `GEOquery`

# Per installare un pacchetto BIOCONDUCTOR, devi utilizzare la funzione R `BiocManager::install()`.
# Ad esempio, per installare il pacchetto `GEOquery` di BIOCONDUCTOR, dovrai usare i seguenti due comandi R:
if (!require("BiocManager", quietly = TRUE)) install.packages("BiocManager") 
if (!requireNamespace('GEOquery')) {BiocManager::install("GEOquery")}

# Dei due comandi qui sopra:
# il primo installa il gestore di pacchetti Bioconductor, se non già presente sul computer;
# il secondo installa il pacchetto `GEOquery`, se non già presente sul computer.

# NOTA: mentre viene scaricato e installato in R/RStusio il pacchetto richiesto,
# vengono stampati a video un gran numero di messaggi.
# Al termine dell'installazione - SE AVVENUTA con successo - vedrai stampata
# la rassicurante scritta `(DONE)`


# Per verificare che l'installazione DEL PACCHETTO `GEOquery` sia avvenuta correttamente,
# prova a caricare il pacchetto nella tua sessione di lavoro corrente, utilizzando la funzione `library()`:
library(GEOquery)

###---> domanda per te: ipotizzando di aver appena scaricato e installato con successo sul tuo PC
# un pacchetto chiamato `pippo`, scrivi il comando R con cui caricheresti
# questo pacchetto nella tua sessione di lavoro.

# In R, puoi controllare i pacchetti caricati nel tuo spazio di lavoro con il seguente comando:
sessionInfo()
###---> domanda per te: lancia il comando `sessionInfo()` e usa il suo output
# per trovare risposta alla seguente domanda:
# con quale versione del pacchetto `GEOquery` stai lavorando? 

# Passaggio N.2: utilizzare il pacchetto `GEOquery` per scaricare un set di dati di espressione

# Nel nostro tutorial, utilizzeremo la serie di dati di espressione `GSE8597`
# dal database Gene Expression Omnibus (GEO).
# La pagina che descrive questa serie di dati nella banca dati NCBI GEO
# è accessibile qui: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE8597

###---> domanda per te: segui il link alla pagina indicato qui sopra, e:
# a. trova il titolo di questo set di dati, e copialo qui sotto.

# b. Traduci ora il titolo in italiano, e copia la traduzione qui sotto.

# c. scorri la pagina del set di dati fino a trovare la voce "samples" (=campioni):
#    quanti campioni sono inclusi in questo set di dati?

# d. quanti tipi diversi di campioni ci sono in questo set di dati?


# Ricorda che per ottenere maggiori informazioni su una funzione di R puoi usare il comando '?'
# ad esempio, puoi ottenere informazioni sulla funzione `sum()` con il seguente comando:
?sum
# Se stai usando R su RStudio, vedrai la pagina di manuale della funzione aprirsi nel riquadro in basso a destra.

###---> domanda per te: modificando in maniera opportuna il comando visto qui sopra, scrivi ora il comando R
# per ottenere maggiori informazioni sulla funzione denominata `getGEO()`.

# Usa il comando R che segue per scaricare il set di dati `GSE8597` dalla banca dati NCBI GEO
# nella tua sessione di lavoro R

gset <- getGEO("GSE8597", GSEMatrix = TRUE, AnnotGPL = TRUE)

###---> domanda per te: che tipo di oggetto è la variabile gset che hai appena creato?
# suggerimento: puoi usare la funzione `class()` per verificarlo

###---> domanda per te: che lunghezza ha l'oggetto `gset` che hai appena creato?
# suggerimento: puoi usare la funzione `length()` per verificarlo

# Usa il comando R che segue per creare una variabile chiamata "dati_espressione"
# che contenga i dati contenuti nel primo elemento dell'oggetto `gset`
dati_espressione <- gset[[1]]

# I dati di espressione che hai appena scaricato sono contenuti in un oggetto di tipo matrice
# composta di 54675 righe (== geni di cui sono stati misurati i livelli di espressione)
# e 16 colonne (== campioni di tipo diverso cui questi livelli di espressione di riferiscono),
# oltre ad altre informazioni sul tipo di campioni
# e la piattaforma sperimentale utilizzata per misurare l'espressione dei geni in questo set di dati.

###---> domanda per te: stampa a video il contenuto della variabile `dati_espressione`
# per avere un'idea del suo contenuto.

# Passaggio N.3: estrarre la matrice di dati di espresione dei geni
# con la funzione `exprs()` posso estrarre dall'oggetto `dati_espressione`
# la matrice di 54675 righe (== geni) x 16 colonne (== campioni), così:

m <- exprs(dati_espressione)

###---> domanda per te: scrivi i comandi R applicati alla matrice `m` che hai appena creato per:

# 1. controllare che dimensioni ha la matrice `m`

# 2. controllare che nomi hanno le colonne della matrice `m`

# 3. qual'è il nome della prima colonna della matrice `m` ?

# 4. come puoi visualizzare le prime 6 righe della matrice `m` ?


# Passaggio N.4: confrontare i livelli di espressione genica tra diversi campioni

# In R, con la funzione `summary()` applicata ad una matrice posso ottenere un riassunto dei valori
# minimi, massimi e medi delle varie colonne della matrice.

###---> domanda per te: prova ad applicare la funzione `summary()` alla matrice `m`

# In R, con la funzione `plot()` che hai conosciuto precedentemente puoi creare un grafico a dispersione
# per confrontare i livelli di abbondanza dei geni tra un campione (== una colonna della matrice `m`)
# e un altro (altra colonna della matrice `m`). Ad esempio, con il codice che segue creo un plot che
# mette a confronto i livelli di espressione di ciascun gene tra il primo e il secondo campione della matrice `m`:

x <- m[,1] 
y <- m[,2]
plot(x, y, main="confronto di espressione genica tra campioni 1 e 2", col.main="blue")

# NOTA: nel plot qui sopra, ogni punto rappresenta il livello di abbondanza di un gene.
# Tanto più il punto si trova sulla diagonale che divide il piano,
# tanto più i livelli di abbondanza di quel gene sono simili nei due campioni considerati.
# Nel plot posso evidenziare quanto simili sono i livelli di abbondanza dei geni nei due campioni considerati
# aggiungendo al plot una retta di regressione lineare, con il seguente codice R:

modello <- lm(y ~ x) 				# comando che calcola la regressione lineare
abline(modello, col = "red", lwd = 2, lty=2)	# comando che aggiunge la retta di regressione al plot

# in particolare, nella funzione `abline()` qui sopra: 
# col = "red"	--> definisce il colore della retta (color)
# lwd = 2 --> definisce lo spessore della retta (line width)
# lty = 2 --> definisce il tipo di retta: 1 = continua; 2 = tratteggiata (line type)

###---> domanda per te: prova a modificare il codice del plot qui sopra per:
# a.) creare un plot che confronti i livelli di abbondanza dei geni tra
#     il campione 1 e il campione 6. (modifica opportunamente  anche il titolo)
# b.) aggiungere una retta di regressione lineare al plot
#     che compaia come linea continua di colore "cyan"

###---> domandaccia per te: che differenza noti tra il primo e secondo plot?
# Secondo te sono più simili i campioni 1 e 2 o i campioni 1 e 6? Perché?
```
