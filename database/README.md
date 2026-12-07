# Base de datos · MariaDB 11.4

Tablas `usuarios`, `categorias` y `esquemas`, con las 4 categorías insertadas (`schema.sql`).

Cada miembro del equipo trabaja con **su propia BD en local**, levantada con Docker. La BD del servidor no es accesible desde fuera.

## Montar la BD en local (para el equipo)

Requisito: Docker Desktop instalado y arrancado.

Desde la carpeta `database/` del repo:

```bash
cp .env.example .env        # en PowerShell: Copy-Item .env.example .env
# Editad .env y poned las contraseñas que queráis (solo son vuestras, en vuestro PC)
docker compose up -d
```

La primera vez, MariaDB crea la base de datos `litecraft_db`, el usuario de la app y ejecuta `schema.sql` solo. Los datos se guardan en `database/data/`, que está en el `.gitignore`.

### Datos de conexión

| Campo | Valor |
|---|---|
| Host | `localhost` |
| Puerto | `3307` |
| Base de datos | `litecraft_db` |
| Usuario | `litecraft_user` (o el `DB_USER` de vuestro `.env`) |
| Contraseña | La `DB_PASSWORD` de vuestro `.env` |
| URL JDBC | `jdbc:mariadb://localhost:3307/litecraft_db` |

### Conectarse con DBeaver
Nueva conexión → **MariaDB** → Host `localhost`, Port `3307`, Database `litecraft_db`, usuario y contraseña de arriba → *Test Connection* (si pide descargar el driver, aceptad).

### Comandos útiles

```bash
docker compose ps                                     # ver si está encendida
docker compose stop                                   # apagarla (los datos se mantienen)
docker exec -it litecraft_db mariadb -u root -p       # consola SQL como root
```

**Empezar de cero** (borra todos vuestros datos locales y vuelve a ejecutar `schema.sql`):

```bash
docker compose down
rm -rf data                 # en PowerShell: Remove-Item -Recurse -Force data
docker compose up -d
```

Si cambia `schema.sql` en `develop`, hay que empezar de cero para que se aplique.

---

## Servidor (Sandro)

La BD del servidor es la pila de Dockge `litecraft-db` (contenedor `litecraft_db`), con el mismo `docker-compose.yml`. Solo se usa la API desplegada en el propio servidor; el puerto de la BD no se publica a internet.

Entrar a la consola de MariaDB en el servidor:
```bash
docker exec -it litecraft_db mariadb -u root -p
```

### Cambios aplicados respecto al schema inicial (03/11/2026)
```sql
USE litecraft_db;
ALTER TABLE esquemas ADD COLUMN IF NOT EXISTS nombre_archivo VARCHAR(255) NOT NULL AFTER archivo_url;
DELETE FROM usuarios WHERE username = 'admin';   -- tenía un hash BCrypt inventado
```

### Crear el administrador
Cuando exista el endpoint de registro, registraos normal desde la app y luego:
```sql
UPDATE litecraft_db.usuarios SET rol = 'ADMIN' WHERE username = 'vuestro_usuario';
```

### Montar la BD del servidor desde cero (si algún día hace falta)
1. Copiar `docker-compose.yml` como `compose.yaml` y `schema.sql` en `/opt/stacks/litecraft-db/`, y `.env.example` como `.env` con contraseñas reales.
2. Con la carpeta `data/` vacía, **Deploy** en Dockge: MariaDB crea la BD, el usuario y ejecuta el schema solo.
