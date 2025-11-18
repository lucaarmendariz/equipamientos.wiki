# 🖥️ Zerbitzuen Arkitektura Visual

```text
                           🌐 Internet
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
  🔑 SSH 2222             🟢 FTP 21/990           🌐 Apache 80/443
  (Secure Shell)          (FTPS / anonimo)        (Frontend + Backend)
        │                      │                      │
  ┌─────┴─────┐         ┌──────┴──────┐        ┌──────┴──────┐
  │ backuser  │         │ frontuser   │        │ Frontend     │
  │ (SSH+GIT) │         │ (FTP)       │        │ /srv/repos/...│
  │            │        │ anon: /srv/ftp/public │
  │ IP: ...   │         │ write access           │
  │ Key auth  │         │ chroot: yes            │
  └───────────┘         └─────────────┘        └─────┬────────┘
                                                      │
                                              ┌───────▼───────┐
                                              │ Backend       │
                                              │ /srv/repos/...│
                                              │ IP restricted │
                                              │ SSH + GIT     │
                                              └───────────────┘
