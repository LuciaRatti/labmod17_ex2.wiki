**FORO**
**Nella modellazione del mobile Knotten, è necessario creare diversi fori nelle mensole; qui di seguito illustro il procedimento per crearne uno.**

Per prima cosa posiziono i loop necessari per creare i fori mantenendo comunque una griglia quadrangolare.
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2018.57.45.png)

Vertex mode: seleziono il vertice centrale e uso chamfer per "aprire" il vertice
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2018.58.28.png)
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2018.58.35.png)

Edge mode: uso connect per collegare i rispettivi centri degli edges paralleli
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2018.59.13.png)
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2018.59.26.png)

Vertex mode: uso scale per arrotondare la forma
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2019.00.39.png)

Vertex mode: uso connect per ottenere facce quadrangolari intorno al foro
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2019.01.15.png)

Polygon mode: dopo aver aumentato a 1 il crease dei bordi del foro seleziono i poligoni ottenuti e li estrudo verso il basso ottenendo così il foro desiderato
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2019.01.52.png)
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2019.02.18.png)
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20buco/Schermata%202018-02-13%20alle%2019.02.53.png)

**VITE**
Dynamic objects: creo una "spring" e gli do tanti "turns" quanti sono i giri del filetto della vite e 12 sides. 
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-14%20alle%2023.43.18.png)

Top view / Edge mode: seleziono gli edge interni della spring e li cancello
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-14%20alle%2023.44.10.png)
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-14%20alle%2023.44.26.png)

Edge mode: seleziono edge esterni e imposto crease a 1 per renderli appuntiti
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-14%20alle%2023.44.41.png)

Edge mode: bridge sul primo e ultimo edge della molla
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-14%20alle%2023.56.34.png)

Vertex mode: usando move estrudo i vertici verso l'alto e li rendo complanari usando scale
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-14%20alle%2023.58.07.png)

Edge mode: uso weld per unire gli edges ottenuti e usando insert vertex creo il "percorso" che gli edge dovranno seguire per mantenere una topologia corretta
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.02.43.png)

Vertex mode: usando connect unisco i vertici creati
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.05.30.png)

Border mode: uso cap per chiudere il poligono vuoto che si crea alla "fine" del filetto e uso poi vertex mode: connect per unire i vertici 
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.07.17.png)
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.08.55.png)

Edge mode: avendo applicato il crease a 1 sui bordi interessati, questo è il risultato applicando Turbosmooth
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.09.24.png)

Border mode: eseguo un Cap per "chiudere la punta" della vite, dopo aver estruso l'edge inferiore. 
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.23.15.png)

Vertex mode: uso connect per ricreare la maglia quadrangolare.![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.24.36.png)

Border mode: Per creare la testa della vite estrudo il bordo superiore e lo scalo.![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.25.57.png)

Polygon mode: usando inset comincio a impostare la maglia per la creazione dell'incavo a croce
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.26.55.png)

Vertex mode: usando connect e insert vertex "disegno" la croce
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.29.22.png)

Polygon mode: estrudo la croce verso il basso ed imposto il crease a 1 dei bordi
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.31.01.png)

Applicando Turbosmooth questo è il risultato
![](https://github.com/LuciaRatti/labmod17_ex2/blob/master/img/tutorial/Tutorial%20vite/Schermata%202018-02-15%20alle%2000.34.58.png)