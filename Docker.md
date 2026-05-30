# Inleiding tot docker
Docker is een platform waarmee je apps kunt laten runnen in containers, zo een container bevat alles wat een app nodig heeft om te kunnen runnen zoals code, libraries etc. Hierdoor kan een app overal hetzelefde runnen ongeacht het systeem of besturingssysteem.
## Waarom Docker gebruiken?
- Elke container heeft zijn eigen omgeving.
- Containers starten vrij snel, sneller dan VM's.
- Portabiliteit: Draait op Windows, macOS, Linux, servers, cloud enz.
## Historische Context
Voor docker gebruikten developers vooral virtueele machines zoals VMware of VirtialBox. VM's waren vaak zwaar en traag. Docker introduceerde in 2013 lichte containers gebaseerd op Linux namespaces en cgroups. Dit was zo een ophef voor developers in qua werk en tot de dag van vandaag is Docker nog steeds de standaard voor moderne softwereontwikkeling (DevOps, CI/CD en cloud‑deployments). 
## Instalatie-instructies
- Download de officieele docker app voor jouw passende OS via deze link: https://www.docker.com/products/docker-desktop
1. Kies Windows, Linux of macOS
2. Download het installatie bestand
3. Zorg dat WSL2 actief is op Windows (docker vraagt dit automatisch)
<img width="3500" height="450" alt="Schermafbeelding 2026-05-28 204942" src="https://github.com/user-attachments/assets/a48366fb-00f0-4be6-9815-29f3e7ff6f3e" style="margin: 20px 0;" />

## Installeer Docker

### 1. Slaag het bestand op
### 2. Na opslaan dubbelklik op het net geinstalleerde bestand en wacht tot het opent.
### 3. Controlleer of de WSL2 integratie aanstaat(Windows), als dat zo is klikt u op ok.
### 4. LET OP! Na de installatie kan het zijn dat u uw pc opnieuw zal moeten opstarten.
<img width="532" height="381" alt="Schermafbeelding 2026-05-28 205302" src="https://github.com/user-attachments/assets/cf992a44-2aa0-4b6a-89d8-6034fab8ecdc" />

## Docker openen
### 1. Na het opnieuw opstarten van uw pc moet u de voorwaarden accepteren
<img width="1134" height="680" alt="Schermafbeelding 2026-05-28 210228" src="https://github.com/user-attachments/assets/f3fb005d-7e92-4ade-aaba-1bbd62d2cef6" />


### 2. Achteraf zal u op een inlog pagina komen waar je kan inloggen of aanmelden

<img width="3500" height="420" alt="Schermafbeelding 2026-05-28 211237" src="https://github.com/user-attachments/assets/afa0d0a1-f297-4410-a0fa-9d16f2499dc4" />

### 3. Eenmaal dat je bent ingelogt krijgt u het volgende en is docker ready!

<img width="1362" height="768" alt="image" src="https://github.com/user-attachments/assets/901e9ccd-af50-4c22-a638-c0da88a208cc" />

## Basis commando's
### Docker ps
- Toont welke containers er allemaal actief zijn.
<img width="815" height="212" alt="Schermafbeelding 2026-05-28 215536" src="https://github.com/user-attachments/assets/f4ed600f-01a8-49a4-a3e2-5c28c33eb5d9" />


### Docker stop
- Stopt een container
- Ik heb nu geen container aangemaakt maar het commando is dan als volgt: Docker stop mycontainer
<img width="500" height="166" alt="image" src="https://github.com/user-attachments/assets/c9f379a0-8340-45be-a04c-14f5b38d68d1" />

## Docker rm
- Verwijdert een container
- Ik heb nu geen container aangemaakt maar het commando is dan als volgt: Docker rm mycontainer
<img width="485" height="181" alt="image" src="https://github.com/user-attachments/assets/63f10ffb-4827-433b-82a9-9ca9d7636a92" />

# DockerFile
Een dockerfile is een tekstbestand dat uitlegt hoe een docker image word gebouwt.
Het bevat FROM,COPY,RUN enz.
<img width="656" height="587" alt="image" src="https://github.com/user-attachments/assets/fe9bdecc-2def-49db-bb31-3485acdf4490" />

## #1_FROM: start met een lichtgewicht Node‑image

## #2_WORKDIR: alle volgende commando’s gebeuren in /app

## #3_COPY: kopieert bestanden naar de container

## #4_RUN: voert commando’s uit tijdens build

## #5_EXPOSE: documenteert welke poort gebruikt wordt

## #6_CMD: start de applicatie wanneer de container draait

# Docker Compose
## Wat is docker compose
Met Docker Compose start je met één enkel commando meerdere containers tegelijkertijd op, beheer je ze en stop je ze. Niet meer elke container afzonderlijk configureren met losse docker run‑commandos, maar in één YAML‑bestand beschrijven hoe jouw complete app omgeving eruitziet.

# Waarom Docker Compose?
- één commando start alle services
- Je definieert netwerken, volumes en environment variabelen
- Het is perfect voor development en testen.
- Het is minder gevoelig dan docker run commandos

<img width="655" height="585" alt="image" src="https://github.com/user-attachments/assets/ecfc8888-5d0a-4626-ba02-5a6583938ba2" />

## Web-service
- Bouwt een image via een Dockerfile
- Draait op poort 1070
- Wacht tot wanneer de database klaar is
## db Service
- Gebruikt een officieele MYSQL image
- Maakt database en wachtwoord aan in dit geval: geheimpassword
- Gaat databewaren in volume
## Volume dbdata 
- Zorgt ervoor dat mijn MySQL data blijft bestaan