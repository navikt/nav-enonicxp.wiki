Cache-løsningen har fire lag:
- Frontend HTML cache in-memory på hver XP-frontend pod
- Frontend HTML cache i Redis
- Frontend cache for JSON-response fra XP sitecontent-service i Redis
- Backend cache i XP sitecontent-service

![xp-cache-response-flow](https://github.com/user-attachments/assets/fb250466-5435-46de-8558-5c5746876005)

Når et innhold publiseres eller avpubliseres i XP, invalideres cachen:
![xp-cache-invalidation](https://github.com/user-attachments/assets/53e11c0d-aee0-4b25-8eb3-1e522e285b25)
