# Inleiding Mongodb
Mongodb is een NoSQL document database die data opslaat in JSON-achtige bestanden. In vergelijing met mySQL werkt Mongodb zonder vaste tabellen of kolommen, hierdoor kan je sneller en flexibeler data opslaan, aanpassen en uitbereiden.

## MongoDB is ontworpen voor moderne applicaties die
- Grote hoeveelheden data verwerken
- Snel moeten kunnen schalen
- Variabele of ongestructureerde data gebruiken

## Voordelen van MongoDB
- **Flexibele datastructuur**
- **Schaalbaarheid**:

1. Sharding = horizontaal schalen over meerdere servers

2. Replica sets = automatische failover en hoge beschikbaarheid

- **MongoDB is geoptimaliseerd voor**:
1. snelle reads
2. snelle writes
3. grote datasets
4. real‑time data

- **Makkelijk te gebruiken**
1. databases beheren
2. documenten bekijken
3. collecties aanmaken

## Installatie
Ik toon deze installatie instructies aan de hand van een video
https://youtu.be/tfn_TjBC68c

## Basisbeheersacties
MongoDB draait in een docker container, dus het beheer gebeurt via makkelijke Docker en MongoDb commando's. Hieronder staan een paar handige commando's die je nodig hebt om MongoDB te beheren tijdens development.
### Acties
- **Containerstatus controleren** : docker ps
- **Logs bekijken** : docker logs {container-naam}
- **Container stoppen / starten / herstarten** : 
1. docker stop {container-naam}
2. docker start {container-naam}
3. docker restart {container-naam}
- **MongoDB shell openen** : docker exec -it {container-naam} mongosh -u {username} -p {password}
- **Back‑up maken** : docker exec {container-naam} mongodump --out /data/db/backup
- **Back‑up terugzetten** : docker exec {container-naam} mongorestore /data/db/backup