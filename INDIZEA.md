# Dokumentazioa: SSH, FTP eta Web Zerbitzuak

## Índice
- [SSH Zerbitzuaren Instalazioa](#ssh-zerbitzuaren-instalazioa)
- [SSH Konfigurazio Fitxategia](#ssh-konfigurazio-fitxategia)
- [SSH Konfigurazioaren Azalpena](#ssh-konfigurazioaren-azalpena)
- [SSH Gakoak Sortzea (Bezeroan)](#ssh-gakoak-sortzea-bezeroan)
- [Gako Publikoa Zerbitzarira Kopiatzea](#gako-publikoa-zerbitzarira-kopiatzea)
- [SSH Zerbitzua Berrabiaraztea](#ssh-zerbitzua-berrabiaraztea)
- [vsftpd Zerbitzuaren Instalazioa](#vsftpd-zerbitzuaren-instalazioa)
- [vsftpd Konfigurazio Fitxategia](#vsftpd-konfigurazio-fitxategia)
- [vsftpd Konfigurazioa Pauso-pauso](#vsftpd-konfigurazioa-pauso-pauso)
- [vsftpd Zerbitzua Berrabiaraztea](#vsftpd-zerbitzua-berrabiaraztea)
- [Apache Web Zerbitzaria](#apache-web-zerbitzaria)
- [Erabiltzaileak eta Sarbideak](#erabiltzaileak-eta-sarbideak)
- [Footer](#footer)

---
# SSH ZERNIBITZUAREN KONFIGURAZIOA
## Zerbitzuaren Instalazioa

```bash
sudo apt update
sudo apt install openssh-server -y
systemctl status ssh
```

## Konfigurazio Fitxategia
```bash
sudo nano /etc/ssh/sshd_config
```
## Konfigurazioaren Azalpena
```bash
Port 2222
LoginGraceTime 5m
PermitRootLogin no
MaxAuthTries 2
MaxSessions 2
AllowUsers backuser adminuser
DenyUsers frontuser
PasswordAuthentication no
PubkeyAuthentication yes
ClientAliveInterval 300
ClientAliveCountMax 0
```
**Port 2222:** Lehenetsitako portua (22) aldatzen dugu, eraso automatikoak murrizteko.

PermitRootLogin no: Root erabiltzailearen saio-hasiera zuzena debekatzen du, segurtasuna indartuz.

PasswordAuthentication no: Autentifikazioa gako publiko bidez bakarrik onartzen da, pasahitz bidezko indar-erasoak saihesteko.

MaxAuthTries 2 eta MaxSessions 2: Saiakera kopurua eta aldi bereko konexioak mugatzen ditu, erabilera desegokia ekiditeko.

AllowUsers / DenyUsers: Erabiltzaile bakoitzerako sarbide-kontrola; frontuser blokeatuta, backuser eta adminuser baimenduta.

ClientAliveInterval 300 / ClientAliveCountMax 0: Inaktibitatearen ondoren 5 minutura deskonektatze automatikoa.

PubkeyAuthentication yes: Pasahitzik gabe autentifikazio segurua ahalbidetzen du.
SSH Gakoak Sortzea (Bezeroan)
bash
Copiar código
ssh-keygen -t ed25519 -C "erabiltzailea@ordenagailua"
Gako Publikoa Zerbitzarira Kopiatzea
bash
Copiar código
ssh-copy-id -p 2222 backuser@192.168.201.52
bash
Copiar código
cat ~/.ssh/id_ed25519.pub | ssh -p 2222 backuser@IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
SSH Zerbitzua Berrabiaraztea
bash
Copiar código
sudo systemctl restart ssh
sudo systemctl status ssh
vsftpd Zerbitzuaren Instalazioa
bash
Copiar código
sudo apt update
sudo apt install vsftpd -y
systemctl status vsftpd
vsftpd Konfigurazio Fitxategia
bash
Copiar código
sudo nano /etc/vsftpd.conf
vsftpd Konfigurazioa Pauso-pauso
Oinarrizko ezarpenak
text
Copiar código
listen=YES
listen_ipv6=NO
write_enable=YES
Konexio anonimoak
text
Copiar código
anonymous_enable=YES
anon_root=/srv/ftp/public
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=NO
Segurtasun ezarpenak
text
Copiar código
chroot_local_user=YES
user_sub_token=frontuser
local_root=/srv/repos/equipamientos/ftp_frontend
allow_writeable_chroot=YES
Erabiltzaile zerrenda
text
Copiar código
userlist_enable=YES
userlist_deny=YES
userlist_file=/etc/vsftpd.user_list
FTPS konfigurazioa (ziurtagiri autofirmatua)
bash
Copiar código
sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/ssl/private/vsftpd.key \
-out /etc/ssl/certs/vsftpd.crt
text
Copiar código
ssl_enable=YES
allow_anon_ssl=NO
rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key
implicit_ssl=NO
force_local_data_ssl=YES
force_local_logins_ssl=YES
force_anon_data_ssl=NO
force_anon_logins_ssl=NO
vsftpd Zerbitzua Berrabiaraztea
bash
Copiar código
sudo systemctl restart vsftpd
Apache Web Zerbitzaria
Instalazioa
bash
Copiar código
sudo apt update
sudo apt install apache2
sudo a2enmod ssl rewrite headers
sudo systemctl restart apache2
HTTPS ziurtagiri autofirmatua
bash
Copiar código
sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/ssl/private/apache-selfsigned.key \
-out /etc/ssl/certs/apache-selfsigned.crt
Frontend VirtualHost
apache
Copiar código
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
    ErrorLog ${APACHE_LOG_DIR}/talde2-error.log
    CustomLog ${APACHE_LOG_DIR}/talde2-access.log combined
</VirtualHost>
Backend VirtualHost
apache
Copiar código
<VirtualHost *:80>
    ServerName zerbitzari2.edu
    ServerAlias www.zerbitzari2.edu
    Redirect permanent / https://www.zerbitzari2.edu/
</VirtualHost>

<VirtualHost *:443>
    ServerName www.zerbitzari2.edu
    DocumentRoot /srv/repos/equipamientos/backend
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
    <Directory /srv/repos/equipamientos/backend>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require ip 192.168.201.0/22
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/zerbitzari2-error.log
    CustomLog ${APACHE_LOG_DIR}/zerbitzari2-access.log combined
</VirtualHost>
VirtualHost-ak aktibatu
bash
Copiar código
sudo a2ensite frontend.conf
sudo a2ensite backend.conf
sudo systemctl reload apache2
Firewall
bash
Copiar código
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
Erabiltzaileak eta Sarbideak
Erabiltzailea	Helburua	Sarbideak
frontuser	Frontend fitxategiak FTP bidez igotzea	/srv/repos/equipamientos/ftp_frontend
backuser	Backend igotzea SSH/GIT bidez	/srv/repos/equipamientos/backend
adminuser	Kudeaketa orokorra	Frontend + backend, SSH, GIT

frontuser konfigurazioa (FTP)
bash
Copiar código
sudo adduser frontuser
sudo usermod -d /srv/repos/equipamientos/ftp_frontend frontuser
sudo mkdir -p /srv/repos/equipamientos/ftp_frontend
sudo chown frontuser:www-data /srv/repos/equipamientos/ftp_frontend
sudo chmod -R 775 /srv/repos/equipamientos/ftp_frontend
bash
Copiar código
sudo crontab -e -u adminuser
* * * * * rsync -av --delete /srv/repos/equipamientos/ftp_frontend/ /srv/repos/equipamientos/frontend/
backuser konfigurazioa (SSH + GIT)
bash
Copiar código
sudo -u backuser ssh-keygen -t rsa -b 4096 -C "backuser@gmail.com"
git remote add origin git@github.com:lucaarmendariz/equipamientos.git
git pull origin main
git push origin main
adminuser konfigurazioa
GitHub → Settings → SSH and GPG Keys → New SSH key

vbnet
Copiar código
Title: backend-server
Key type: Authentication Key
Key: hemen itsatsi sortu duzun gakoa