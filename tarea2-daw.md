## TAREA TEMA 2 | DESPLIEGUE DE APLICACIONES WEB

[Enlace-Repositoio](https://github.com/rogerio14698/hostVirtual-ProtocoloHPPS-AutoFirmado/blob/master/tarea2-daw.md)

1. Crea un host virtual al que se acceda desde el cliente, mediante la url https://www.tarea2.com y captura de la pagina web propuesta segun tarea.

__Capturas de panllas__
    
1. Crea la Página en /var/www/html/tarea2.com/index.html
    Captura de pantalla del archivo index.html en el servidor: 1 punto:

    ![CapturaDePantallaDelArchivoIndex.htmlEnElServidor](img/paginaEnServidor.png)

2. Accde a la página utilizando un nombde de dominio.
    Captura de pantalla del archivo /etc/hosts del cliente: 1 punto:
    ![nombreDominioHostsCliente](img/hostsDelCliente.png)

3. La Página está en un host virtual.
    Captura de pantalla del archivo /etc/apache2/sites-available/tarea2.com.conf del servidor.
    ![hostVirtualTarea2.com.conf](img/hostVirtualTarea2.com.conf.png)

4. Utiliza el protocolo SSL
    Captura de pantalla del archivo /etc/apache2/sites-available/tarea2.com-ssl.conf del servidor.
    ![protocoloSSLServidor](img/protocoloSSLServidor.png)

5. Captura de pantalla del navegador donde se vea el candado sin tachar usando el protoclo HPPS 
    ![capturaCandadoSinTachar](img/capturaCandadoSinTachar.png)





