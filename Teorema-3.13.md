Per ogni macchina di Turing multinastro esiste una macchina di Turing a nastro singolo equivalente.

DIMOSTRAZIONE. $\quad$ Mostriamo come convertire una macchina di Turing multinastro $\Large M$ in una $\Large TM\ S$ equivalente a nastro singolo.

L'idea chiave è quella di mostrare come simulare $\Large M$ con $\Large S$. Supponiamo che $\Large M$ abbia $\Large k$ nastri.

Allora $\Large S$ simula l'effetto di $\Large k$ nastri memorizzando le loro informazioni sul suo singolo nastro.

Essa utilizza il nuovo simbolo $\Large \\#$ come delimitatore per separare i contenuti dei diversi nastri.

Oltre al contenuto dei nastri, $\Large S$ deve tenere traccia delle posizioni delle testine.

Lo fa scrivendo un simbolo con un punto sopra per contrassegnare la posizione in cui si troverebbe la testina di quel nastro.

Pensate a questi come nastri e testine "virtuali". Come in precedenza, i simboli del nastro "puntati" sono semplicemente simboli nuovi che sono stati aggiunti all'alfabeto del nastro.

La figura seguente illustra come un singolo nastro può essere utilizzato per rappresentare tre nastri.

<div align="center">

![Screenshot 2025-01-22 013443](https://github.com/user-attachments/assets/7c92fc7a-481f-4bd9-860c-1d11a56bf701)

</div>

$\Large S = \"$ Su input $\Large w = w_1 \dots w_n$ :

1. Inizialmente $\Large S$ mette il suo nastro nel formato che rappresenta tutti i $\Large k$ nastri di $\Large M$. Il nastro formattato contiene $\Large \\#\overset{\cdot}{w_1}w_2\dots w_n\\#\overset{\cdot}{\sqcup}\\#\overset{\cdot}{\sqcup}\\#\dots\\#$

2. Per simulare una singola mossa, $\Large S$ scansiona il suo nastro dal primo $\Large \\#$, che segna l'estremità sinistra, al $\Large (k + 1)$ mo $\Large \\#$, che segna l'estremità di destra, per determinare i simboli puntati dalle testine virtuali. Successivamente $\Large S$ fa un secondo passaggio per aggiornare i nastri in accordo alla funzione di transizione di $\Large M$.

3. Se in qualsiasi momento $\Large S$ sposta una delle testine virtuali a destra su un $\Large \\#$, questa azione significa che $\Large M$ ha spostato la testina corrispondente sulla parte di nastro vuota non letta in precedenza. Quindi $\Large S$ scrive un simbolo blank in questa cella del nastro e sposta il contenuto del nastro, da questa cella fino al simbolo $\Large \\#$ più a destra, di una unità a destra. Poi prosegue la simulazione come prima. $\Large \"$