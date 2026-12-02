Tutorial #2: 
FARE UNA HEATMAP DI dati di espressione UTILIZZANDO IL PACCHETTO PHEATMAP di R/BIOCONDUCTOR

Heatmaps
Un metodo comune per visualizzare i dati di espressione genica è con una heatmap, cioé una mappa in 2 dimensioni che mostra l'entità di un fenomeno (ad esempio, il livello di espressione dei geni) come gradiente di colore. La variazione del colore può essere di tonalità o intensità, fornendo al lettore evidenti indizi visivi su come il fenomeno è raggruppato o varia nello spazio.

Qui useremo il pacchetto R pheatmap per eseguire questa analisi con alcuni dati di espressione genica da noi creati, che chiameremo test.


# Per prima cosa, installiamo il pacchetto R pheatmap utilizzando la funzione install.packages()
install.packages("pheatmap")
# poi, carichiamo il pacchetto nella sessione di lavoro R con il comando library()
library(pheatmap)

# ora creiamo una matrice di dati di abbondanxa di geni da usare per fare la nostra heatmap.
# per farlo, selezionimo un sottoinsieme casuale di 55 righe dalla matrice m creata nel precedente tutorial
# possiamo pescare delle righe a caso con la funzione sample() di R, che ci permette di estratte il numero di elementi che vogliamo da un dato vettore
righe_a_caso <- sample( row.names(m), size=55, replace = FALSE )
# nella funzione qui sopra: 
#____il primo argomento definisce il vettore da cui pescare (nel nostro caso: le righe della matrice m )
#____il secondo argomento (size = 55) definisce quanti oggetti si vuole pescare (nel nostro caso, 55)
#____il terzo argomento (replace = FALSE) specifica se si può pescare più volte lo stesso oggetto oppure no (nel nostro caso, NO)

# con il comando seguente, creo una matrice chiamata test composta dalle 55 righe estratte a caso dalla matrice m e tutti i campioni di m 
test <- m[righe_a_caso, ]	
# DOMANDA per te:  con quale comando R puoi controllare che dimensioni ha questa matrice?

# DOMANDA per te: come creeresti una simile matrice chiamata test2 ma di 60 righe, pescate sempre a caso dalla matrice m?

# DOMANDA per te: dai uno sguardo alla matrice che hai fin qui creato. per farlo, stampala a video (digita tu qui di seguito il comando per farlo)

# e finalmente, creiamo una heatmap che:
#.....ci mostri i livelli di espressione dei geni nei diversi campioni come scala di colore dal blu (espressione più bassa) al rosso (espressione più alta)
#.....ci raggruppi i campioni (colonne) e i geni (righe) secondo andamenti di espressione simili
pheatmap(test)

# PER TE: salva l'immagine della heatmap appena creata e caricala su drive insieme agli script R generati come prodotto del lavoro di oggi
#*****congratulazioni, hai finito!!!*****
