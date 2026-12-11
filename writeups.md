# Máquina Trust

Dificultad -> Medio

Enlace a la máquina -> [Dockerlabs](https://dockerlabs.es/)

**Imprescindible tener instalado Docker**. Docker te permite ejecutar programas de forma aislada y portátil, como si cada programa tuviera su propio mini-ordenador dentro de tu PC.

## Despliegue del laboratorio
 Una vez descargada la máquina, debemos realizar los siguientes pasos para tener acceso a la máquina:
 
 En primer lugar veremos que tenemos descargado un zip con dos archivos un .sh y un .tar.
 
 ### Archivos
 
.sh → Script de Linux con comandos. Se ejecuta en la terminal.

.tar → Archivo que agrupa otros archivos/carpetas.

Para el despliegue de la máquina tendremos que ejecutar el siguiente comando:
```shell
sudo bash auto_deploy.sh ofuskeit.tar
```


## Reconocimiento

Lanzamos nmap para hacer un reconocimiento de la máquina. Escaneo con SYN-SCAN y con 5000 paquetes por segunod para que vaya más rápido. No aplicamos resolución DNS ni protocolo ICMP (ping).

```bash
nmap -sS -p- --min-rate 5000 --open -Pn -n 172.17.0.2 -vvv
```


Encontramos 2 puertos abiertos: 22 y 80.



