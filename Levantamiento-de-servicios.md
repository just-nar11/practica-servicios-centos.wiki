**<h1>Levantamiento de servicios </h1>**

## Christian Fabian Corte Tepan y Justin Alexander Neira Juca

Tecnologíıa Superior en Administración de Infraestructura y Plataformas Tecnológicas, Unidad

Académica de Formación Técnica y Tecnológica Salvador Allende, Universidad de Cuenca, Cuenca - EC.

-   Como en todos los dos últimos informes entregados anteriormente se busca aclarar dudas y dar estructura a los pasos para realizar la instalación de servicios de red corporativos como lo son los servidores FTP con usuario restringido,activación de SSH, servidores HTTP y configuración NTP.

***¿Para qué sirven estos servicios mencionados anteriormente?***

-   Todos los servicios mencionados anteriormente son de gran importancia al momento de instalar redes,servidores y dispositivos de telecomunicación para grandes o pequeñas empresas que requieran estos servicios.

***Servicios FTP(Usuario restringido):*** Los servicios FTP son fundamentales al momento de transferir o compartir archivos a través de otros dispositivos de manera segura,rapida y facil

sin que la persona que los comparta entre en la terminal de nuestro sistema y dañe o cambie configuraciones que afectan a nuestro equipo

***Servicio de sincronización de horaria:*** Este servicio es esencial al momento de realizar la instalación de redes, sistemas operativos o equipo electrónicos para que mantengan la hora actual del dia y esta se muestre de forma correcta en los dispositivos.Con esto los equipos se mantienen actualizados y son capaces de realizar sus procesos correspondientes de forma correcta y sin dar problemas.

***Despliegue de servidores http:***Estos servidores son software encargados de procesar ,almacenar, transmitir la información de páginas web para mostrarlos a los usuarios en la red en la que se encuentren y que estos interactuen con esto de forma correcta con estos además facilita la transmisión de datos entre los servidores y los usuarios.

***Directrices de seguridad con el cortafuegos:*** La administración correcta para asignar los permisos mínimos adecuados al momento de instalar y activar los servidores HTTP son fundamentales para su correcto funcionamiento para esto es mejor

1.  **Implementación 1 - Servidor FTP con Usuario Restringido (Sin Shell)**

-   **Instalación del servicio:** Actualizar e instalar los paquetes

**sudo apt update**

**sudo apt install vsftpd**

-   **Configuración principal**:Despues de la instalación el archivo de guardara en /etc/visual/vsftpd.conf. Es recomendable hacer una copia de seguridad.

sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak

sudo nano /etc/vsftpd.conf

Verifica los siguientes parámetros clave según lo que necesites:

-   anonymous\_enable=NO *(Desactiva el acceso a usuarios anónimos por seguridad)*
-   local\_enable=YES *(Permite el acceso a usuarios locales del sistema)*
-   write\_enable=YES *(Habilita los comandos de escritura, necesarios para subir archivos)*
-   chroot\_local\_user=YES *(Enjaula a los usuarios en su directorio personal para que no naveguen por todo el sistema Linux)*
-   listen=NO *(o YES dependiendo de si usas systemd standalone)*
-   listen\_ipv6=YES *(Habilitar IPv6 si se requiere*
-   **Reiniciar el servicio:**Los cambios se guardan en el archivo de configuración y reinicia el servidor.

**sudo systemctl restart vsftpd**

**sudo systemctl enable vsftpd**

-   **Crear un usuario para FTP:**Crea un usuario del sistema asignándole un directorio de trabajo.

**sudo adduser nombre\_usuario**

-   **Abrir puertos en el cortafuegos (Firewall):**Activa el ufw o iptables

**sudo ufw allow 21/tcp**

**sudo ufw allow 30000:31000/tcp**

**sudo ufw reload**

-   **Diagrama de la funcionalidad de los servicios NTP.**

**+-----------------------+**

**| Servidor NTP |**

**| Corporativo |**

**| (Puerto 123/UDP) |**

**+-----------+-----------+**

**|**

**| 1. Sincronización de reloj**

**v**

**+-----------+-----------+ 2. Lectura/Escritura +-----------------------+**

**| | <-----------------------------> | |**

**| Servidor CentOS | (Puertos 20, 21/TCP) | Almacenamiento |**

**| (Nodo Central) | | (Servidor FTP) |**

**| | | |**

**+-----------+-----------+ +-----------------------+**

**^**

**| 3. Peticiones y respuestas web**

**| (Puerto 80/TCP o 443/TCP)**

**v**

**+-----------+-----------+**

**| |**

**| Cliente Final |**

**| (Navegador / App) |**

**| |**

**+-----------------------+**

1.  **Implementación 2 - Despliegue HTTP y personalización de la página de prueba Implementación**

Apache publica un index.html personalizado con los nombres de los estudiantes y una imagen de evidencia. Requisitos: paquete httpd, puertos 80/TCP y 443/TCP, raíz web /var/www/html.

## Despliegue y configuración

**sudo dnf install -y httpd**

**sudo systemctl enable --now httpd**

**sudo nano /var/www/html/index.html**

**<!DOCTYPE html>**

**<html lang="es">**

**<head><meta charset="UTF-8"><title>Práctica 3</title></head>**

**<body>**

**<h1>Ser vidor HTTP - CentOS Stream</h1>**

**<p>Christian Fabian Corte Tepan y Justin Alexander Neira Juca</p>**


**</body>**

**</html>**

La imagen se copia a /var/www/html/evidencia.png (SFTP desde MobaXterm o cp).

## Aseguramiento (SELinux / Firewall)

**sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.png**

**sudo restorecon -Rv /var/www/html**

**ls -Z /var/www/html**

**sudo firewall-cmd --permanent --add-service=http**

**sudo firewall-cmd --permanent --add-service=https**

**sudo firewall-cmd --reload**

ls -Z debe mostrar el contexto httpd\_sys\_content\_t en los archivos.

## Pruebas de aceptación y troubleshooting

**curl -I http://localhost**

**curl http://10.21.165.123 | head**

**ss -tlnp | grep :80**

**Sincronización Horaria (NTP) entre Host Windows y CentOS**

**1 Arquitectura y requisitos**

chronyd sincroniza la VM con ec.pool.ntp.org y sirve la hora a la red local. El host Windows, desconfigurado intencionalmente, se sincroniza con la VM. Requisitos: CentOS Stream 10, paquete chrony 4.9, red Bridge 10.21.165.0/23 y puerto 123/UDP.

## Despliegue y configuración

**sudo dnf install -y chrony**

**sudo systemctl enable --now chronyd**

**sudo nano /etc/chrony.conf**

Parámetros aplicados en /etc/chrony.conf:

**pool ec.pool.ntp.org iburst**

**driftfile /var/lib/chrony/drift**

**makestep 1.0 3**

**rtcsync**

**allow 10.21.165.0/23**

**logdir /var/log/chrony**

| 
**Directiva**

 | 

**Función**

 |
| --- | --- |
| 

pool ec.pool.ntp.org iburst

 | 

Fuente de hora (Ecuador); iburst acelera la sincronización inicial

 |
| --- | --- |
| 

makestep 1.0 3

 | 

Permite saltos de reloj en las 3 primeras actualizaciones si el desfase supera 1 s

 |
| --- | --- |
| 

allow 10.21.165.0/23

 | 

Autoriza a la red local a consultar la hora de la VM

 |
| --- | --- |

**sudo systemctl restart chronyd**

**sudo systemctl status chronyd**

Para concluir con este informe una vez aclarados los pasos e instrucciones necesario para levantar todos estos servicios es importantes siempre realizar las copias de seguridad necesario para asegurarse de no perder ningún archivo de además de usar los superusuarios en los comandos respectivos
