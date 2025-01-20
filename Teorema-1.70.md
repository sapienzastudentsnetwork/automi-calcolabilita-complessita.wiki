**Pumping lemma** Se $\Large A$ è un linguaggio regolare, allora esiste un numero $\Large p$ (la lunghezza del pumping) tale che se $\Large s$ è una qualsiasi stringa in $\Large A$ di lunghezza almeno $\Large p$, allora $\Large s$ può essere divisa in tre parti, $\Large s = xyz$, soddisfacenti le seguenti condizioni:

1. per ogni $\Large i \geq 0,\ xy^iz \in A$,

2. $\Large |\ y | > 0$, e

3. $\Large |\ xy | \leq p$.

Ricordiamo che $\Large |\ s\ |$ rappresenta la lunghezza della stringa $\Large s$, $\Large y^i$ indica $\Large i$ copie di $\Large y$ concatenate insieme, e $\Large y^0$ è uguale a $\Large \epsilon$.

Quando $\Large s$ è divisa in $\Large xyz$, $\Large x$ o $\Large z$ potrebbe essere $\Large \epsilon$, ma la condizione 2 dice che $\Large y \neq \epsilon$.

Osserva che senza la condizione 2 il teorema sarebbe banalmente vero. La condizione 3 afferma che le parti $\Large x$ e $\Large y$ insieme hanno lunghezza al più $\Large p$.

È una condizione tecnica supplementare che ogni tanto troviamo utile quando dimostriamo che alcuni linguaggi non sono regolari.

---

IDEA. $\quad$ Sia $\Large M = (Q,\ \Sigma,\ \delta,\ q_1,\ F)$ un $\Large DFA$ che riconosce $\Large A$. Assegniamo alla lunghezza del pumping $\Large p$ il numero degli stati di $\Large M$.

Mostriamo che ogni stringa $\Large s$ in $\Large A$ di lunghezza almeno $\Large p$ può essere divisa nelle tre parti $\Large xyz$, soddisfacenti le nostre tre condizioni.

Cosa accade se nessuna stringa in $\Large A$ è di lunghezza almeno $\Large p$? Allora il nostro compito è perfino più facile perché il teorema diventa *banalmente* vero:

ovviamente le tre condizioni valgono per tutte le stringhe di lunghezza almeno $\Large p$ se non vi è alcuna di tali stringhe.

Se $\Large s$ in $\Large A$ ha lunghezza almeno $\Large p$, consideriamo la sequenza di stati che $\Large M$ attraversa nella computazione con input $\Large s$.

Inizia con lo stato iniziale $\Large q_1$, poi va per esempio in $\Large q_3$, poi per esempio in $\Large q_{20}$, poi in $\Large q_9$, e così via, finché raggiunge la fine di $\Large s$ nello stato $\Large q_{13}$.

Se $\Large s$ è in $\Large A$, sappiamo che $\Large M$ accetta $\Large s$, quindi $\Large q_{13}$ è uno stato accettante.

Se supponiamo che $\Large n$ sia la lunghezza di $\Large s$, la sequenza di stati $\Large q_1,\ q_3,\ q_{20},\ q_9, \dots\ ,\ q_{13}$ ha lunghezza $\Large n + 1$.

Poiché $\Large n$ è almeno $\Large p$, sappiamo che $\Large n + 1$ è più grande di $\Large p$, il numero dì stati di $\Large M$.

Quindi, la sequenza deve contenere uno stato che si ripete. Questo risultato è un esempio del **principio della piccionaia** (*pigeonhole principle*), un nome di fantasia per il fatto piuttosto ovvio che se $\Large p$ piccioni sono messi in nna piccionaia con meno di $\Large p$ nicchie, qualche nicchia deve avere più di un piccione in essa.

La figura seguente mostra la stringa $\Large s$ e la sequenza di stati che $\Large M$ attraversa quando elabora $\Large s$. Lo stato $\Large q_9$ è quello che si ripete.

<div align="center">

![Screenshot 2025-01-20 165640](https://github.com/user-attachments/assets/85f4f0c5-c9ac-4a02-a448-ac526a624a4e)

</div>

Ora dividiamo $\Large s$ nelle tre componenti $\Large x,\ y\ \text{e}\ z$. La componente $\Large x$ è la parte di $\Large s$ che compare prima di $\Large q_9$, la componente $\Large y$ è la parte tra le due occorrenze di $\Large q_9$ e la componente $\Large z$ è la parte restante di $\Large s$, che viene dopo la seconda occorrenza di $\Large q_9$.

Quindi $\Large x$ porta $\Large M$ dallo stato $\Large q_1$ a $\Large q_9$, $\Large Y$ riporta $\Large M$ da $\Large q_9$ a $\Large q_9$ e $\Large z$ porta $\Large M$ da $\Large q_9$ allo stato accettante $\Large q_{13}$, come mostrato nella figura seguente.

<div align="center">

![Screenshot 2025-01-20 170512](https://github.com/user-attachments/assets/237f054a-64fe-47c9-a6eb-aabe1df39a28)

</div>

Vediamo perché questa divisione di $\Large s$ soddisfa le tre condizioni. Supponiamo di eseguire $\Large M$ su input $\Large xyyz$.

Sappiamo che $\Large x$ porta $\Large M$ da $\Large q_1$ a $\Large q_9$, e poi il primo $\Large y$ lo riporta da $\Large q_9$ a $\Large q_9$, come fa il secondo $\Large y$ e poi $\Large z$ lo porta in $\Large q_{13}$.

Essendo $\Large q_{13}$ uno stato accettante, $\Large M$ accetta l'input $\Large xyyz$. Analogamente, esso accetterà $\Large xy^iz$ per ogni $\Large i > 0$.

Nel caso $\Large i = 0,\ xy^iz = xz$, che è accettata per ragioni analoghe. Questo prova la condizione 1.

Per verificare la condizione 2, vediamo che $\Large |\ y | > 0$, poiché era la parte di $\Large s$ tra due diverse occorrenze dello stato $\Large q_9$.

Per ottenere la condizione 3, ci assicuriamo che $\Large q_9$ sia la prima ripetizione nella sequenza.

Per il principio della piccionaia, i primi $\Large p + 1$ stati nella sequenza devono contenere una ripetizione. Quindi, $\Large |\ xy | \leq p$.

---

DIMOSTRAZIONE $\quad$ Sia $\Large M = (Q,\ \Sigma,\ \delta,\ q_1,\ F)$ un $\Large DFA$ che riconosce $\Large A$ e sia $\Large p$ il numero di stati di $\Large M$.

Sia $\Large s = s_1s_2 \dots\ s_n$ una stringa in $\Large A$ di lunghezza $\Large n$, dove $\Large n \geq p$.

Sia $\Large r_1,\dots\ ,\ r_{n+1}$ la sequenza di stati attraversati da $\Large M$ mentre elabora $\Large s$, quindi $\Large r_{i+1} = \delta(r_i,\ s_i)$ per $\Large 1 \leq i \leq n$.

Questa sequenza ha lunghezza $\Large n + 1$, che è almeno $\Large p + 1$. Due tra i primi $\Large p + 1$ elementi nella sequenza devono essere lo stesso stato, per il principio della piccionaia.

Chiamiamo il primo di questi $\Large r_j$ e il secondo $\Large r_l$. Poiché $\Large r_l$ si presenta tra le prime $\Large p + 1$ posizioni in una sequenza che inizia in $\Large r_l$, abbiamo $\Large l \leq p + 1$.

Ora sia $\Large x = s_1 \dots\ s_{j - 1},\ y = s_j \dots\ s_{l - 1}\$ e $\Large z = s_l \dots\ s_n$.

Poiché $\Large x$ porta $\Large M$ da $\Large r_1$ a $\Large r_j$, $\Large y$ porta $\Large M$ da $\Large r_j$ a $\Large r_j$ e $\Large z$ porta $\Large M$ da $\Large r_j$ a $\Large r_{n + l}$, che è uno stato accettante, $\Large M$ deve accettare $\Large xy^iz$ per $\Large i \geq 0$.

Sappiamo che $\Large j \neq l$, perciò $\Large |\ Y | > 0$; e $\Large l \leq p + 1$, perciò $\Large |\ xy | \leq p$. Quindi tutte le condizioni del pumping lemma sono rispettate.