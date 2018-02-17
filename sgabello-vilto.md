Welcome to the labmod17_ex2 wiki!
# creazione sgabello vilto

## poiché questo sgabello non è un pezzo unico bensì formato da più pezzi inizio la modellazione  dei singoli

## tavola superiore

### Creazione di un parallelepipedo per modellare la tavola dello sgabello in considerazione. Non avendo a disposizione foto ortogonali dell'oggetto ho dovuto lavorare con le misure. In questo caso il parallelepidedo ha dimensioni 20X30X4 centimetri. Ho applicato degli swiftloop vicino agli spigoli poichè questi sono smussati.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.01.PNG)

### In corrispondenza dei buchi per le viti ho inserito degli swiftloop per rendere la topologia corretta.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.02.PNG)

### tramite il comando cut e quello extrude ho realizzato i buchi per le viti ponendo crease uguale a 1 agli edge perimetrali dei buchi.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.03.PNG)

## gambe dello sgabello

### Creazione di un cilindro (che diventerà la gamba del nostro sgabello). Con lo strumento mirror lo copio a 14 cm di distanza e, dopo aver eliminato le facce interne del cilindro, con lo strumento brigde unisco i due cilindri. 
Posiziono gli swiftloop per dare una rotondità omogenea e per andare a creare i buchi per le viti (questa volta sono passanti).

https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.04.PNG

### Creazione dei buchi in corrispondeza di quelli della tavoletta e sistemazione della topologia.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.05.PNG)

### Estrusione obliqua del cilindro per creare la gamba. Dopo di che, sull'estremo opposto del cilindro che si è creato posiziono il "piedino" dello sgabello.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.06.PNG)

### Sulla gamba posiziono degli swiftloop e grazie al comando cut e a quello extrude creo un buco in modo tale da inserire il listello laterale. Al fondo dei buchi (profondi 2 cm) posiziono centralmente un buco passante per far passare la vite.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.07.PNG)

### Con la stessa procedura ne creo un altro ruotato di 90 gradi rispetto al primo e abbassato di 3 centimetri.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.08.PNG)

### Ottengo, quindi, un oggetto di questo tipo.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.09.PNG)

### Con il comando mirror creo una copia del primo e, dopo averli posizionati a distanza x tendente a 0, unisco i vertici con il comando weld. Procedo a eliminare con il comando remove il "loop" che si è creato con questa ultima operazione poiche è inutile ai fini della modellazione. L'oggetto finale in questione risulterà quindi così.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.10.PNG)

## Listelli laterali

### Creo dei cilindri di raggio un centimetro e lunghezza di 19,5 e 26 centimetri che fungeranno da listelli laterali.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.11.PNG)

## Viti

### Per la creazione delle viti (in questo modello ce ne sono due tipi differenti) procediamo creando un'elica ed estrudendola. Uniamo l'inizio e la fine dell'elica con il pezzo di elica più vicino. Con la funzione border di edit poly selezioniamo tutti gli edge e con il comando bevel la estrudiamo e restringiamo, così da ottenere questo.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.12.PNG)

### Partendo da un cilindro lo estrudo inferiormente restringendolo e superiormente in modo esagonale per creare la testa della vite. dovrò posizionare adeguatamente il crease.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.13.PNG)

### Dopo averli allineati verticalmente 

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.14.PNG)

### con lo strumento bridge congiungerò le due parte nella maniera voluta. 

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.15.PNG)

### agisco in modo molto simile per la creazione della seconda vite.

![](https://github.com/melloniale/labmod17_ex2/blob/master/img/tutorial/tutorial2.16.PNG)

