# Magewell Pro Convert NDI to AIO

Menu > System > check IP

## NDI Origen
Pestanya Source > NDI sources (seleccionem el NDI)  
Pestanya Signal > video status    
* Video bitrate: molt depenent el contingut (90Mbps)  
* Audio: 3Mbps  
* 1920x1080p 25Hz  
* 4:2:2 8 bit BT.709  

### Sortida
Pestanya Video > Resolution > seleccionar `1920x1080 25p` o bé `1920x1080 50p`  
> Pot fer conversió de formats

## Decodificació SRT
### Router
Creat nova entrada
* TCP i UDP per a IP del Magewell: `192.168.1.150`
* Port: `52011`

### Magewell interfície  
* Source > Source Preset > Add 
  * Mode: `listener`  
  * Port: `52011`  
  * Latency: `200`  
  * Deixar-lo seleccionat: `Select`
* Video > Resolution
  * `1920x1080 25p` (ho escalarà des de 720p que ho rep)  

### Larix
* Connection: `srt://vmixcentral.ddns.net:52011`
  * Latency: `200`
  * No posar `streamid`
* Video
  * Resolution: `1280x720`
  * Framerate: `25`
  * Bitrate: `3000`
  * Format: `HEVC`

### Vmix  
* Add input > camera  
  * Decklink Duo 1 (SDI)   





