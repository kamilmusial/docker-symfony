# Wall of Shame app

Szybka web appka, która bierze tablicę imion z query stringa i wyświetla je w losowych miejscach oraz losowych czcionkach.

Nagłówek strony:

`WALL OF SHAME - people who ignored #TrackOfTheDay`

## Uruchomienie lokalnie

```bash
docker compose --profile prod up --build
```

App będzie dostępna pod:

- `http://localhost:8080`

## Przykładowe URL-e

- `http://localhost:8080/?names=Jan,Kasia,Marek`
- `http://localhost:8080/?names[]=Jan&names[]=Kasia&names[]=Marek`

## Deploy za Traefikiem

W `docker-compose.yml` są już dodane labele Traefika dla hosta:

- `insight.test.polavis.de`

Serwis `nginx` jest podpięty pod sieci:

- `insight_flow_net`
- `web` (external)

Port backendu ustawiony dla Traefika: `80`.
