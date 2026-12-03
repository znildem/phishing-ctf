# Phishing Infrastructure Investigation CTF

An OSINT and network security CTF. Participants investigate a
look-alike domain used against the fictional company Quillmarsh Logistics.

All domains use the reserved `.test` TLD, and the lab runs on an
internal Docker network.

## Requirements
- Docker Desktop (with Docker Compose)

## Start the lab
~~~
cd infra
docker compose up -d --build
docker exec -it qm-analyst bash
~~~
The challenge files are in `~/challenge`. Start with `BRIEF.md`.

## Stop the lab
~~~
cd infra
docker compose down
~~~

## Repository layout
- `challenge/` - files given to participants
- `infra/` - Docker lab (analyst workstation and target server)
- `solution/` - answer key (a reference solution)
- `docs/` - supporting material
