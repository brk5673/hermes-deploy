# hermes-deploy

Configuración de despliegue 24/7 para **Hermes Agent** en Docker (Oracle Cloud Always Free u otro servidor Linux).

> **Seguridad:** nunca subas `.env`, `auth.json`, `sessions/` ni `state.db` a GitHub. El `.gitignore` ya los bloquea.

## 1. Subir este repo a GitHub

Crea un repositorio **privado** en GitHub y luego ejecuta en esta carpeta:

```bash
git add .gitignore .env.example config.example.yaml docker-compose.yml README.md
git commit -m "Initial Hermes deploy config"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/hermes-deploy.git
git push -u origin main
```

Verifica antes de hacer commit con `git status` que `.env` **no** aparezca listado.

## 2. Desplegar 24/7 en Oracle Cloud Always Free (Ubuntu)

1. Crea una VM Ubuntu (recomendado: `VM.Standard.A1.Flex` ARM; alternativa: `E2.1.Micro`).
2. Instala Docker y Docker Compose en la VM.
3. Clona el repo y prepara entorno y configuración:

```bash
git clone https://github.com/TU_USUARIO/hermes-deploy.git
cd hermes-deploy
cp .env.example .env
mkdir -p ~/.hermes
cp config.example.yaml ~/.hermes/config.yaml
nano .env   # Completa GOOGLE_API_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_ALLOWED_USERS
```

4. **Antes de iniciar en el servidor, apaga el bot en tu Mac** (`docker compose down`). Telegram solo permite una instancia haciendo polling por `TELEGRAM_BOT_TOKEN`.
5. Levanta el contenedor:

```bash
docker compose up -d
docker compose logs -f
```

Gracias a `restart: unless-stopped`, el bot quedará activo 24/7 y volverá a arrancar tras reinicios del servidor.

> Nota sobre `tmpfs`: `docker-compose.yml` monta `/opt/data/runtime/provider-plugins` en `tmpfs` para evitar problemas de bloqueos `flock` en Docker Desktop para macOS (VirtioFS). En Linux funciona sin problemas y mantiene las copias temporales de plugins limpias.

## 3. Actualizar este repo desde el bot de Telegram

Para permitir que Hermes lea/edite archivos de este repo y haga `git push`:

1. Agrega el volumen del repo en `docker-compose.yml` (en el servidor):

```yaml
    volumes:
      - ~/.hermes:/opt/data
      - ./:/opt/data/workspace/hermes-deploy
```

2. Crea un **Fine-grained Personal Access Token** en GitHub limitado solo a este repo (`Contents: Read and write`) o una **SSH Deploy Key** con permiso de escritura.
3. Configura `git` dentro del contenedor (y guarda el token en `~/.hermes/.env` o usa `credential.helper store`):

```bash
docker exec hermes-gateway git config --global user.name "Tu Nombre"
docker exec hermes-gateway git config --global user.email "tu@email.com"
docker exec hermes-gateway git config --global credential.helper store
```

4. Con eso podrás pedirle por Telegram: *"en `/opt/data/workspace/hermes-deploy`, actualiza X, haz commit y push"*.
5. *(Opcional)* Para aplicar cambios de `docker-compose.yml` automáticamente sin darle al bot acceso al socket de Docker, usa un **cron** o **GitHub Actions** que haga `git pull && docker compose up -d` en el servidor.
