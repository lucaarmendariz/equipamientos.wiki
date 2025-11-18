# 🖥️ Zerbitzuen Arkitektura Visual

```text
                               🌐 Internet
                                    │
                                    ▼
           ┌─────────────────────────────────────────┐
           │                🔑 SSH 2222             │
           │-----------------------------------------│
           │ Usuarios: backuser, adminuser           │
           │ Autenticación: clave pública            │
           │ Root login: ❌                           │
           │ Max conexiones: 2                        │
           │ Desconexión automática: 5 min           │
           └───────────────┬─────────────────────────┘
                           │
          ┌────────────────▼───────────────┐
          │ backuser                        │
          │ Acceso: SSH + GIT               │
          │ Ruta: /srv/repos/equipamientos/backend │
          └────────────────────────────────┘
                           │
          ┌────────────────▼───────────────┐
          │ adminuser                       │
          │ Acceso: SSH + GIT + Admin       │
          │ Ruta: Frontend + Backend        │
          └────────────────────────────────┘

────────────────────────────────────────────────────────────

           ┌─────────────────────────────────────────┐
           │                🟢 FTP 21/990           │
           │-----------------------------------------│
           │ Usuarios: frontuser, anónimo            │
           │ Seguridad: FTPS, chroot, permisos       │
           │ Rutas:                                   │
           │ - frontuser: /srv/repos/equipamientos/ftp_frontend │
           │ - anónimo: /srv/ftp/public               │
           └───────────────┬─────────────────────────┘
                           │
          ┌────────────────▼───────────────┐
          │ frontuser                        │
          │ Solo FTP                         │
          │ Subir frontend                   │
          └────────────────────────────────┘
                           │
          ┌────────────────▼───────────────┐
          │ anónimo                          │
          │ Solo lectura / escritura limitada│
          └────────────────────────────────┘

────────────────────────────────────────────────────────────

           ┌─────────────────────────────────────────┐
           │             🌐 Apache 80/443           │
           │-----------------------------------------│
           │ Frontend:                               │
           │ - Ruta: /srv/repos/equipamientos/ftp_frontend │
           │ - HTTPS con certificado autofirmado      │
           │ - Redirige HTTP → HTTPS                  │
           │ - Logs: taldeX-access.log / taldeX-error.log │
           │ Backend:                                │
           │ - Ruta: /srv/repos/equipamientos/backend│
           │ - IP permitidas: 192.168.201.0/22       │
           │ - Logs: zerbitzariX-access.log / zerbitzariX-error.log │
           └─────────────────────────────────────────┘
