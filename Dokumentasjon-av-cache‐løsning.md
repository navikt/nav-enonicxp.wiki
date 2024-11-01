Cache-løsningen har fire lag:
- Frontend HTML cache in-memory på hver XP-frontend pod
- Frontend HTML cache i Redis
- Frontend cache for JSON-response fra XP sitecontent-service i Redis
- Backend cache i XP sitecontent-service

#### Redis HTML-cache
HTML-cachen har keys på dette formatet: `<path>:<deploy-miljø>:render:<build-id>:<dekoratør-version-id>`

F.eks: `/min-path:prod:render:1234abcd:4321bcda`

Key'en er dermed unik for hver path, miljø, app-versjon og dekoratør-versjon. HTML cachen har TTL på 24 timer. TTL resettes til 24 timer ved hver get-request til Redis.


#### Redis JSON-cache
JSON-cachen har keys på dette formatet: `<path>:<deploy-miljø>:xp-response`

Denne cachen vil derfor være persistent på tvers av app og dekoratør-versjoner. JSON-cache has TTL på 72 timer (resettes ikke).

Backend-cachen får en ny key prefix for _hvert eneste_ publiserings-event i XP, slik at denne aldri trenger å invalideres. Den er av samme grunn som regel ganske kortvarig. 

![xp-cache-response-flow](https://github.com/user-attachments/assets/a94c5888-baca-4cfa-ae8b-857010e51617)


Når et innhold publiseres eller avpubliseres i XP, invalideres cachen:
![xp-cache-invalidation](https://github.com/user-attachments/assets/53e11c0d-aee0-4b25-8eb3-1e522e285b25)