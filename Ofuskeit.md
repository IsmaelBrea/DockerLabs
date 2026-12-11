# Máquina Ofuskeit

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

Antes de nada para saber a que tipo de máquina nos enfrentamos lanzamos una traza ICMP para ver que TTL devuelve y poder identificar el sistema objetivo.
<img width="989" height="224" alt="imagen" src="https://github.com/user-attachments/assets/2159ec7f-1967-49f5-b075-b4e95dda9870" />

Vemos un TTL de 64, por lo que sabemos que es una máquina Linux.

Lanzamos nmap para hacer un reconocimiento de la máquina. Escaneo con SYN-SCAN y con 5000 paquetes por segunod para que vaya más rápido. No aplicamos resolución DNS ni protocolo ICMP (ping).

```bash
nmap -sS -p- --min-rate 5000 --open -Pn -n 172.17.0.2 -vvv
```


Encontramos 2 puertos abiertos: 22 y 80.

<img width="1241" height="714" alt="imagen" src="https://github.com/user-attachments/assets/3f744ca8-c160-4ae1-a626-06b4c5a824f5" />

Para obtener más información sobre ambos puertos lanzamos los scripts de nmap:
```bash
nmap -sCV -p22,80 171.17.0.2 -vvv
```

Sin embargo no obtenemos nada nuevo i relevante. Vamos a enumerar la web y echarle un vistazo.

Mientras buscamos la web, podemos lanzar whatweb y nikto para saber ante que tipo de web nos enfrentamos (Tecnologías, versiones, CMS etc):
```bash
whatweb 172.17.0.2
nikto -h 172.17.0.2
```

Encontramos en ambas, que estamos ante un servidor Debian. Según Nikto parece una versión antigua que puede tener vulnerabilidades:  **Apache/2.4.62**

La web es esto:

<img width="1860" height="832" alt="imagen" src="https://github.com/user-attachments/assets/6cd01511-14df-4afd-b500-acb0f8fcfc38" />



