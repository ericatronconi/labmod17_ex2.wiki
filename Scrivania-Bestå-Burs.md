Scrivania Bestå Burs

Comandi principali:
Sposta (W)
Ruota (E)
Scala (R)
Shell (Shift+H)
Extrude (Shift+B)
Swift loop (Shift+N)
Bridge (Shift+M)
Weld (Shift+V)

**MODELLAZIONE DI UNA GAMBA**

1_ Creo un piano per avere le misure precise del pezzo che devo andare a modellare
2_ Creo un cilindro di 8 lati, convert to editable poly + selez. 4 e cancello una delle due facce ottagonali e l'altezza in modo da avere solamente un ottagono che andrà a costituire uno dei miei buchi. Una volta ottenuto, lo sposto in corrispondenza della posizione che deve assumere (W)e lo scalo per avere la dimensione desiderata (R).
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/1%20e%202.PNG)

3_ Selez. 2 seleziono gli Edges dell'ottagono e Shift+R per scalare e estendere i bordi dell'ottagono.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/3.PNG)

4_ Selez. 5, Shift+W e clone to element per clonare l'ottagono e creare il resto dei buchi, poi W per spostare tutti gli ottagoni nelle posizioni corrette. 
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/4.PNG)

5_ Selez. 2 e Bridge per unire i lati degli ottagoni e collegarli in modo da iniziare a creare il piano.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/5.PNG)

6_ Selez. 2 e seleziono tutti gli edges uniti e Shift+W per estenderli fino al bordo del piano creato come guida.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/6.PNG)

7_ Shell
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/7.PNG)

8_ Edit Poly, selez. 2 e Swift Loop per creare i loop di supporto e creare gli angoli ai bordi dell'oggetto.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/8.PNG)

9_ Selez. 4 ed Extrude per formare i buchi.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/9.PNG)

![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/Gamba/10.PNG)

**VITE 118331**

1_ Creo un cilindro con otto lati, selez. 4 e tolgo le facce ottagonali e quasi tutta l'altezza del cilindro, in modo da rimanere con solamente uno degli anelli che compongono l'altezza.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/1.PNG)

2_Selez. 2 e insert vertex per formare un'elica intorno all'anello dell'ottagono, poi selez. 1 e seleziono i vertici appena messi e connect per collegarli tra di loro.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/2.PNG)

3_ Selez. 5, Shift+W e clone to element per clonare l'anello e crearne un secondo. Una volta allineato il secondo anello sopra al primo, selez. 1 e Weld per attaccare le due parti insieme e iniziare a formare la spirale. Ripetere il procedimento per la lunghezza necessaria. 
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/3.PNG)
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/3_1.PNG)

4_ Selez. 2 e selezionare gli edges non necessari, ovvero quelli che spezzano l'elica e poi con selez. 1 rimuovere i vertici rimasti isolati.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/4.PNG)

5_ Swift loop per duplicare l'elica, poi selez. 4 e selezionare i poligoni che compongono l'elica poi fare extrude con l'opzione local normal.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/5.PNG)

PARTE SOTTO

6_ Selez. 2 e Shift+W per estendere la parte sotto e poi scalare. Continuare a modificare gli edges per ottenere la cupola.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/6.PNG)

7_ Cap Holes per chiudere il buco ottaginale rimasto.
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/7.PNG)

PARTE SUPERIORE

8_ Con Shift+R e Shift+W modellare la parte superiore. Creo le sporgenze con swift loop e selez. 4 + extrude. 
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/8.PNG)
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/8_1.PNG)
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/8_2.PNG)

9_ Shift+W e Shift+R per modellare l'ottagono superiore e Cap per chiudere il buco. Infine per creare la croce usare Cut e sistemare la geometria. Selez. 4 evidenziare il poligono ed extrude verso il basso poi R per scalare. 
![](https://github.com/ericatronconi/labmod17_ex2/blob/master/img/tutorial/118331/9.PNG)


