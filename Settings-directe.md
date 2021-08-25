## Docker RTMP Nginx

**PC**  
IPv4: `192.168.1.145`  
mask: `255.255.255.0`  
gw: `192.168.1.1`  
DNS1: `8.8.8.8`  
DNS2: `8.8.4.4`  

**MAC**  
IPv4: `192.168.1.140`  
mask: `255.255.255.0`  
gw: `192.168.1.1`  
DNS1: `8.8.8.8`  
DNS2: `8.8.4.4`
> Nota: ha calgut editar manualment els DNS

**router**   
192.168.1.1   
Port Forwarding  
LAN Host: `192.168.1.140` (IP local del MAC)  
Port: `1935` 

**PASSOS**  
Engegar docker i donar-li a play      
LARIX: `rtmp://192.168.1.140/stream/stream1` (IP del Mac, des de LAN)  
LARIX: `rtmp://obscentral.ddns.net/stream/stream1` (IP externa, des de WAN)  
LIVEU: Cal posar-ho tb a solo.liveu.tv      
OBS: `add > media source > input > rtmp://192.168.1.140/stream/stream1` (IP del Mac)

**variables:**  
* IP local del PC (no es fa servir)  
* IP local del MAC (cal posar-la fixa)
* IP WAN (utilitzem no-ip per fixar-la tb)
 

