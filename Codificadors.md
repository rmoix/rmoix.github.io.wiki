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

## Duració bateries

Ítem | Teòric(min) | Real(min)
--- | --- | --- 
Bat0 | 300 | 300 (5h)
Bat1 | 114 | 37  
Bat2 | 194 | 148 (2h28)  
Bat3 | 144 | 115 (1h55)
Sony |- |>3h
Panasonic handycam |-|2h30

