# Despliegue Seguro de Moodle con Nginx (Proxy Inverso)
Este repositorio documenta el proceso completo de securización de una plataforma Moodle en AlmaLinux 9, implementando Terminación SSL mediante un proxy inverso con Nginx. Proyecto realizado durante mis prácticas FCT en Data Control.

## 🏗️ Arquitectura del Proyecto
El tráfico entrante (HTTPS) es interceptado por Nginx, quien se encarga de descifrar la conexión y pasar las peticiones limpias a Apache en un puerto interno.

## 🚀 Guía de Despliegue (Paso a Paso)

### 1. Preparación de Apache (Moodle)
Moodle debe estar previamente instalado y funcionando sobre Apache (`httpd`). Para evitar colisiones de puertos con Nginx, movemos Apache al puerto `8080`.
Edita el archivo `/etc/httpd/conf/httpd.conf`:
```bash
# Cambiar la línea Listen 80 por:
Listen 8080
```
Reiniciamos Apache: `systemctl restart httpd`

### 2. Generación de Certificados (OpenSSL)
Creamos un certificado digital autofirmado (RSA 2048 bits) para habilitar el cifrado HTTPS.
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/pki/tls/private/moodle.key \
-out /etc/pki/tls/certs/moodle.crt
```

### 3. Configuración del Proxy Inverso (Nginx)
Instalamos Nginx y creamos el archivo de configuración para enlazar el puerto 443 con el 8080 de Apache.
*El archivo de configuración completo se encuentra en la carpeta `configs/moodle.conf` de este repositorio.*

Verificamos la sintaxis antes de arrancar:
```bash
nginx -t
```

### 4. Permisos de Seguridad (SELinux y Firewall)
En AlmaLinux, SELinux bloquea las conexiones de red internas de los servidores web por defecto. Debemos permitir explícitamente que Nginx actúe como proxy, además de abrir el puerto 443.
```bash
# Permiso SELinux para el proxy inverso
setsebool -P httpd_can_network_connect 1

# Reglas de Firewall
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```

### 5. Adaptación de Moodle
Para evitar bucles de redirección infinita, Moodle debe saber que está funcionando detrás de un proxy SSL.
Editamos `/var/www/html/moodle/config.php`:
```php
$CFG->wwwroot   = 'https://tu-ip-servidor/moodle';
$CFG->sslproxy  = true;
```

### 6. Arranque de Servicios
```bash
systemctl enable --now nginx
systemctl restart httpd
systemctl restart nginx
```

## 🛠️ Troubleshooting Frecuente
* **Error 502 Bad Gateway:** Suele indicar que Apache no está corriendo en el 8080 o que olvidaste ejecutar el comando de SELinux (`setsebool`).
* **Job for nginx.service failed:** Posible colisión de puertos. Asegúrate de que Apache ha soltado el puerto 80 antes de levantar Nginx.
* **La conexión no es privada (NET::ERR_CERT_AUTHORITY_INVALID):** Comportamiento normal al usar certificados autofirmados. El tráfico está cifrado, pero el navegador no reconoce a la autoridad emisora.
