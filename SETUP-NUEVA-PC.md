# Setup en una PC nueva (instrucciones para Claude Code)

El proyecto viaja en un disco extraíble (exFAT/FAT, sin permisos de dueño) sin `node_modules` ni `client/dist`.
Cuando `CLAUDE.md` te mande acá, ejecutá todos los pasos de una vez, sin pedir confirmación en cada uno, y al final reportá qué quedó OK y qué no.
Si un paso falla, seguí con los que no dependan de él.

## 0. Detectar si hace falta
Si existen `node_modules/`, `client/node_modules/` y `server/node_modules/`, y `git status` funciona, el setup ya está hecho: avisá y no hagas nada más.

## 1. Ruta y letra del disco
- Tomá la ruta real del proyecto desde el directorio de trabajo actual. La letra puede no ser `N:`.
- Usá esa ruta (con `/`, por ejemplo `E:/APLICACIÓN`) en los pasos siguientes.

## 2. Requisitos
- `node -v` tiene que dar **>= 24.22.1** (lo exige `engines` en `package.json`). Si falta o es más viejo: `winget install OpenJS.NodeJS` (o pedile al usuario que lo instale) y avisá que hay que reabrir la terminal.
- `git --version`. Si falta: `winget install Git.Git`.

## 3. Git
- `git config --global --add safe.directory '<RUTA>'`. Sin esto git dice "dubious ownership" porque el disco no guarda dueños.
- `git config --global core.autocrlf` → si está vacío, ponerlo en `true` (Windows).
- Verificá `git status` y `git log --oneline -1`.
- Si `git config --global user.name` / `user.email` están vacíos, pedíselos al usuario (no los inventes).
- `git fetch origin` y compará con `origin/main`. Si el remoto está adelante, avisá y proponé `git pull` (no lo hagas si hay cambios locales sin commitear).
- Si el fetch pide login, avisá: hace falta autenticarse en GitHub en esta PC (Git Credential Manager se abre solo en el primer push/fetch, o `gh auth login` si está `gh`).

## 4. Dependencias
Desde la raíz del proyecto:
```
npm run setup
```
(= npm install en raíz, server y client). Después:
```
cd server && npx prisma generate
```
- **NO** correr `prisma db push` ni `db:seed`: la base (Neon) es la de producción y ya está al día.
- Si `npm install` falla por symlinks o permisos del disco extraíble, reintentá con `npm install --no-bin-links` en esa carpeta y avisá.

## 5. Variables de entorno
- Verificá que exista `server/.env` con: DATABASE_URL, JWT_SECRET, PORT, ADMIN_USERNAME, ADMIN_PASSWORD, ADMIN_EMAIL, RESEND_API_KEY (puede estar vacía), y las GOOGLE_* (opcionales).
- Solo listá qué claves están presentes o faltan; **nunca muestres los valores**.
- Si no existe, frená y avisá: no está en GitHub, hay que copiarlo desde el disco o la otra PC.

## 6. Verificación
- `npm run build` en la raíz (build del cliente con Vite) tiene que terminar sin errores.
- Opcional: levantar `npm run dev` en background, chequear que el server responda en `http://localhost:3001` y que Vite arranque. Después cortá solo esos procesos.

## 7. Reporte final
Un resumen corto: versión de Node, estado de git (rama, commit, si está al día con origin), dependencias OK, claves de `.env` presentes o faltantes, build OK, y cualquier cosa que el usuario tenga que hacer a mano.
Recordale que trabajar desde el USB es más lento, y que para pasar cambios entre PCs conviene commitear y hacer push.
