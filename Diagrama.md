# 🖥️ Zerbitzuen Arkitektura Bisuala

```text
                               🌐 Internet
                                    │
                                    ▼
           ┌─────────────────────────────────────────────┐
           │                   🔑 SSH 2222               │
           │---------------------------------------------│
           │ Erabiltzaileak: backuser, adminuser          │
           │ Autentifikazioa: klabe publikoa              │
           │ Root login: ❌                               │
           │ Max konexioak: 2                             │
           │ Deskonektazio automatikoa: 5 min             │
           └───────────────┬─────────────────────────────┘
                           │
          ┌────────────────▼─────────────────────────┐
          │ backuser                                     │
          │ Sarbidea: SSH + GIT                          │
          │ Karpeta: /srv/repos/equipamientos/backend   │
          └────────────────────────────────────────────┘
                           │
          ┌────────────────▼─────────────────────────┐
          │ adminuser                                    │
          │ Sarbidea: SSH + GIT + Administrazioa         │
          │ Karpetak: Frontend + Backend                 │
          └────────────────────────────────────────────┘

─────────────────────────────────────────────────────────────

           ┌─────────────────────────────────────────────┐
           │                   🟢 FTP 21/990             │
           │---------------------------------------------│
           │ Erabiltzaileak: frontuser, anonimoa         │
           │ Segurtasuna: FTPS, chroot, baimen kontrolatua│
           │ Karpeta nagusiak:                            │
           │ - frontuser: /srv/repos/equipamientos/ftp_frontend │
           │ - anonimoa: /srv/ftp/public                  │
           └───────────────┬─────────────────────────────┘
                           │
          ┌────────────────▼─────────────────────────┐
          │ frontuser                                    │
          │ Bakarrik FTP                                  │
          │ Frontend igo ahal izatea                     │
          └────────────────────────────────────────────┘
                           │
          ┌────────────────▼─────────────────────────┐
          │ anonimoa                                     │
          │ Irakurri/Idatzi mugatua                     │
          └────────────────────────────────────────────┘

─────────────────────────────────────────────────────────────

           ┌─────────────────────────────────────────────┐
           │                  🌐 Apache 80/443           │
           │---------------------------------------------│
           │ Frontend:                                   │
           │ - Karpeta: /srv/repos/equipamientos/ftp_frontend │
           │ - HTTPS: ziurtagiri autofirmatua           │
           │ - HTTP → HTTPS birbideratzea               │
           │ - Log-ak: taldeX-access.log / taldeX-error.log │
           │ Backend:                                   │
           │ - Karpeta: /srv/repos/equipamientos/backend│
           │ - Baimendutako IP-ak: 192.168.201.0/22     │
           │ - Log-ak: zerbitzariX-access.log / zerbitzariX-error.log │
           └─────────────────────────────────────────────┘
