# Kiloview E2  
DC 12V 1A/4W  
Either 5.5x2.1 or 5.5x2.5 (blackmagic standard)
Resposta Abbie:  
> It is 5.5x2.1mm. The standard is 12V, but I think it is no problem if from 12V to 15V.

Manual: [KiloviewE2manual.pdf](https://github.com/rmoix/rmoix.github.io/files/7476471/KiloviewE2manual.pdf)

### Configuració
0. Adreça per defecte: 192.168.1.168 admin/admin
1. Actualitzat firmware. Cal baixar fitxer .bin del [web Kiloview](https://www.kiloview.com/en/support/download/?wpf415_1=NDI%20Series&wpf415_11=NDI%20HX-E2) i fer upload des de la interfície
2. Posat la hora correcta
3. Configurat settings encoder
4. Configurat settings SRT

### Encoder settings
H.264 High Profile    
1280x720 25fps 4Mbps  
Audio 128kbps 48Khz  

### SRT settings
srt://vmixcentral.ddns.net:52001  
Caller
Latency: 2000ms  
streamid: stream1 

### Observacions
* No hi ha diferència apreciable entre 720p i 1080p (posat a 720p)
* Provat a 1Mbps i es veu prou bé (pixela una mica amb moviment, però aprofitable)
* Provat a 10Mbps i es veu molt bé. Un bon compromís és 4Mbps
* Pot ser que calgui reiniciar Vmix si no funciona SRT
* Provat amb bateria externa i tot bé
* No puc accedir a interfície administrador des de macbook quan em connecto amb els netgear. Sí puc accedir des del iphone si em connecto a la wifi del netgear

### Funcionament
El codificador està sempre emetent a no ser que se li digui STOP des de la interfície web. Si perd xarxa o s'apaga l'aparell, tant bon punt recupera xarxa o es torna a engegar torna a emetre.
> Temps reconnexió canvi xarxa: 8 seg
> Temps reconnexió reinici aparell: 16 seg







## LiveU Solo
### Website
The Solo uses **12 Volt, 3 Amp DC power on a 5.5mm diameter, 2.1mm center pin barrel connector**.  It also has an internal battery that can power the unit for 2 hours or more of transmission time. 

Thus, some options to power a unit for long transmissions:

* AC Power - with the included AC to DC adapter  
* External battery: Any battery that can output 12 or 16 Volts, and includes an adapter for the same size barrel connector

### Alimentador  
Output 12V, 3A, 36W  

### Bateria V-lock K KYUER 
Capacitat: `6600mAh 95Wh`   
Voltaje: `14.8V`  
USB: `5V`

