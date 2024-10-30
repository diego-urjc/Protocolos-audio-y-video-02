## Ejercicio 3. Análisis general
* ¿Cuántos paquetes componen la captura?: 252
* ¿Cuánto tiempo dura la captura?: 6.69 segundos
* Aproximadamente, ¿cuántos paquetes se envían por segundo?: 37.6
* ¿Entre qué direcciones IP se están enviando los paquetes?: 192.168.46.1 con 100.1.2.3 y 192.168.46.2 con 101.1.2.4
* ¿Qué protocolos de nivel de red aparecen en la captura?: IPv4
* ¿Qué protocolos de nivel de transporte aparecen en la captura?: UDP
* ¿Qué protocolos de nivel de aplicación aparecen en la captura?: RTP
## Ejercicio 4. Análisis de un paquete
* Número aleatorio elegido (N): 224
* Dirección IP de la máquina A: 192.168.46.2 
* Dirección IP de la máquina B: 101.1.2.4
* Puerto UDP desde el que se envía el paquete: 46985
* Puerto UDP hacia el que se envía el paquete: 1234
* SSRC del paquete: 0xB2A26E19
* Tipo de datos en el paquete RTP (según indica el campo correspondiente): GSM 06.10
## Ejercicio 5. Análisis de un flujo (stream)
* ¿Cuál es el primer número de tu DNI / NIE?: 5
* ¿Cuántos paquetes hay en el flujo F?: 126
* ¿El origen del flujo F es la máquina A o B?: A
* ¿Cuál es el puerto UDP de destino del flujo F?: 1234
* ¿Cuántos segundos dura el flujo F?: 2.50
## Ejercicio 6. Métricas del flujo
* ¿Cuál es la diferencia máxima en el flujo?: 0.069197 ms
* ¿Cuál es el jitter medio del flujo?: 0.050652 ms
* ¿Cuántos paquetes del flujo se han perdido?: 0
* ¿Cuánto tiempo (aproximadamente) está el jitter por encima de 0.4 ms?: 2.18 segundos
## Ejercicio 7. Métricas de un paquete RTP
* ¿Cuál es su número de secuencia dentro del flujo RTP?: 31641
* ¿Ha llegado pronto o tarde, con respecto a cuando habría debido llegar?: Pronto
* ¿Qué jitter se ha calculado para ese paquete? 0.046
* ¿Qué timestamp tiene ese paquete? 3001658929
* ¿Por qué número hexadecimal empieza sus datos de audio? d57e71bd9ad8a4592c92cf8bee1d75ee56c1572a156082f7b3f
## Ejercicio 8. Captura de una traza RTP
* Salida del comando `date`: vie 18 oct 2024 11:53:04 CEST
* Número total de paquetes en la captura: 1174
* Duración total de la captura (en segundos): 7.26
## Ejercicio 9. Análisis de la captura realizada
* ¿Cuántos paquetes RTP hay en el flujo?: 379
* ¿Cuál es el SSRC del flujo?: 0x1c29b556
* ¿En qué momento (en ms) de la traza comienza el flujo? 2825.41 ms
* ¿Qué número de secuencia tiene el primer paquete del flujo? 31583
* ¿Cuál es el jitter medio del flujo?: 0 ms
* ¿Cuántos paquetes del flujo se han perdido?: 0
## Ejercicio 10 (segundo periodo). Analiza la captura de un compañero
* ¿De quién es la captura que estás usando?: p.rivero.2021
* ¿Cuántos paquetes de más o de menos tiene que la tuya? (toda la captura): 359
* ¿Cuántos paquetes de más o de menos tiene el flujo RTP que el tuyo?: 0
* ¿Qué diferencia hay entre el número de secuencia del primer paquete de su flujo RTP con respecto al tuyo?: -3980
* En general, ¿que diferencias encuentras entre su flujo RTP y el tuyo?: La diferencia principal está en los números de secuencia, que son muy diferentes, y en que mi flujo rtp empieza a los 2.82 segundos y el suyo a los 6.02 segundos.
