Per ogni automa finito non deterministico esiste un automa finito deterministico equivalente.

---

**IDEA**. $\quad$ Se un linguaggio è riconosciuto da un $\Large NFA$, allora dobbiamo mostrare l'esistenza di un $\Large DFA$ che lo riconosce.

L'idea è trasformare l' $\Large NFA$ in un $\Large DFA$ equivalente che simula l' $\Large NFA$. Ricorda la strategia "lettore come automa" per progettare automi finiti.

Come simuleresti l' $\Large NFA$ se stessi immaginando di essere un $\Large DFA$? Cosa devi memorizzare dell'elaborazione della stringa di input?

Negli esempi degli $\Large NFA$, mantenevi traccia dei vari rami della computazione ponendo un dito su ogni stato che potrebbe essere attivo in specificati punti nell'input.

Aggiornavi la simulazione muovendo, aggiungendo e rimuovendo dita in base al modo in cui l' $\Large NFA$ opera.

Tutto quello di cui dovevi tenere traccia era l'insieme degli stati che avevano dita su essi.

Se $\Large k$ è il numero degli stati dell' $\Large NFA$, esso ha $\Large 2^k$ sottoinsiemi di stati.

Ogni sottoinsieme corrisponde a una delle possibilità che il $\Large DFA$ deve ricordare, quindi il $\Large DFA$ che simula l' $\Large NFA$ avrà $\Large 2^k$ stati.

Ora noi dobbiamo capire quali saranno lo stato iniziale e gli stati accettanti del $\Large DFA$, e quale sarà la sua funzione di transizione.

Possiamo discutere di questo più facilmente dopo aver introdotto alcune notazioni formali. 

---

**DIMOSTRAZIONE** $\quad$ Sia $\Large N = (Q,\ \Sigma,\ \delta,\ q_0,\ F)$ l' $\Large NFA$ che riconosce un linguaggio $\Large A$.

Costruiamo un $\Large DFA\ M = (Q',\ \Sigma,\ \delta',\ q_{0}',\ F')$ che riconosce $\Large A$.

Prima di fare la costruzione completa, consideriamo inizialmente il caso più semplice in cui $\Large N$ non ha $\Large \epsilon$ - archi.

In seguito considereremo gli $\Large \epsilon$ - archi.

1. $\Large Q' = \Large \mathcal{P}(Q)$. Ogni stato di $\Large M$ è un insieme di stati di $\Large N$. Ricorda che $\Large \mathcal{P}(Q)$ è l'insieme dei sottoinsiemi di $\Large Q$.

2. $\Large R \in Q'$ e $\Large a \in \Sigma$, sia 

$$
    \Large \delta'(R,\ a) = \\{q \in Q | q \in \delta(r,\ a)\ \text{per qualche}\ r \in R\\}.
$$

$\quad \ \ {\}$ Se $\Large R$ è uno stato di $\Large M$, esso è anche un insieme di stati di $\Large N$.

$\quad \ \ {\}$ Quando $\Large M$ legge un simbolo a nello stato $\Large R$, mostra dove a porta ogni stato in $\Large R$.

$\quad \ \ {\}$ Poichè da ogni stato si può andare in un insieme di stati, prendiamo l'unione di tutti questi insiemi.

$\quad \ \ {\}$ Un altro modo per scrivere questa espressione è

$$
    \Large \delta'(R,\ a) = \bigcup_{r \in R} \delta(r,\ a).
$$

$\quad \ \ {\}$ Ovvero l'unione degli insiemi $\Large \delta(r,\ a)$ per ogni possibile $\Large r$ in $\Large R$.

3. $\Large q_0' = \\{ q_0 \\}$. $\Large M$ inizia nello stato corrispondente alla collezione che contiene solo lo stato iniziale di $\Large N$.

4. 

$$
    \Large F' = \\{R \in Q' | R\ \text{contiene uno stato accettante di N}\\}.
$$

$\quad \ \ {\}$ La macchina $\Large M$ accetta se uno dei possibili stati in cui $\Large N$ potrebbe essere a quel punto è uno stato accettante.

Ora dobbiamo considerare gli $\Large \epsilon$ - archi. Per farlo, introduciamo qualche ulteriore notazione.

Per ogni stato $\Large R$ di $\Large M$, definiamo $\Large E(R)$ come la collezione di stati che possono essere raggiunti dagli elementi di $\Large R$ proseguendo solo con $\Large \epsilon$ - archi, includendo gli stessi elementi di $\Large R$.

Formalmente, per $\Large R \subseteq Q$ sia

$$
    \Large E(R) = \\{q | q\ \text{può essere raggiunto da R attraverso 0 o più}\ \epsilon \text{-archi}\\}.
$$

Poi modifichiamo la funzione di transizione di $\Large M$ ponendo dita supplementari su tutti gli stati che possono essere raggiunti proseguendo attraverso $\Large \epsilon$ - archi dopo ogni passo.

Sostituendo $\Large \delta(r, a)$ con $\Large E(\delta(r, a))$ realizziamo questo effetto. Quindi

$$
    \Large \delta'(R,\ a) = \\{ q \in Q | q \in E(\delta(r,\ a))\ \text{per qualche}\ r \in R\\}.
$$

Inoltre, dobbiamo modificare lo stato iniziale di $\Large M$ per muovere inizialmente le dita su tutti i possibili stati che possono essere raggiunti dallo stato iniziale di $\Large N$ attraverso di $\Large \epsilon$ - archi.

Cambiare $\Large q_0'$ in $\Large E( \\{ q_0 \\} )$ realizza questo risultato. Ora abbiamo completato la costruzione del $\Large DFA\ M$ che simula l' $\Large NFA\ N$.

Ovviamente la costruzione di $\Large M$ funziona correttamente.

A ogni passo nella computazione di $\Large M$ su un input, chiaramente entra in uno stato che corrisponde al sottoinsieme di stati in cui $\Large N$ potrebbe essere a quel punto. Quindi la nostra prova è completa.

Il Teorema 1.39 afferma che ogni $\Large NFA$ può essere trasformato in un DFA equivalente.

Quindi gli automi finiti non deterministici forniscono un modo alternativo di caratterizzare i linguaggi regolari.

Esprimiamo questo fatto come corollario del Teorema 1.39. 

---

**COROLLARIO 1.40**


Un linguaggio è regolare se e solo se qualche automa finito non deterministico lo riconosce.

Una direzione della condizione "se e solo se" afferma che un linguaggio è regolare se qualche $\Large NFA$ lo riconosce.

Il Teorema 1.39 mostra che ogni $\Large NFA$ può essere trasformato in un $\Large DFA$ equivalente. Conseguentemente, se un $\Large NFA$ riconosce un linguaggio, lo fa anche qualche $\Large DFA$, e quindi il linguaggio è regolare.

L'altra direzione della condizione "se e solo se" afferma che un linguaggio è regolare solo se qualche $\Large NFA$ lo riconosce.

Cioè, se un linguaggio è regolare, qualche $\Large NFA$ deve riconoscerlo.

Ovviamente, questa condizione è vera perché un linguaggio regolare ha un $\Large DFA$ che lo riconosce e un $\Large DFA$ è anche un $\Large NFA$.