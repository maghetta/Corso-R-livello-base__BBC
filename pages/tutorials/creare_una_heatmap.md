---
title: Creare una heatmap in R
---

```markdown
# In questo tutorial imparerai a utilizzare il pacchetto pheatmap di R per creare mappe di calore (heatmap)
# a partire da dati di espressione genica. Imparerai a selezionare casualmente un sottoinsieme di geni,
# organizzare i dati in matrici e visualizzare graficamente i livelli di espressione nei diversi campioni,
# identificando gruppi di geni e campioni con profili di espressione simili attraverso il clustering gerarchico.

### Heatmaps
# Un metodo comune per visualizzare i dati di espressione genica è con una heatmap,
# cioé una mappa in 2 dimensioni che mostra l'entità di un fenomeno
# (ad esempio, il livello di espressione dei geni)
# come gradiente di colore. La variazione del colore può essere di tonalità o intensità,
# fornendo al lettore evidenti indizi visivi su come il fenomeno è raggruppato o varia nello spazio.

# In questo tutorial useremo il pacchetto `pheatmap` di R per generare una heatmap a partire da
# alcuni dati di espressione genica da noi generati, che salveremo in un oggetto di tipo matrice chiamato `test`.

# Per prima cosa, installiamo il pacchetto `pheatmap` di R utilizzando la funzione `install.packages()`
install.packages("pheatmap")

# Poi, carichiamo il pacchetto nella sessione di lavoro R con il comando `library()`
library(pheatmap)

# Ora creiamo una matrice di dati di livelli di abbondanxa di geni inventata, da usare per fare la nostra heatmap.
# Per farlo, selezionimo un sottoinsieme casuale di 55 righe dalla matrice `m` creata nel precedente tutorial

# La funzione `sample()` di R ci permette di estratte un numero di elementi che vogliamo da un dato vettore.
# Se la applichiamo al vettore delle righe della matrice `m`, potremo estrarre casualmente 55 righe da quest'ultima.
# Possiamo farlo con il seguente comando:

righe_a_caso <- sample( row.names(m), size=55, replace = FALSE )

# nella funzione qui sopra: 
#____il primo argomento definisce il vettore da cui pescare (nel nostro caso: le righe della matrice m )
#____il secondo argomento (size = 55) definisce quanti oggetti si vuole pescare (nel nostro caso, 55)
#____il terzo argomento (replace = FALSE) specifica se si può pescare più volte lo stesso oggetto oppure no (nel nostro caso, NO)

# con il comando seguente, creo una matrice chiamata `test` composta da:
#  - le 55 righe estratte a caso dalla matrice `m`
#  - tutti i campioni di `m`
test <- m[righe_a_caso, ]	

# DOMANDA per te: con quale comando R puoi controllare che dimensioni ha questa matrice?

# DOMANDA per te: come creeresti una simile matrice chiamata `test2` composta di 60 righe, pescate sempre a caso dalla matrice `m`?

# DOMANDA per te: con quale comando R puoi stampare a video il contenuto della matrice `test2` da te appena creata?

# DOMANDA per te: con quale comando R puoi visualizzare le prime 7 righe di questa matrice?

# Ora che abbiamo i nostri dati, creiamo una heatmap che:
#.....1. ci mostri i livelli di espressione dei geni nei diversi campioni in una scala di colore
#     che va dal blu (espressione più bassa) al rosso (espressione più alta)
#.....2. ci raggruppi i campioni (colonne) e i geni (righe) secondo andamenti di espressione simili
# Entrambe le cose azioni appena dette sono il risultato della funzione `pheatmap` applicata ai nostri dati

pheatmap(test)

# PER TE: salva l'immagine della heatmap appena creata e caricala su drive insieme agli script R
# generati come prodotto del lavoro di oggi

# DOMANDA per te: con quale comando R puoi creare una analoga heatmap per la matrice di dati `test2`?
```
