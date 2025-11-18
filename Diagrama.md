# Zerbitzuen Arkitektura (PlantUML)

Hurrengo diagrama erakusten du zerbitzari nagusia, zerbitzuak eta erabiltzaileak, kolore eta rol desberdinekin.

```plantuml
@startuml
skinparam backgroundColor #F0F0F0
skinparam node {
  BackgroundColor<<SSH>> LightBlue
  BackgroundColor<<FTP>> LightGreen
  BackgroundColor<<Apache>> LightYellow
  BorderColor Black
}

node "Internet" as Internet

node "Zerbitzari Nagusia\n192.168.201.X" as Server {
    node "SSH (Port 2222)" <<SSH>> as SSH
    node "FTP (Port 21/990)" <<FTP>> as FTP
    node "Apache (Port 80/443)" <<Apache>> as Apache
}

database "Frontend\n/srv/repos/equipamientos/ftp_frontend" as Frontend
database "Backend\n/srv/repos/equipamientos/backend" as Backend

actor "backuser\n(SSH+GIT)" as Backuser
actor "adminuser\n(SSH+GIT+Admin)" as Adminuser
actor "frontuser\n(FTP)" as Frontuser
actor "Anonimo\n(FTP)" as Anonymous

Internet --> SSH : SSH konektaketa
Internet --> FTP : FTPS konektaketa
Internet --> Apache : HTTPS konektaketa

Backuser --> SSH
Adminuser --> SSH

Frontuser --> FTP
Anonymous --> FTP

Apache --> Frontend
Apache --> Backend

@enduml
