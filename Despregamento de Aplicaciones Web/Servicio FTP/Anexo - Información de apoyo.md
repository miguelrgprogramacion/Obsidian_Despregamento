Estos enlaces te pueden servir de apoyo y guía para la realización de las tareas.
En general, para todas las tareas de este módulo, una muy buena referencia es esta:
https://www.server-world.info/en/

### Teoría
- [RFC 959: File Transfer Protocol](https://www.w3.org/Protocols/rfc959/)
- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- rfc-es.org/rfc/rfc0959-es.txt (en español)

---
### Ejercicio 1
- [Instalación del servicio vsftpd en Ubuntu 22.04](https://www.youtube.com/watch?v=cKfHZcce6xs&t=4s)
- [Servidor FTP Ubuntu Server MUY BIEN EXPLICADO - VSFTPD en Ubuntu Server](https://www.youtube.com/watch?v=glGb263NkZ8)

---
### Ejercicio 2
- [FreeKB - Wireshark - View FTP usernames and passwords](https://www.freekb.net/Article?id=133#:~:text=Include%20your%20username%20and%20password%20in%20connection.%20Stop,the%20unencrypted%20username%20and%20password%20should%20be%20displayed.)
- [Capture FTP Username And Password Using Wireshark](https://www.youtube.com/watch?v=xCUR6VeoiqQ)
- [Configuración de un servidor FTP seguro con vsftpd - SysAdminOK](https://www.sysadminok.es/blog/ciberseguridad/configuracion-de-un-servidor-ftp-seguro-con-vsftpd/#Configuracion_avanzada_de_seguridad)
- [Vsftpd: Tutorial de instalación y configuración de este servidor FTP y FTPES](https://www.redeszone.net/tutoriales/servidores/vsftpd-configuracion-servidor-ftp/#269188-habilitar-ftpes-en-el-servidor-vsftpd)
- [Cómo configurar VSFTPD FTPS con SSL / TLS en Ubuntu 18.04](https://conpilar.es/como-configurar-vsftpd-ftps-con-ssl-tls-en-ubuntu-18-04/)

---
### Ejercicio 3
- [Servidor FTP Microsoft IIS - Manuais Informática - IES San Clemente.](https://manuais.iessanclemente.net/index.php/Servidor_FTP_Microsoft_IIS)
- [ProFTPd: Tutorial de instalación y configuración de servidor FTP y FTPES](https://www.redeszone.net/tutoriales/servidores/proftpd/)
- [Cómo instalar y configurar un servidor FTP con Pure-FTPd + usuarios virtuales](https://blog.desdelinux.net/como-instalar-y-configurar-un-servidor-ftp-con-pure-ftpd-con-usuarios-virtuales/)

---
### Ejercicio 4
- [How to use the FTP Command to Copy Files to/from a Server](https://www.youtube.com/watch?v=5B53m03pmx0)

---
### Ejercicio 5
- [WinSCP :: Official Site :: Free SFTP and FTP client for Windows](https://winscp.net/eng/index.php)
- [WINSCP PARA TRANSFERIR ARCHIVO ENTRE EQUIPOS | FTP](https://www.youtube.com/watch?v=EziiYw_TEzc)
- [FileZilla - The free FTP solution](https://filezilla-project.org/)
- [How to Download and Install FileZilla FTP Client on Windows 11 - YouTube](https://www.youtube.com/watch?v=bZVKA8oovmI&feature=youtu.be)
- [How to Use Filezilla FTP Client](https://www.youtube.com/watch?v=COSdHb-uSPA)

---
### Sobre los ejercicios

Hay una parte previa que es conocer la teoría: el RFC 959 de FTP, para conocer algunos aspectos teóricos de su funcionamiento.

- El ejercicio 2 es el centro de la tarea… instalar el servidor vsFTPd, haciendo algunas configuraciones (no las más relevantes, pero simplemente para que tengáis una idea de cómo es el fichero de configuración)
- El ejercicio 3 es para que tengáis claro que el servicio FTP es inseguro. La tarea será muy sencilla para aquellos que ya usaron wireshark en la tarea de DHCP. Como idea, quedarse que será necesario cifrar el tráfico mediante uso de certificado con FTPs
- El ejercicio 4 es realizar una pequeña comparación entre herramientas, y realizar la instalación y prueba de funcionamiento de otro servidor FTP. Os sugiero IIS para Windows, porque el enlace que os facilito detalla paso a paso el proceso.
- El ejercicio 5 es conectarse con cliente por línea de comandos para realizar transferencias FTP. Está relacionado con la tarea 2, porque será necesario un servidor para comprobar el funcionamiento
- El ejercicio 6 es lo mismo que el 5, pero en esta ocasión mediante uso de herramientas con interfaz gráfica.