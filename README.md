
# NearJob Web — Full Starter

## Local
1) `cp .env.example .env`
2) `npm install`
3) Crea tu Postgres y ajusta `DATABASE_URL` (o usa Docker)
4) `npx prisma generate && npm run prisma:push`
5) `npm run dev`

- /login → acceso por email (usa Mailhog si quieres en local)
- /discover → mapa con radio 15 km y lista

## CV privado
POST `/api/upload` con PDF (requiere sesión). El archivo va a `/uploads` si `USE_LOCAL_UPLOADS=true`, o a S3/MinIO si configuras credenciales.

## Producción
- Usa Postgres gestionado, proveedor SMTP real, y S3 para ficheros. Ajusta variables en `.env` y vuelve a `prisma migrate`.
