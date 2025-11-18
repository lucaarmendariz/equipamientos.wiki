# Configuración de Servicios: SSH, VSFTPD y Apache

## 1. Instalación y Configuración de SSH

### 📥 Instalación del Servicio SSH

SSH permite que *backuser* y *adminuser* se conecten de forma segura al
backend mediante autenticación por claves públicas, sin usar
contraseñas.

``` bash
sudo apt update
sudo apt install openssh-server -y
systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable ssh
```

### 📁 Archivo de Configuración

Ruta:

    /etc/ssh/sshd_config

Editar:

``` bash
sudo nano /etc/ssh/sshd_config
```

### 🛠 Configuración Explicada

-   **Port 2222** -- Cambia el puerto por defecto.
-   **LoginGraceTime 5m** -- Tiempo para iniciar sesión.
-   **PermitRootLogin no** -- Bloquea acceso root.
-   **MaxAuthTries 2** -- Solo 2 intentos permitidos.
-   **MaxSessions 2** -- Máximo 2 sesiones por usuario.
-   **AllowUsers backuser adminuser**
-   **DenyUsers frontuser**
-   **PasswordAuthentication no** -- Sin contraseñas.
-   **PubkeyAuthentication yes** -- Solo claves públicas.
-   **ClientAliveInterval 300 / CountMax 0** -- Cierre tras 5 min
    inactividad.

### 🔑 Generación de claves SSH (cliente)

``` bash
ssh-keygen -t ed25519 -C "usuario@equipo"
```

### 📤 Copiar clave pública al servidor

``` bash
ssh-copy-id -p 2222 backuser@192.168.201.52
```

### 🔁 Reiniciar el servicio SSH

``` bash
sudo systemctl restart ssh
```

------------------------------------------------------------------------

## 2. Instalación y Configuración de VSFTPD

### 📥 Instalación

``` bash
sudo apt update
sudo apt install vsftpd -y
systemctl status vsftpd
```

### 📁 Archivo de Configuración

    /etc/vsftpd.conf

Editar con:

``` bash
sudo nano /etc/vsftpd.conf
```

### 🛠 Configuración Explicada

#### 3.1 Opciónes básicas

    listen=YES
    listen_ipv6=NO
    write_enable=YES

#### 👤 Conexiones anónimas

    anonymous_enable=YES
    anon_root=/srv/ftp/public
    anon_upload_enable=YES
    anon_mkdir_write_enable=YES
    anon_other_write_enable=NO

#### 🔒 Seguridad y chroot

    chroot_local_user=YES
    local_root=/srv/repos/equipamientos/ftp_frontend
    allow_writeable_chroot=YES

#### 🚫 Lista de usuarios bloqueados

    userlist_enable=YES
    userlist_deny=YES
    userlist_file=/etc/vsftpd.user_list

#### 🔐 FTPS con certificado autofirmado

Comando:

``` bash
sudo openssl req -x509 -nodes -days 365   -newkey rsa:2048   -keyout /etc/ssl/private/vsftpd.key   -out /etc/ssl/certs/vsftpd.crt
```

Activación:

    ssl_enable=YES
    rsa_cert_file=/etc/ssl/certs/vsftpd.crt
    rsa_private_key_file=/etc/ssl/private/vsftpd.key

### 🔁 Reinicio del servicio

``` bash
sudo systemctl restart vsftpd
```

------------------------------------------------------------------------

## 3. Configuración del Servidor Web Apache

### 🔧 Instalación

``` bash
sudo apt update
sudo apt install apache2
sudo a2enmod ssl rewrite headers
sudo systemctl restart apache2
```

### 🔐 Certificado autofirmado

``` bash
sudo openssl req -x509 -nodes -days 365   -newkey rsa:2048   -keyout /etc/ssl/private/apache-selfsigned.key   -out /etc/ssl/certs/apache-selfsigned.crt
```

------------------------------------------------------------------------

## 4. VirtualHost del Frontend

Archivo:

    /etc/apache2/sites-available/frontend.conf

``` apache
<VirtualHost *:80>
    ServerName talde2.edu
    ServerAlias www.taldeX.edu
    Redirect permanent / https://www.talde2.edu/
</VirtualHost>

<VirtualHost *:443>
    ServerName www.talde2.edu
    DocumentRoot /srv/repos/equipamientos/frontend
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

    <Directory /srv/repos/equipamientos/frontend>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

------------------------------------------------------------------------

## 5. VirtualHost del Backend

Archivo:

    /etc/apache2/sites-available/backend.conf

``` apache
<VirtualHost *:80>
    ServerName zerbitzari2.edu
    ServerAlias www.zerbitzari2.edu
    Redirect permanent / https://www.zerbitzari2.edu/
</VirtualHost>

<VirtualHost *:443>
    ServerName www.zerbitzari2.edu
    DocumentRoot /srv/repos/equipamientos/backend
    SSLEngine on

    <Directory /srv/repos/equipamientos/backend>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require ip 192.168.201.0/22
    </Directory>
</VirtualHost>
```

------------------------------------------------------------------------

## 6. Activar VirtualHosts

``` bash
sudo a2ensite frontend.conf
sudo a2ensite backend.conf
sudo systemctl reload apache2
```

------------------------------------------------------------------------

## 7. Firewall

``` bash
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

------------------------------------------------------------------------

## 8. Usuarios y Permisos

### Frontuser (FTP)

``` bash
sudo adduser frontuser
sudo usermod -d /srv/repos/equipamientos/ftp_frontend frontuser
sudo mkdir -p /srv/repos/equipamientos/ftp_frontend
sudo chown frontuser:www-data /srv/repos/equipamientos/ftp_frontend
sudo chmod -R 775 /srv/repos/equipamientos/ftp_frontend
```

### Rsync FTP → Frontend

Crontab:

    * * * * * rsync -av --delete /srv/repos/equipamientos/ftp_frontend/ /srv/repos/equipamientos/frontend/

### Backuser (SSH + Git)

``` bash
sudo -u backuser ssh-keygen -t rsa -b 4096 -C "backuser@gmail.com"
git remote add origin git@github.com:lucaarmendariz/equipamientos.git
git pull origin main
git push origin main
```

### GitHub: añadir clave SSH

Ruta:\
**GitHub → Settings → SSH Keys → New SSH Key**

------------------------------------------------------------------------
