## Docker RTMP Nginx

**PC**  
IPv4: `192.168.1.145`  
mask: `255.255.255.0`  
gw: `192.168.1.1`  
DNS1: `8.8.8.8`  
DNS2: `8.8.4.4`  

**router**   
192.168.1.1   
Port Forwarding  
LAN Host: `192.168.1.138` (IP local del MAC)  
Port: `1935` 

**PASSOS**  
Engegar docker i donar-li a play      
LARIX: `rtmp://192.168.1.138/stream/stream1` (IP del Mac, des de LAN)  
LARIX: `rtmp://<ip externa>/stream/stream1` (des de WAN)  
LIVEU: Cal posar-ho tb a solo.liveu.tv      
OBS: `add > media source > input > rtmp://192.168.1.138/stream/stream1` (IP del Mac)
 

