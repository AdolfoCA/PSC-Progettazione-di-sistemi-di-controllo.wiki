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

In questa fase ci siamo concentrati sulla modellazione del pendolo semplice ed invertito con carrello usando la tecnica di Newton-Eulero. Il modello del pendolo semplice è stato trovato come segue:



Definiamo gli assi in funzione dell’angolo tra la posizione del pendolo e la posizione a riposo (verticale):
$x=l sin(θ)$
$y=l cos⁡(θ)$

