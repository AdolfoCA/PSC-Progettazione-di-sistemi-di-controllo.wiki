# INTRODUZIONE

Il lavoro di gruppo svolto è stato quello della modellazione matematica e simulazione tramite gli strumenti Matlab/Simulink di un pendolo semplice ed un pendolo invertito. In seguito è stato  progettato un sistema di controllo per la stabilizzazione del robot M5stack Bala-C per mezzo delle tecniche acquisite durante il corso.
Il lavoro si divide in tre fasi: la prima consiste nella modellazione del pendolo semplice di quello invertito con carrello, per poi procedere alla simulazione grafica dell’evoluzione dei pendoli tramite Matlab; la seconda si occupa della sintesi del controllo dei pendoli tramite tecniche classiche per poi passare alla simulazione grafica tramite Matlab/Simulink; la terza consiste nella implementazione del controllore effettivo per garantire la stabilità al robot Bala-C.

# HARDWARE

Il sistema sul quale è stato progettato e implementato il controllo è “BALA-C ESP32 Development Mini Self-Balancing Car”, prodotto dall’azienda M5Stack, consistente in un pendolo invertito dotato di:
* Microprocessore ESP32-Pico-D4, fornito di un clock di 240 MHz, 600 DMIPS, una memoria SRAM di 520 KB 
* Due motori servo con angolo di rotazione di 360°, gestiti dal driver L9110S
* Batteria DC 3.7 V, 700mAh ricaricabile
* Due ruote collegantesi ai due motori servo
* Cavo USB per la programmazione via PC
La comunicazione tra ESP32 e il driver dei motori elettrici avviene tramite I2C.
Il prodotto ha un peso complessivo di 162 g e le dimensioni sono 30 x 100 x 105 mm.

# FASE 1 – MODELLAZIONE
In prima analisi è stato modellato il pendolo semplice per poi andare a studiare il caso più complesso del pendolo inverso su carrello.
Per la modellazione del sistema è stata utilizzata la tecnica di Newton-Eulero. Il sistema presenta delle non linearità e pertanto è stato successivamente linearizzato nel punto di equilibrio ottenendo le seguenti equazioni:



# FASE 2 – CONTROLLO E SIMULAZIONE SU MATLAB/SIMULINK
Ottenute le equazioni della dinamica del sistema nell'intorno del punto di equilibrio usiamo il software Matlab per andare ad analizzare e controllare il sistema in diversi scenari. 

## PENDOLO SEMPLICE CON FILTRO DI KALMAN
Al fine di verificare l’efficacia dell’inserimento di un filtro di Kalman per il filtraggio del segnale uscente dal sensore giroscopico, è stato deciso di confrontare il segnale uscente dal sensore senza alcuna manipolazione e quello del sensore dopo il filtraggio con Kalman usando il modello del pendolo semplice. 
Nel [codice](https://github.com/AdolfoCA/PSC-Progettazione-di-sistemi-di-controllo/blob/main/Simulazioni%20Pendolo_Carretto%20Matlab/Pendolo_semplice_con_FdK.m) vengono costruiti tre sistemi: il primo, _sysD_, ovvero il sistema con disturbo su processo e rumore su misura; il secondo _sysE_, ovvero il sistema con solo disturbo sul processo; infine _sysKF_ che è il sistema Filtro di Kalman che prende in ingresso gli ingressi e le uscite “sporche” del sistema _sysD_ e quindi stima lo stato del sistema _sysD_. Il sistema _sysE_ viene usato per operare alcune comparazioni tra lo stato stimato e quello reale. 