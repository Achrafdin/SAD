# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

```text
(root@cliente:/#  nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-18 18:55 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.000096s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: 5A:83:2F:25:22:37 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.40 seconds)
```


## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?

> iifname "dmz" oifname "lan" counter packets 6 bytes 360 drop    lleva 6 paquetes y los ha mandado la tienda (dmz)

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

```text
(achrafdin@achrafdin-E15415:~/SAD/practica2_sad/kit-sad-p2$ ./lab.sh fw
root@fw:/# tcpdump -ni wan host 198.51.100.62 -c 6
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wan, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:10:25.835690 IP 198.51.100.62.46529 > 198.51.100.254.51820: UDP, length 32
15:10:30.955747 ARP, Request who-has 198.51.100.254 tell 198.51.100.62, length 28
15:10:30.955778 ARP, Reply 198.51.100.254 is-at 2a:31:48:45:c0:7c, length 28
15:10:43.363801 IP 198.51.100.62.46529 > 198.51.100.254.51820: UDP, length 96
15:10:43.364012 IP 198.51.100.254.51820 > 198.51.100.62.46529: UDP, length 96
15:10:43.364202 IP 198.51.100.62.46529 > 198.51.100.254.51820: UDP, length 96
6 packets captured
13 packets received by filter
0 packets dropped by kernel
)
```

En dos líneas: ¿qué se ve por la calle y qué NO se ve?

>

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por
qué hacen falta los dos?

> El IDS (suricata) actua como un detector no puede bloquear trafico malicioso y a parte si la peticion es https el no puede descifrarla solo puede generar alertas, mientras que el portero de la web el (WAF) analiza el contenido de las peticiones HTTP analiza su contenido con las reglas OWASP CRS puede detectar y bloquear contenido malicioso como por ejemplo inyecciones SQL. Hacen falta los dos porque cubren diferentes amenazas el WAF solo protege el trafico web mientras que IDF (suricata) puede detectar escaneo de puertos y pings 

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

>

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.

>achrafdin@achrafdin-E15415:~/SAD/practica2_sad/kit-sad-p2$ ./lab.sh lynis
▶ El inspector revisa el servidor de reservas (tarda un minuto)…
Nota del servidor (hardening index): 63 / 100

