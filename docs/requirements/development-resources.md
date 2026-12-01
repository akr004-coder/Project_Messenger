# Development Resources

## Required software
- VS Code: https://code.visualstudio.com/
- Python: https://www.python.org/downloads/
- Node.js LTS: https://nodejs.org/
- Git: https://git-scm.com/
- PostgreSQL: https://www.postgresql.org/download/
- Docker Desktop: https://www.docker.com/products/docker-desktop/
- Postman: https://www.postman.com/downloads/

## Future Android development
- Android Studio: https://developer.android.com/studio
- Kotlin: https://kotlinlang.org/
- Android security / Keystore: https://developer.android.com/privacy-and-security/keystore

## Web frontend
- React: https://react.dev/
- Vite: https://vite.dev/
- TypeScript: https://www.typescriptlang.org/docs/
- Tailwind CSS: https://tailwindcss.com/docs

## Backend and data
- FastAPI: https://fastapi.tiangolo.com/
- SQLAlchemy: https://docs.sqlalchemy.org/
- Alembic: https://alembic.sqlalchemy.org/
- PostgreSQL: https://www.postgresql.org/docs/
- Redis: https://redis.io/docs/

## Security references
- Signal specifications: https://signal.org/docs/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- OWASP API Security: https://owasp.org/www-project-api-security/
- Argon2 RFC 9106: https://www.rfc-editor.org/rfc/rfc9106

## Possible deployment services (evaluate later)
- Cloudflare for DNS, CDN, and edge protection.
- Private object storage such as Cloudflare R2 or equivalent.
- A reputable VPS/cloud provider for API and workers.
- Sentry or equivalent for error monitoring, configured to avoid sensitive payloads.

## Cost approach
Develop locally first. Do not pay for production hosting until the identity, messaging, encryption, and retention designs have passed testing. Hosting jurisdiction, data protection obligations, expected user count, and budget remain to be decided.
