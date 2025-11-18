# SSH Zerbitzua – Instalazioa eta Konfigurazioa

Dokumentu honek SSH zerbitzuaren instalazioa, konfigurazioa eta segurtasun-ezarpenak azaltzen ditu, ingurune profesional eta produkziokoetan aplikatzeko moduan.

---

## Indizea
1. [SSH Zerbitzuaren Instalazioa](#1-ssh-zerbitzuaren-instalazioa)
   1. [Instalazioa](#11-instalazioa)
   2. [Zerbitzuaren egoera egiaztatzea](#12-zerbitzuaren-egoera-egiaztatzea)
   3. [Zerbitzua martxan ez badago](#13-zerbitzua-martxan-ez-badago)
2. [SSH Konfigurazio Fitxategia](#2-ssh-konfigurazio-fitxategia)
3. [Konfigurazioaren Azalpena (Pausoz Pauso)](#3-konfigurazioaren-azalpena-pausoz-pauso)
   1. [SSH portua aldatzea](#31-ssh-portua-aldatzea)
   2. [Saioa hasteko denbora](#32-saioa-hasteko-denbora)
   3. [Root erabiltzailea desgaitzea](#33-root-erabiltzailea-desgaitzea)
   4. [Autentifikazio saiakera kopurua](#34-autentifikazio-saiakera-kopurua)
   5. [Aldi bereko konexio kopurua](#35-aldi-bereko-konexio-kopurua)
   6. [Baimendutako eta debekatutako erabiltzaileak](#36-baimendutako-eta-debekatutako-erabiltzaileak)
   7. [Pasahitz-autentifikazioa desgaitzea](#37-pasahitz-autentifikazioa-desgaitzea)
   8. [Gako publiko bidezko autentifikazioa](#38-gako-publiko-bidezko-autentifikazioa)
   9. [Inaktibitateagatik deskonektatzea](#39-inaktibitateagatik-deskonektatzea)
4. [SSH Gakoak Sortzea (Bezeroan)](#4-ssh-gakoak-sotzea-bezeroan)
5. [Gako publikoa zerbitzarira kopiatzea](#5-gako-publikoa-zerbitzarira-kopiatzea)
6. [SSH Zerbitzua Berrabiaraztea](#6-ssh-zerbitzua-berrabiaraztea)

---

# 1. SSH Zerbitzuaren Instalazioa

SSH zerbitzua erabiltzen da backuser eta adminuser erabiltzaileek backend-era modu seguruan konektatzeko.  
Autentifikazioa gako publiko-pribatuz egiten da, eta pasahitz bidezko saio-hasierak desgaituta daude.

## 1.1 Instalazioa

```bash
sudo apt update
sudo apt install openssh-server -y
```
## 1.2 Zerbitzuaren egoera egiaztatzea
```bash
systemctl status ssh
```
## 1.3 Zerbitzua martxan ez badago
```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```
# 2. SSH Konfigurazio Fitxategia
SSH konfigurazio nagusia /etc/ssh/sshd_config fitxategian dago.
Editatzeko:

```bash
sudo nano /etc/ssh/sshd_config
```

# 3. Konfigurazioaren Azalpena
 
## 3.1 SSH portua aldatzea

Portua segurtasun handiagoa lortzeko 22-tik 2222-ra aldatzen da:
```bash
Port 2222
```
## 3.2 Saioa hasteko denbora
Erabiltzaileak gehienez 5 minutu ditu saioa hasteko:

```bash
LoginGraceTime 5m
```

## 3.3 Root erabiltzailea desgaitzea

PermitRootLogin no
Root kontuak ezin du SSH bidez konektatu.

3.4 Autentifikazio saiakera kopurua

MaxAuthTries 2
Bi saiakera baino gehiago ez dira onartzen.

3.5 Aldi bereko konexio kopurua

MaxSessions 2
Bezero bakoitzak gehienez bi saio izan ditzake aldi berean.

3.6 Baimendutako eta debekatutako erabiltzaileak

AllowUsers backuser adminuser
DenyUsers frontuser
Baimendutako erabiltzaileak: backuser, adminuser.
Debekatutako erabiltzailea: frontuser.

3.7 Pasahitz-autentifikazioa desgaitzea

PasswordAuthentication no
3.8 Gako publiko bidezko autentifikazioa

PubkeyAuthentication yes
3.9 Inaktibitateagatik deskonektatzea

ClientAliveInterval 300
ClientAliveCountMax 0
4. SSH Gakoak Sotzea (Bezeroan)
Gako pare bat sortzeko:


ssh-keygen -t ed25519 -C "erabiltzailea@ordenagailua"
Sortutako fitxategiak:

~/.ssh/id_ed25519 → gako pribatua

~/.ssh/id_ed25519.pub → gako publikoa

5. Gako publikoa zerbitzarira kopiatzea
Metodo gomendatua:


ssh-copy-id -p 2222 backuser@192.168.201.52
Metodo eskuzkoa:


cat ~/.ssh/id_ed25519.pub | ssh -p 2222 backuser@IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
6. SSH Zerbitzua Berrabiaraztea

sudo systemctl restart ssh
sudo systemctl status ssh
