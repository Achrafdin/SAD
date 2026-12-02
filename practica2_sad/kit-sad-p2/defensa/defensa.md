# Defensa · Variante 3
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:
todo A4 , A6 y A8
- Qué miré para encontrarla (orden y lo que vi):
el propio ./lab.sh comprobar al ver que el problema solo es de la WAN hacia la tienda 
- Qué estaba mal y por qué rompía esas pruebas:
desde el iniccio cualquier comunicacion de WAN  hacai DMZ se cacelaba
- Cómo lo arreglé:
cambie esta regla
iifname "wan" oifname "dmz" drop      por esta otra    iifname "wan" oifname "dmz" tcp dport 22 drop    haciendo que el drop se ejecute unicamente cuando se intenta acceder mediante SSH
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):
iifname $VPN oifname $DMZ tcp dport 80 accept
- En qué tabla y cadena, y por qué ahí:
Justo encima de la regla B3  para no entrar en conflicto con la otra regla que tambien incumbe la TIENDA
- Lo que sale en la comprobación:
Tienda online de Bodegas Atlantico · producto 
- Pruebas del comprobador que cambian, y por qué:
No sale nada sigue igual porque no entra en conflicto con las otras reglas. no habia ninguna regla que impedia que el puerto 80 se comunicase con la tienda 