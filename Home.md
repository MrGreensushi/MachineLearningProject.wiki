Welcome to the MachineLearningProject wiki!

## Database:
ogni riga del database compledo deve essere costituito da:
1 immagine e label (nome del landmark)
Risoluzione dell'immagine: (640 × 480) [4/3].   Considera che nel db originale le foto hanno risoluzione  (1024 × 768) [4/3]
Dopo data augmentaion dobbiamo avere un numero di immagini pari a N*4 (rotazioni) + N*2( una saturata una meno saturata) => N*6
Lista labels:
    All Souls Oxford
    Balliol Oxford
    Christ Church Oxford
    Hertford Oxford
    Jesus Oxford
    Keble Oxford
    Magdalen Oxford
    New Oxford
    Oriel Oxford
    Trinity Oxford
    Radcliffe Camera Oxford
    Cornmarket Oxford
    Bodleian Oxford
    Pitt Rivers Oxford
    Ashmolean Oxford
    Worcester Oxford
    Oxford
    No Landmarks

## Modello del CNN
In ingresso 1 immagine di risoluzione (640 × 480)
Layer da definire

## Training triple loss

## Training binario
