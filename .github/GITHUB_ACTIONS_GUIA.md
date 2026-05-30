# 🚀 GitHub Actions - Guía Completa

GitHub Actions es un servicio de CI/CD (Integración Continua / Despliegue Continuo) que automatiza workflows en tu repositorio.

## 📂 Estructura

```
.github/
└── workflows/
    ├── backend-tests.yml       # Tests de integración del backend
    ├── e2e-tests.yml           # Tests E2E con Selenium
    ├── frontend-build.yml      # Build del frontend
    └── all-tests.yml           # Todos los tests en paralelo
```

---

## 🎯 ¿Qué hace cada workflow?

### 1️⃣ **backend-tests.yml**
- ✅ Ejecuta en: `push` a `main` o `develop`, y en `pull_request`
- 🧪 Prueba con Node 18.x y 20.x
- 📦 Instala dependencias
- 🧪 Ejecuta: `npm test` (tests de integración)
- ⏱️ Tiempo estimado: 2-3 minutos

### 2️⃣ **e2e-tests.yml**
- ✅ Ejecuta en: `push` a `main` o `develop`, y en `pull_request`
- 🌐 Inicia frontend (Vite) en puerto 5173
- 🚀 Inicia backend en puerto 3000
- 🧪 Ejecuta: `npm run test:e2e` con Selenium
- ⏱️ Tiempo estimado: 5-10 minutos

### 3️⃣ **frontend-build.yml**
- ✅ Ejecuta en: `push` a `main` o `develop`, y en `pull_request`
- 🧹 Ejecuta linter (ESLint)
- 🔨 Construye: `npm run build`
- 📦 Guarda artefacto de build por 7 días
- ⏱️ Tiempo estimado: 2-3 minutos

### 4️⃣ **all-tests.yml**
- ✅ Ejecuta todos los tests en paralelo
- 📅 También se ejecuta automáticamente a las 2 AM UTC diariamente
- 🎯 Resultado final: ✅ o ❌

---

## 🔄 Cómo Funciona

### Cuando haces `git push` a `main`:

```mermaid
graph LR
    A[Git Push] --> B{GitHub Actions}
    B --> C[backend-tests.yml]
    B --> D[e2e-tests.yml]
    B --> E[frontend-build.yml]
    C --> F{Todos pasan?}
    D --> F
    E --> F
    F -->|Sí| G[✅ Merge permitido]
    F -->|No| H[❌ Mostrar errores]
```

### En Pull Requests:
Los workflows se ejecutan automáticamente y muestran el estado en la PR.

---

## 📊 Ver Resultados en GitHub

1. Abre tu repositorio: https://github.com/jabv123/TiendaMiniShop
2. Haz clic en la pestaña **"Actions"**
3. Verás cada ejecución de workflow
4. Haz clic en un workflow para ver detalles

---

## 📝 Variables de Entorno

Algunos workflows usan variables:

```yaml
env:
  NODE_ENV: test
  FRONTEND_URL: http://localhost:5173
```

Si necesitas agregar más, ve a:
1. **Settings** > **Secrets and variables** > **Actions**
2. Haz clic en **New repository secret**
3. Agrega tu variable

Ejemplo:
```yaml
- name: Usar secret
  run: echo ${{ secrets.MI_SECRET }}
```

---

## ✏️ Personalizar Workflows

### Ejemplo: Ejecutar solo en `main` (no en `develop`)

En cualquier archivo `.yml`, cambia:

```yaml
on:
  push:
    branches: [ main ]  # Solo main
  pull_request:
    branches: [ main ]  # Solo main
```

### Ejemplo: Ejecutar manualmente

Agrega `workflow_dispatch` al workflow:

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:  # Permite ejecutar manualmente
```

Luego en GitHub Actions, haz clic en "Run workflow"

### Ejemplo: Ignorar ciertos cambios

```yaml
on:
  push:
    branches: [ main ]
    paths-ignore:
      - 'README.md'
      - '.gitignore'
```

---

## 🔐 Secretos y Variables Protegidas

### Agregar un API Key o Token:

1. Ve a **Settings** > **Secrets and variables** > **Actions**
2. Haz clic en **"New repository secret"**
3. Nombre: `API_KEY`
4. Valor: tu clave secreta
5. Haz clic en **"Add secret"**

### Usar en workflow:

```yaml
- name: Usar API Key
  run: npm run deploy
  env:
    API_KEY: ${{ secrets.API_KEY }}
```

---

## ⚙️ Requisitos Previos

Para que los workflows funcionen correctamente:

✅ Asegurar que `package.json` tiene estos scripts:

**Backend:**
```json
{
  "scripts": {
    "test": "mocha test/integracion/*.test.js",
    "test:e2e": "mocha test/e2e/*.test.js",
    "start": "node server.js"
  }
}
```

**Frontend:**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint ."
  }
}
```

---

## 🐛 Debugging

### Ver logs completos:

1. Ve a **Actions**
2. Haz clic en un workflow que falló
3. Haz clic en el job
4. Expande cualquier paso para ver el log

### Habilitar debug:

En tu workflow, agrega:

```yaml
jobs:
  debug:
    runs-on: ubuntu-latest
    steps:
      - run: |
          pwd
          node --version
          npm --version
```

---

## 📚 Ejemplos Útiles

### Ejemplo 1: Ejecutar comando específico

```yaml
- name: Ejecutar seed
  run: npm run seed
  working-directory: ./backend
```

### Ejemplo 2: Usar variables

```yaml
- name: Setup variables
  run: |
    echo "VERSION=1.0.0" >> $GITHUB_ENV
    echo ${{ env.VERSION }}
```

### Ejemplo 3: Ejecutar si algo falla

```yaml
- name: Notificar si falla
  if: failure()
  run: echo "❌ El workflow falló"
```

### Ejemplo 4: Saltar si algo pasa

```yaml
- name: Skip si es README
  if: "!contains(github.event.head_commit.modified, 'README.md')"
  run: npm test
```

---

## 🚀 Integración con Notificaciones

Puedes agregar notificaciones a Slack, Discord, Email, etc.

### Ejemplo: Notificar a Discord en caso de error

```yaml
- name: Notificar a Discord
  if: failure()
  uses: sarisia/actions-status-discord@v1
  with:
    webhook_url: ${{ secrets.DISCORD_WEBHOOK }}
    status: ${{ job.status }}
```

1. Crea un webhook en Discord
2. Agrega el webhook como secret: `DISCORD_WEBHOOK`
3. Usa el workflow arriba

---

## 📖 Recursos

- [Documentación GitHub Actions](https://docs.github.com/actions)
- [Marketplace de Actions](https://github.com/marketplace?type=actions)
- [Sintaxis YAML](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Eventos Webhook](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks)

---

## ✅ Próximos Pasos

1. **Haz un commit**: `git add .github/ && git commit -m "Add GitHub Actions workflows"`
2. **Haz push**: `git push origin main`
3. **Ve a Actions**: https://github.com/jabv123/TiendaMiniShop/actions
4. **Verifica que los workflows se ejecutan**
5. **Celebra** 🎉

---

¿Necesitas ayuda configurando algo específico?
