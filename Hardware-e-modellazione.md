# HARDWARE E MODELLAZIONE

Il sistema sul quale è stato progettato e implementato il controllo è “BALA-C ESP32 Development Mini Self-Balancing Car”, prodotto dall’azienda M5Stack, consistente in un pendolo invertito dotato di:
* Microprocessore ESP32-Pico-D4, fornito di un clock di 240 MHz, 600 DMIPS, una memoria SRAM di 520 KB 
* Due motori servo con angolo di rotazione di 360°, gestiti dal driver L9110S
* Batteria DC 3.7 V, 700mAh ricaricabile
* Due ruote collegantesi ai due motori servo
* Cavo USB per la programmazione via PC
La comunicazione tra ESP32 e il driver dei motori elettrici avviene tramite I2C.
Il prodotto ha un peso complessivo di 162 g e le dimensioni sono 30 x 100 x 105 mm.

In prima analisi è stato modellato il pendolo semplice per poi andare a studiare il caso più complesso del pendolo inverso su carrello.
Per la modellazione del sistema è stata utilizzata la tecnica di Newton-Eulero. Il sistema presenta delle non linearità e pertanto è stato successivamente linearizzato nel punto di equilibrio ottenendo le seguenti equazioni: