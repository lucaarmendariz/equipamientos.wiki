# Dokumentu Teknikoa

## 📁 Indizea

1. [[SSH Zerbitzuaren Instalazioa](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#ssh-zerbitzuaren-instalazioa)](#ssh-zerbitzuaren-instalazioa)
2. [[SSH Konfigurazio Fitxategia](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#ssh-konfigurazio-fitxategia)](#ssh-konfigurazio-fitxategia)
3. [[SSH Konfigurazioaren Azalpena](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#ssh-konfigurazioaren-azalpena)](#ssh-konfigurazioaren-azalpena)
4. [[SSH Gakoak Sortzea](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#ssh-gakoak-sortzea)](#ssh-gakoak-sortzea)
5. [[Gako Publikoa Zerbitzarira Kopiatzea](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#gako-publikoa-zerbitzarira-kopiatzea)](#gako-publikoa-zerbitzarira-kopiatzea)
6. [[SSH Zerbitzua Berrabiaraztea](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#ssh-zerbitzua-berrabiaraztea)](#ssh-zerbitzua-berrabiaraztea)
7. [[VSFTPD Zerbitzuaren Instalazioa](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#vsftpd-zerbitzuaren-instalazioa)](#vsftpd-zerbitzuaren-instalazioa)
8. [[VSFTPD Konfigurazio Fitxategia](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#vsftpd-konfigurazio-fitxategia)](#vsftpd-konfigurazio-fitxategia)
9. [[VSFTPD Konfigurazioaren Azalpena](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#vsftpd-konfigurazioaren-azalpena)](#vsftpd-konfigurazioaren-azalpena)
10. [[VSFTPD Zerbitzua Berrabiaraztea](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#vsftpd-zerbitzua-berrabiaraztea)](#vsftpd-zerbitzua-berrabiaraztea)
11. [[Apache Web Zerbitzaria](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#apache-web-zerbitzaria)](#apache-web-zerbitzaria)
12. [[Erabiltzaileak eta Sarbideak](https://chatgpt.com/c/691cabdd-c294-832e-bda8-abcd10879e45#erabiltzaileak-eta-sarbideak)](#erabiltzaileak-eta-sarbideak)

---

## SSH Zerbitzuaren Instalazioa

SSH zerbitzua backuser eta adminuser erabiltzaileek backend-era seguru konektatzeko erabiltzen da. Konexioak gako publiko/pribatua bidez autentikatzen dira, pasahitzak ez dira erabiltzen, eta saioak kontrolatzen dira (portua aldatu, root erabiltzailea blokeatu, saio denbora mugatua). Horrela, backend fitxategiak kudeatzea eta GIT bidez push/pull egitea seguru egiten da.

### Linux sistema gehienetan SSH instalatzeko

```bash
sudo apt update
sudo apt install openssh-server -y
```

### Zerbitzuaren egoera egiaztatzeko

```bash
systemctl status ssh
```

### Martxan ez badago

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

**Laburpena:** SSH zerbitzua konekzio urrun eta seguruak ahalbidetzen ditu...

---

## SSH Konfigurazio Fitxategia

`/etc/ssh/sshd_config`

Editatu:

```bash
sudo nano /etc/ssh/sshd_config
```

**Laburpena:** Fitxategi honetan ezartzen dira portuak, autentifikazio moduak, saio muga eta segurtasun-parametroak.

---

## SSH Konfigurazioaren Azalpena

### 🔹 3.1. SSH Portua Aldatzea

Port 2222

### 🔹 3.2. Saioa Hasteko Denbora

LoginGraceTime 5m

### 🔹 3.3. Root Erabiltzailea Desgaitzea

PermitRootLogin no

### 🔹 3.4. Autentifikazio Saiakera Kopurua

MaxAuthTries 2

### 🔹 3.5. Aldi Bereko Gehienezko Konexioak

MaxSessions 2

### 🔹 3.6. Baimendutako eta Debekatutako Erabiltzaileak

AllowUsers backuser adminuser
DenyUsers frontuser

### 🔹 3.7. Pasahitz Autentifikazioa Desgaitzea

PasswordAuthentication no

### 🔹 3.8. Gako Publiko bidezko Autentifikazioa

PubkeyAuthentication yes

### 🔹 3.9. Inaktibitateagatik Deskonektatzea

ClientAliveInterval 300
ClientAliveCountMax 0

**Laburpena:** Segurtasun neurri hauek konexioak babesten dituzte...

---

## SSH Gakoak Sortzea

```bash
ssh-keygen -t ed25519 -C "erabiltzailea@ordenagailua"
```

Sortutako fitxategiak:
`~/.ssh/id_ed25519` → gako pribatua
`~/.ssh/id_ed25519.pub` → gako publikoa

---

## Gako Publikoa Zerbitzarira Kopiatzea

2222 portua erabiliz:

```bash
ssh-copy-id -p 2222 backuser@192.168.201.52
```

Eskuz:

```bash
cat ~/.ssh/id_ed25519.pub | ssh -p 2222 backuser@IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

**Laburpena:** Gako publikoa zerbitzarira igotzeak SSH bidezko konekzio seguruak ahalbidetzen ditu.

---

## SSH Zerbitzua Berrabiaraztea

```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```

**Laburpena:** Aldaketak aplikatu eta zerbitzuaren egoera egiaztatzen da.

---

## VSFTPD Zerbitzuaren Instalazioa

FTP zerbitzaria frontend fitxategiak igotzeko erabiltzen da frontuser-entzat...

```bash
sudo apt update
sudo apt install vsftpd -y
```

```bash
systemctl status vsftpd
```

---

## VSFTPD Konfigurazio Fitxategia

`/etc/vsftpd.conf`

```bash
sudo nano /etc/vsftpd.conf
```

**Laburpena:** Fitxategi honetan FTP zerbitzuaren porta, baimenak, CHROOT, anonimoen sarbidea eta FTPS ezarpenak ezartzen dira.

---

## VSFTPD Konfigurazioaren Azalpena

### 3.1. 🧩 Oinarrizko ezarpenak

listen=YES
listen_ipv6=NO
write_enable=YES

### 3.2. 👤 Konexio Anonimoak

anonymous_enable=YES
anon_root=/srv/ftp/public
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=NO

### 3.3. 🔒 Segurtasun Ezarpenak

chroot_local_user=YES
user_sub_token=frontuser
local_root=/srv/repos/equipamientos/ftp_frontend
allow_writeable_chroot=YES

### 3.4. 🚫 Erabiltzaile zerrenda

userlist_enable=YES
userlist_deny=YES
userlist_file=/etc/vsftpd.user_list

### 3.5. 🔐 FTPS konfigurazioa

ssl_enable=YES
allow_anon_ssl=NO
rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key
implicit_ssl=NO

### 3.6. 🔐 Erabiltzaile Autentifikatuentzako Segurtasun Arauak

force_local_data_ssl=YES
force_local_logins_ssl=YES

### 3.7. ⚙ Anonimoentzako SSL Ez Derrigorrezkoa

force_anon_data_ssl=NO
force_anon_logins_ssl=NO

**Laburpena:** vsftpd FTP zerbitzua erabiltzaile anonimo eta autentifikatuentzat seguru bihurtzen da...

---

## VSFTPD Zerbitzua Berrabiaraztea

```bash
sudo systemctl restart vsftpd
```

**Laburpena:** Aldaketak aplikatu eta zerbitzuak martxan jarraitzen du.

---

## Apache Web Zerbitzaria

### Instalazioa

```bash
sudo apt update
sudo apt install apache2
sudo a2enmod ssl rewrite headers
sudo systemctl restart apache2
```

### Ziurtagiri autofirmatua

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/apache-selfsigned.key \
-out /etc/ssl/certs/apache-selfsigned.crt
```

### Frontend VirtualHost

*(Erabiltzaileak bidalitakoa txertatua)*

### Backend VirtualHost

*(Erabiltzaileak bidalitakoa txertatua)*

### Firewall

```bash
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

---

## Erabiltzaileak eta Sarbideak

### frontuser (FTP)

```bash
sudo adduser frontuser
sudo usermod -d /srv/repos/equipamientos/ftp_frontend frontuser
```

### backuser (SSH + GIT)

```bash
ssh-keygen -t rsa -b 4096 -C "backuser@gmail.com"
```

### adminuser

Kudeaketa orokorra, SSH eta Git baimen osoak.

---