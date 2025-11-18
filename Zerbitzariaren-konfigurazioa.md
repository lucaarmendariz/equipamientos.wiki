## AURKIBIDEA
- [SSH Zerbitzuaren Instalazioa](#ssh-zerbitzuaren-instalazioa)
- [Konfigurazio Fitxategia (SSH)](#konfigurazio-fitxategia-ssh)
- [Konfigurazioaren Azalpena](#konfigurazioaren-azalpena)
- [Gakoak Sortzea (Bezeroan)](#gakoak-sortzea-bezeroan)
- [Gako Publikoa Zerbitzarira Kopiatzea](#gako-publikoa-zerbitzarira-kopiatzea)
- [SSH Zerbitzua Berrabiaraztea](#ssh-zerbitzua-berrabiaraztea)
- [FTP Zerbitzuaren Instalazioa](#ftp-zerbitzuaren-instalazioa)
- [FTP Konfigurazio Fitxategia](#ftp-konfigurazio-fitxategia)
- [FTP Konfigurazioa](#ftp-konfigurazioa)
- [FTP Zerbitzua Berrabiaraztea](#ftp-zerbitzua-berrabiaraztea)
- [Ziurtagiri Autosinatua (FTP)](#ziurtagiri-autosinatua-ftp)
- [Apache Zerbitzua Instalazioa](#apache-zerbitzua-instalazioa)
- [Apache Ziurtagiria Autofirmatua](#apache-ziurtagiria-autofirmatua)
- [Frontend VirtualHost](#frontend-virtualhost)
- [Backend VirtualHost](#backend-virtualhost)
- [VirtualHost-ak Aktibatu](#virtualhost-ak-aktibatu)
- [Firewall Aktibatu](#firewall-aktibatu)
- [Erabiltzaileak eta Sarbideak](#erabiltzaileak-eta-sarbideak)
- [frontuser konfigurazioa (FTP)](#frontuser-konfigurazioa-ftp)
- [backuser konfigurazioa (SSH + GIT)](#backuser-konfigurazioa-ssh--git)
- [adminuser eta backuser SSH gakoak](#adminuser-eta-backuser-ssh-gakoak)
- [zergatia](## Zerbitzuen-Konfigurazioaren-Zergatia)


---
# SSH ZERBITZUAREN KONFIGURAZIOA
## SSH Zerbitzuaren Instalazioa

```bash
sudo apt update
sudo apt install openssh-server -y
systemctl status ssh
```

## Konfigurazio Fitxategia (SSH)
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

**PermitRootLogin no:** Root erabiltzailearen saio-hasiera zuzena debekatzen du, segurtasuna indartuz.

**PasswordAuthentication no:** Autentifikazioa gako publiko bidez bakarrik onartzen da, pasahitz bidezko indar-erasoak saihesteko.

**MaxAuthTries 2 eta MaxSessions 2:** Saiakera kopurua eta aldi bereko konexioak mugatzen ditu, erabilera desegokia ekiditeko.

**AllowUsers / DenyUsers:** Erabiltzaile bakoitzerako sarbide-kontrola; frontuser blokeatuta, backuser eta adminuser baimenduta.

**ClientAliveInterval 300 / ClientAliveCountMax 0:** Inaktibitatearen ondoren 5 minutura deskonektatze automatikoa.

**PubkeyAuthentication yes:** Pasahitzik gabe autentifikazio segurua ahalbidetzen du.

## Gakoak Sortzea (Bezeroan)
```bash
ssh-keygen -t ed25519 -C "erabiltzailea@IP_ordenagailua"
```
## Gako Publikoa Zerbitzarira Kopiatzea
```bash

ssh-copy-id -p 2222 backuser@192.168.201.52
cat ~/.ssh/id_ed25519.pub | ssh -p 2222 backuser@IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```
## SSH Zerbitzua Berrabiaraztea
```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```


# FTP ZERBITZUAREN KONFIGURAZIOA

## FTP Zerbitzuaren Instalazioa
```bash

sudo apt update
sudo apt install vsftpd -y
systemctl status vsftpd
```
## FTP Konfigurazio Fitxategia
```bash
sudo nano /etc/vsftpd.conf
```
## FTP Konfigurazioa
```bash
# Oinarrizko ezarpenak

listen=YES
listen_ipv6=NO
write_enable=YES

# Konexio anonimoak

anonymous_enable=YES
anon_root=/srv/ftp/public
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=NO

# Segurtasun ezarpenak

chroot_local_user=YES
user_sub_token=frontuser
local_root=/srv/repos/equipamientos/ftp_frontend
allow_writeable_chroot=YES

# Erabiltzaile zerrenda

userlist_enable=YES
userlist_deny=YES
userlist_file=/etc/vsftpd.user_list

## FTPS konfigurazioa (ziurtagiri autofirmatua)

ssl_enable=YES
allow_anon_ssl=NO
rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key
implicit_ssl=NO
force_local_data_ssl=YES
force_local_logins_ssl=YES
force_anon_data_ssl=NO
force_anon_logins_ssl=NO
```

## FTP Zerbitzua Berrabiaraztea
```bash
sudo systemctl restart vsftpd
```
## Ziurtagiri Autosinatua (FTP)
```bash
sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/ssl/private/vsftpd.key \
-out /etc/ssl/certs/vsftpd.crt
```


# APACHE ZERBITZUAREN KONFIGURAZIOA

## Apache Zerbitzua Instalazioa

```bash
sudo apt update
sudo apt install apache2
sudo a2enmod ssl rewrite headers
sudo systemctl restart apache2
```
## Apache Ziurtagiria Autofirmatua
```bash
sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/ssl/private/apache-selfsigned.key \
-out /etc/ssl/certs/apache-selfsigned.crt
``````
## Frontend VirtualHost

```bash
nano /etc/apache2/sites-available/frontend.conf
```
```bash
<VirtualHost *:80>
    ServerName talde2.edu
    ServerAlias www.talde2.edu
    Redirect permanent / https://www.talde2.edu/
</VirtualHost>

<VirtualHost *:443>
    ServerName www.talde2.edu
    DocumentRoot /srv/repos/equipamientos/ftp_frontend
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
```
## Backend VirtualHost
```bash

nano /etc/apache2/sites-available/frontend.conf
```

```bash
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
```
## VirtualHost-ak Aktibatu
``` bash

sudo a2ensite frontend.conf
sudo a2ensite backend.conf
sudo systemctl reload apache2
```
## Firewall Aktibatu
```bash
sudo ufw enable
sudo ufw allow 80
sudo ufw allow 443
```

# Erabiltzaileak eta Sarbideak


**frontuser**    Frontend fitxategiak FTP bidez igotzea    /srv/repos/equipamientos/ftp_frontend <br>
**backuser**	 Backend igotzea SSH/GIT bidez    /srv/repos/equipamientos/backend <br>
**adminuser**	 Kudeaketa orokorra    Frontend + backend, SSH, GIT <br>

## frontuser konfigurazioa (FTP)
```bash

sudo adduser frontuser
sudo usermod -d /srv/repos/equipamientos/ftp_frontend frontuser
sudo mkdir -p /srv/repos/equipamientos/ftp_frontend
sudo chown frontuser:www-data /srv/repos/equipamientos/ftp_frontend
sudo chmod -R 775 /srv/repos/equipamientos/ftp_frontend
```

## backuser konfigurazioa (SSH + GIT)
```bash

sudo -u backuser ssh-keygen -t rsa -b 4096 -C "backuser@gmail.com"
git remote add origin git@github.com:lucaarmendariz/equipamientos.git
git pull origin main
git push origin main
```
## adminuser eta backuser SSH gakoak

pauso berbera jarraitu behar dira erabiltzaile bakoiotzeko <br>
GitHub → Settings → SSH and GPG Keys → New SSH key <br>
 
**Title:** adminuser <br>
**Key type:** Authentication Key <br>
**Key:** hemen itsatsi sortu duzun gakoa <br>

# Zerbitzuen Konfigurazioaren Zergatia (Benetako Egoera)

Hemen azalduko dugu zergatik aukeratu diren konfigurazio bakoitzak, benetako enpresa-ingurune batean.

---

## SSH Zerbitzua

### Port 2222
Lehenetsitako 22 portua uzten bada, Internetera konektatuta dauden milaka makina automatizatuk pasahitzak probatzen dituzte. Portua aldatzeak eraso automatiko horien %90 kentzen du, eta log-ak garbi mantentzen dira.

### PermitRootLogin no
Root erabiltzailearen sarrera zuzena baimentzea arrisku handia da: eraso arrakastatsu bakar batek sistema osoaren kontrola emango luke. Industriako praktikan erabiltzaile arrunt bat + sudo erabiltzea da ohikoa.

### PasswordAuthentication no
Pasahitzak beti dira ahulguneak. Gako publiko/pribatua erabiltzea ia ezinezkoa da haustea eta segurtasun-maila altua ematen du.

### MaxAuthTries 2
Honek brute-force saiakerak mugatzen ditu, normalean 3-5 arteko balioak ohikoak dira.

### MaxSessions 2
Makinak baliabide mugatuak ditu; konexio gehiegi baimentzeak DoS txiki bat eragin dezake.

### AllowUsers / DenyUsers
Erabiltzaile bakoitzak sarbide minimoa du: frontuser blokeatua, backuser eta adminuser baimenduta. Honek erasotzaileak aurreikusi gabeko kontuekin sartzea eragozten du.

### ClientAliveInterval 300 / ClientAliveCountMax 0
Konexioak automatikoki itxiko dira 5 minututan erabiltzaileak ez badu aktibitateik, sareko arriskuak murrizteko.

---

## FTP Zerbitzua

### FTPS + Ziurtagiri Autofirmatua
FTP arruntak testu lauan bidaltzen ditu kredentzialak, arriskutsua. FTPS konexio enkriptatua erabiltzea segurtasuna bermatzen du.

### anonymous_enable=YES
Publikoki partekatzeko edo dokumentazio txikia igo/jaisteko erabiltzen da. Karpeta mugatua eta baimen kontrolatuak mantentzen dira.

### chroot_local_user=YES
Erabiltzaileak ezin du bere direktoriotik kanpo nabigatu, filesystem osoa babesteko.

### userlist_enable + deny/allow
Sarbidea erabiltzaile zehatzetara mugatzen da, politika segurua bermatzeko.

---

## Apache Frontend (HTTPS)

### HTTPS derrigorrezkoa
Erabiltzaileen datuak babesteko eta MITM erasoak saihesteko. Nabigatzaile modernoek HTTPS soilik onartzen dute formatu seguruan.

### HTTP → HTTPS birbideraketa
Erabiltzaileak beti sartuko dira segurtasun maila altuenarekin, nahiz eta URL-an "http" idatzi.

### Log fitxategi pertsonalizatuak
Enpresetan log-ak banatuta eduki behar dira: akatsen jarraipena, sarbide estatistikak, segurtasun arazoen detekzioa.

### DokumentRoot apartekoa
Frontend garatzaileek ez dute baimenik sisteman, euren lan-eremua Apache-tik isolatuta dago.

---

## Apache Backend (Sarbide Murriztua)

### Require ip X.X.X.X
Backend-ek normalean APIak edo datu sentikorrak kudeatzen ditu. Sarbidea makina zehatzetara mugatzea arriskuak murrizten ditu.

---

## Erabiltzaileak

### frontuser
FTP bidez fitxategiak igotzeko erabiltzailea. Ez du SSH baimenik. **Least privilege** printzipioa aplikatzen da.

### backuser
SSH + GIT bidez backend kudeatzeko erabiltzailea. Ez du FTP bidez igotzeko baimenik.

### adminuser
Sistema osoaren kudeaketa egiten du: sudo, SSH, GIT, konfigurazio fitxategietara sarbidea. Bakarrik hau da sistemako administratzailea.

---

