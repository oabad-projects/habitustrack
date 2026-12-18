# Habitustrack

Una aplicación para registrar hábitos y consultar el progreso semanal. Puedes marcar una tarea como hecha o anotar una cantidad, por ejemplo, los minutos que has leído cada día.

## Primer recorrido

1. Crea una cuenta y añade un hábito desde **Hábitos**.
2. Elige si quieres registrarlo todos los días o solo algunos días de la semana.
3. En **Hoy**, marca la actividad o introduce la cantidad.
4. Consulta el calendario y el progreso semanal para ver los días que has cumplido el objetivo.

![Progreso semanal de un hábito de lectura con datos de prueba](docs/progreso.png)

## Desarrollo local

El proyecto utiliza Next.js 16, TypeScript, Tailwind CSS, Prisma y PostgreSQL. Necesitas Node.js 24, npm 11 y PostgreSQL 16. Para la base de datos de ejemplo puedes usar Docker Compose.

```bash
git clone https://github.com/oabad-projects/habitustrack.git
cd habitustrack
npm ci
```

Crea un archivo `.env` privado en la raíz del proyecto. Si usas la base de datos local de Compose, puedes generar el archivo con estos comandos en una terminal con OpenSSL.

```bash
(
  set -eC
  umask 077
  secret=$(openssl rand -hex 32)
  printf '%s\n' 'DATABASE_URL="postgresql://postgres:postgres@localhost:5432/habits_app?schema=public"' "AUTH_SECRET=$secret" 'APP_URL="http://localhost:3000"' > .env
)
```

Si ya tienes un archivo `.env`, revisa sus valores antes de continuar. Usa una base de datos vacía de desarrollo. El servicio local de ejemplo publica el puerto 5432 y utiliza valores de prueba.

```bash
docker compose up -d db
docker compose exec db pg_isready -U postgres
```

Cuando PostgreSQL acepte conexiones, genera el cliente y sincroniza el esquema local.

```bash
npm run prisma:generate
npm run prisma:push
npm run dev
```

Abre [la aplicación](http://localhost:3000). Para detenerla, pulsa Ctrl+C y ejecuta `docker compose stop db`.

## Estructura

| Directorio | Contenido |
|---|---|
| `src/app/` | Páginas, rutas e interfaces por idioma |
| `src/components/` | Formularios, navegación y registro de hábitos |
| `src/actions/` | Acciones de autenticación y gestión de hábitos |
| `src/lib/` | Sesiones, fechas, traducciones y acceso a datos |
| `prisma/` | Esquema de datos y migraciones |

## Contenedor de la aplicación

Para construir la imagen en local, ejecuta `docker build -t habitustrack .`. La compilación utiliza valores temporales para validar la configuración. Al iniciar el contenedor proporciona tus propias variables `DATABASE_URL`, `AUTH_SECRET` y `APP_URL`.

El contenedor ejecuta `prisma generate` y `prisma db push` antes de iniciar Next.js. Revisa los cambios de esquema antes de conectarlo a una base de datos existente. Desde un contenedor, el servicio PostgreSQL de Compose está en `db`, no en `localhost`.

Para un despliegue utiliza una base de datos independiente, un secreto de sesión exclusivo de ese entorno y una URL HTTPS en `APP_URL`. Las cookies de sesión en producción requieren una conexión segura.
