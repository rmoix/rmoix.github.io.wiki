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
* No s'ha de posar "srt" al camp de destí
* No hi ha diferència apreciable entre 720p i 1080p (posat a 720p)
* Provat a 1Mbps i es veu prou bé (pixela una mica amb moviment, però aprofitable)
* Provat a 10Mbps i es veu molt bé. Un bon compromís és 4Mbps
* Pot ser que calgui reiniciar Vmix si no funciona SRT
* No puc accedir a interfície administrador des de macbook quan em connecto amb els netgear. Sí puc accedir des del iphone si em connecto a la wifi del netgear
* Provat Vmixcall al macbook connectant a la mateixa wifi del netgear i puc rebre programa bé. (Assegurar-se que audio source és Master a comentarista G2 Vmixcall)

### Funcionament
El codificador està sempre emetent a no ser que se li digui STOP des de la interfície web. Si perd xarxa o s'apaga l'aparell, tant bon punt recupera xarxa o es torna a engegar torna a emetre.
> Temps reconnexió canvi xarxa: 8 seg  
> Temps reconnexió reinici aparell: 16 seg

## Tests Vmix statistics a casa

Connexió | BW | Packet Loss | RTT | Vmixcall
--- | --- | --- | --- | ---| 
Eth | 4,62 | 0% | 1ms | 1800kbps
Lowi netgear | 4,62 | 0,7% | 55ms | 1800kbps
Masmovil netgear | 4,62 | 0% | 38ms | 1800kbps

### Alimentació
DC 12V 1A/4W  
Either 5.5x2.1 or 5.5x2.5 (blackmagic standard)
Resposta Abbie:  
> It is 5.5x2.1mm. The standard is 12V, but I think it is no problem if from 12V to 15V.

Manual: [KiloviewE2manual.pdf](https://github.com/rmoix/rmoix.github.io/files/7476471/KiloviewE2manual.pdf)

### Latency
They don’t need to match, the longest latency of both is the determiner.
We set the one not under our direct control to 120ms and so can adjust the one under our control to the sweet spot.


