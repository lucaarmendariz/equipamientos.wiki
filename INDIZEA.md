# Indizea – Zerbitzuak eta Konfigurazioak

## 1. SSH Zerbitzua
1.1 Instalazioa  
1.2 Konfigurazio Fitxategia  
1.3 Konfigurazioaren Azalpena  
   1.3.1 SSH Portua Aldatzea  
   1.3.2 Saioa Hasteko Denbora  
   1.3.3 Root Erabiltzailea Desgaitzea  
   1.3.4 Autentifikazio Saiakera Kopurua  
   1.3.5 Aldi Bereko Gehienezko Konexioak  
   1.3.6 Baimendutako eta Debekatutako Erabiltzaileak  
   1.3.7 Pasahitz Autentifikazioa Desgaitzea  
   1.3.8 Gako Publiko bidezko Autentifikazioa  
   1.3.9 Inaktibitateagatik Deskonektatzea  
1.4 SSH Gakoak Sortzea (Bezeroan)  
1.5 Gako Publikoa Zerbitzarira Kopiatzea  
1.6 SSH Zerbitzua Berrabiaraztea  

## 2. FTP Zerbitzua (vsftpd)
2.1 Instalazioa  
2.2 Konfigurazio Fitxategia  
2.3 Konfigurazioa Pauso-pauso  
   2.3.1 Oinarrizko ezarpenak  
   2.3.2 Konexio Anonimoak  
   2.3.3 Segurtasun Ezarpenak (CHROOT)  
   2.3.4 Erabiltzaile Zerrenda (Debekatutakoak)  
   2.3.5 FTP Segurua (FTPS) Ziurtagiri Autofirmatuarekin  
   2.3.6 Erabiltzaile Autentifikatuentzako Segurtasun Arauak  
   2.3.7 Anonimoentzako SSL Ez Derrigorrezkoa  
2.4 Zerbitzua Berrabiaraztea  

## 3. Web Zerbitzaria (Apache)
3.1 Instalazioa eta Moduluak  
3.2 Ziurtagiri Autofirmatua Sortzea (HTTPS)  
3.3 Frontend Virtual Host-a  
3.4 Backend Virtual Host-a  
3.5 VirtualHost-ak Aktibatu  
3.6 Firewall Konfigurazioa  

## 4. Erabiltzaileak eta Sarbideak
4.1 Erabiltzaileak eta Helburuak  
   - frontuser  
   - backuser  
   - adminuser  
4.2 frontuser Konfigurazioa (FTP)  
4.3 Sinkronizazioa FTP → Frontend (Rsync)  
4.4 backuser Konfigurazioa (SSH + GIT)  
4.5 adminuser Konfigurazioa  

## 5. GitHub SSH Gakoak
5.1 Gehitu SSH Key GitHub-era  
5.2 Segurtasun Gakoaren bidez Push/Pull Baimena  
