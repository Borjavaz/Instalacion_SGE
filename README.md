# Instalacion_SGE

En este repositorio voy a realizar una guía de cómo instalar WordPress en Ubuntu.

---

## 1º Instalación del Ubuntu

Descarga la ISO desde la web oficial de Ubuntu y realiza una instalación sencilla en una máquina virtual.

---

## 2º Instalar dependencias

Para instalar PHP y Apache, utilicé los siguientes comandos:

<img width="1003" height="539" alt="Captura desde 2025-09-26 09-13-42" src="https://github.com/user-attachments/assets/581adcbc-4107-4103-bbe9-508894675ca6" />

---

## 3º Instalar WordPress

Creamos el directorio de instalación y descargamos WordPress con los siguientes comandos:

```bash
sudo mkdir -p /srv/www
sudo chown www-data: /srv/www
curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www
```
<img width="987" height="193" alt="Captura desde 2025-09-26 09-16-02" src="https://github.com/user-attachments/assets/affe14db-ebbc-4553-b154-853798df44d4" />

---

## 4. Configurar WordPress

#### 4.1 Crear la base de datos y usuario en MySQL

Abre el cliente de MySQL con:

```bash
sudo mysql -u root -p
```
<img width="848" height="74" alt="image" src="https://github.com/user-attachments/assets/f0adcbcd-3824-4851-9eec-23d706da0819" />

Dentro del cliente MySQL, ejecuta los siguientes comandos:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'tu_contraseña_segura';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
<img width="1089" height="483" alt="image" src="https://github.com/user-attachments/assets/461f05ac-3869-4261-8f98-7a977826def7" />

### 4.2 Crear el archivo de configuración de WordPress

Copia el archivo de ejemplo:

```bash
sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php
```
<img width="1152" height="89" alt="image" src="https://github.com/user-attachments/assets/45ed5137-0fdc-48c5-8b0a-4282456ddcea" />

### 4.3 Editar archivo de configuración de WordPress

Edita el archivo:

```bash
sudo nano /srv/www/wordpress/wp-config.php
```
<img width="1021" height="72" alt="image" src="https://github.com/user-attachments/assets/60f57748-a6f4-4758-b8e4-cef9113a28fd" />

### 4.4 Ajustar wp-config.php

Ajusta las líneas con el nombre de la base de datos, usuario y contraseña:

```
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', 'tu_contraseña_segura' );
define( 'DB_HOST', 'localhost' );
```
<img width="976" height="394" alt="image" src="https://github.com/user-attachments/assets/bd7aa83b-12d4-4613-8a07-524ae2aabff5" />

### 4.5 Configurar el servidor web

**Si usas Apache:**

```bash
sudo nano /etc/apache2/sites-available/wordpress.conf
```
<img width="1153" height="65" alt="image" src="https://github.com/user-attachments/assets/7f36196c-8b8d-4540-af23-ebca6abf07ea" />

### 4.6 Copia un contenido parecido a este:

```apache
<VirtualHost *:80>
    ServerName tu_dominio.com
    ServerAlias www.tu_dominio.com
    DocumentRoot /srv/www/wordpress

    <Directory /srv/www/wordpress>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined
</VirtualHost>
```
<img width="840" height="329" alt="image" src="https://github.com/user-attachments/assets/55758bff-b570-4a20-a6e9-cf39f344f437" />

---

# 5 Activa el sitio y los módulos necesarios:

```bash
sudo a2ensite wordpress
sudo a2enmod rewrite
sudo systemctl reload apache2
```
<img width="888" height="262" alt="image" src="https://github.com/user-attachments/assets/d4e250b3-42f4-44fb-a0ce-c01bddfcbd8e" />

---

# 6 Instalación final desde navegador

### Abre en tu navegador:
*http://<IP_DE_TU_SERVIDOR>/*
---
### 6.1 Creamos el usuario administrador, contraseña e introducimos correo electronico.

<img width="1091" height="927" alt="image" src="https://github.com/user-attachments/assets/56637447-2c87-4c5e-86e4-4bd129e6a986" />

**Mensaje de que todo salio bien, pulsamos en acceder para entrar en nuestro WordPress**

<img width="1086" height="520" alt="image" src="https://github.com/user-attachments/assets/32a1aaf5-9488-4ab2-913a-fe4952419be9" />

Esto es lo primero que vemos cuando entramos, pagina principal:

<img width="1167" height="520" alt="image" src="https://github.com/user-attachments/assets/b0f1796f-948f-4430-8557-cb62f74b06ab" />

---

# 7 Temas
### Implementación de un nuevo tema, puedes editarlo a tu gusto.
Como se puede ver en la imagen, cambié el logo de Astra por el escudo del mejor equipo del mundo

<img width="1107" height="764" alt="Captura desde 2025-09-26 10-33-48" src="https://github.com/user-attachments/assets/279f2af7-a726-4e2a-99b9-3c2d20218dca" />


---

# 8 Plugins
### Se pueden instalar todos los plugins que quieras.
Como se puede ver en la foto, yo descargue 2 plugins
<img width="790" height="669" alt="Captura desde 2025-09-26 10-43-26" src="https://github.com/user-attachments/assets/58c28368-386e-4a65-9613-d69498295786" />

## UpdraftPlus

Sirve para hacer copias de suguridad, en el apartado de ajustes puedes modificarlo:

<img width="790" height="669" alt="Captura desde 2025-09-26 10-42-33" src="https://github.com/user-attachments/assets/5d3e798c-3308-4312-8670-df3b7ffb6201" />















