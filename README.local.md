# Entorno local con Docker

## Requisitos

- Docker Desktop con Docker Compose v2
- Al menos 6 GB de memoria disponibles para Docker (SQL Server consume la mayor parte)

## Iniciar

Desde esta carpeta (`backend`):

```powershell
Copy-Item .env.example .env
docker compose up --build
```

La primera compilación puede tardar mientras Docker descarga las imágenes y Maven/NPM resuelven dependencias.

## Direcciones locales

- Frontend Angular: http://localhost:4200
- API Spring Boot: http://localhost:8080
- SQL Server: `localhost,1434`, base `SubastaShopLocal`, usuario `sa`
- Azurite (Blob Storage): http://localhost:10000
- Mailpit (bandeja SMTP de desarrollo): http://localhost:8025

Los datos se conservan en volúmenes Docker locales y la app se conecta solo a esa base. Hibernate crea/actualiza el esquema local.

Las integraciones de Mercado Pago, Stripe, Google y Azure OpenAI usan marcadores por defecto; la IA queda deshabilitada. Para probar esos flujos configura `.env` con credenciales de sandbox/desarrollo, nunca credenciales de producción.

## Comandos útiles

```powershell
docker compose logs -f backend
docker compose logs -f frontend
docker compose ps
docker compose down
```

Para borrar también la base local, los blobs y las dependencias guardadas en volúmenes (acción irreversible):

```powershell
docker compose down --volumes
```

No ejecutes ese último comando si quieres conservar los datos locales.
