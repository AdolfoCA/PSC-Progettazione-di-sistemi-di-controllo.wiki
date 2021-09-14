# Fase 3 - Controllo del Bala-C tramite PID
In questa fase ci siamo concentrati sulla progettazione di un sistema di controllo per garantire la stabilità del Bala-c e quindi non farlo cadere. Abbiamo usato due approcci, il primo è stato lo sviluppo di un controllore PID senza filtro di Kalman, il secondo è stato lo sviluppo di un controllore PID con filtro di Kalman. Entrambi i controlli sono scritti su Arduino e caricati sul microcontrollore M5StackCPlus. Lo schema di controllo del primo metodo è il seguente:  
![figura 9](https://github.com/AdolfoCA/PSC-Progettazione-di-sistemi-di-controllo/blob/main/immagini/9.jpg)

dove _rif_ è l’angolo desiderato. Nel nostro caso il robot è in equilibrio instabile quando l’angolo misurato dalla IMU è di -101.0°. Si vede poi come l’errore trovato tra la misura _y_ ed il rifermento _rif_ vada a finire nel PID il quale genera l’opportuno segnale di controllo. 
Il controllo è stato implementato nel codice C++ [BALA-C_PID](https://github.com/AdolfoCA/PSC-Progettazione-di-sistemi-di-controllo/blob/main/BALA-C%20(progetto%20finito)/BALA-C_PID/BALA-C_PID.ino).

Per quanto riguarda il controllo tramite PID e filtro di Kalman, lo schema di controllo è il seguente:
![figura 10](https://github.com/AdolfoCA/PSC-Progettazione-di-sistemi-di-controllo/blob/main/immagini/10.jpg)

Il filtro di Kalman in questo caso è molto utile in quanto l’uscita del sensore IMU è affetta da rumore bianco di tipo Gaussiano. Per determinare che l’uscita fosse affetta da rumore bianco Gaussiano abbiamo prelevato un numero di campioni dell’IMU in una posizione stabile (ad es fermo sul tavolo) ed abbiamo analizzato la distribuzione del rumore tramite il seguente istogramma:

![figura11](https://github.com/AdolfoCA/PSC-Progettazione-di-sistemi-di-controllo/blob/main/immagini/11.png)

Per quanto riguarda il controllo, in questo caso si vede come l’uscita rumorosa del sensore passa nel filtro di Kalman per essere pulita, per poi venire confrontata con il riferimento e generare l’errore di ingresso per il PID.
In questo caso abbiamo implementato le equazioni del filtro di Kalman in linea in quanto dato che il sistema è instabile non è possibile determinare un guadagno K di regime. La matrice di covarianza R = 0.0228 del sensore è stata trovata salvando un campione di 1000 misure in una posizione di equilibrio (ad es IMU ferma sul tavolo) per poi calcolare la covarianza del vettore delle misurazioni tramite la funzione cov() di Matlab. Per quanto riguarda la matrice di covarianza del processo Q = 0.1 è stato assegnato tale valore perché è stata considerata una consistente incertezza nella modellazione della IMU. Il controllo è stato implementato nel codice C++ [BALA-C_PID_KALMAN](https://github.com/AdolfoCA/PSC-Progettazione-di-sistemi-di-controllo/blob/main/BALA-C%20(progetto%20finito)/BALA-C_PID_KALMAN/BALA-C_PID_KALMAN.ino)
Facendo partire il robot con i due controlli è risultato evidente come il controllo tramite l’uscita pulita dal FdK risulti più preciso ed in alcuni casi riesca a portate il sistema della posizione di equilibrio instabile, di fatto arrestando il robot.
