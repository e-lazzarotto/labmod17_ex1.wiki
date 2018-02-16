# MODELLAZIONE DI UN MESTOLO
## 1. Disposizione delle foto nell’area di lavoro.
### Realizzare le tre foto dell’oggetto evidenziando i tre punti di vista (dall’alto, frontale, laterale) e disporre le immagini sui tre piani x,y,x.
## 2. Modellazione mestolo con beccuccio
### Partendo dalla vista laterale inserire una sfera composta da 8 segmenti.
### Applicando il modificatore Edit poly eliminare i vertici della metà superiore della sfera.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_0.png)
### Per realizzare il beccuccio del mestolo disegnare un cilindro (6x2 segmenti).
### Scalare il cilindro in modo che il diametro di quest'ultimo coincida con una faccia della mezza sfera.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_1.png)
### Applicando Edit poly al cilindro e selezionando Vertex eliminare la metà superiore del cerchio.
### Con il comando Attach unire in un unico oggetto la mezza sfera e il mezzo cilindro.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_3.png)
### Con il comando Target Weld (Edge) far combaciare i vertici precedentemente avvicinati delle due figure.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_4.png)
### Inserire un loop orizzontale sulla sfera in modo che l'altezza del loop coincida con il lato inferiore del mezzo cilindro.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_5.png)
### Spostarsi in vista laterale e selezionare i due vertici inferiori (lato sinistro) del mezzo cilindro al loop appena creato.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_6.png)
### Eliminare la faccia della sfera dove di deve incastrare il beccuccio.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_2.png)
### Con il comando Create (Polygon) collegare i tre lati del mezzo cilindro ai tre lati della sfera appena eliminati.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_7.png)
### Spostare la vista su TOP e iniziare a modellare il manico. 
## 3. Modellazione manico
### Selezionare i due Edge interni al loop appena creato e utilizzando i comandi Move e Scale ricalcare la figura disegnata di riferimento.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_8.png)
### Una volta ricalcata l'intera figura spostarsi sulla lista laterale e inclinare il manico utilizzando i tasti Move e Rotate.
### ![](https://github.com/e-lazzarotto/labmod17_ex1/blob/master/img/tutorial/mestolo_9.png)
### Stringere il lato esterno del beccuccio usando il comando Scala.
### Applicare il modificatore Shell in modo da inspessire l'oggetto (Outer amount: 0,60).
### Applicare il modificatore Turbosmooth. (3 iterazioni)