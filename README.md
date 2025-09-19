# GitHub Actions Workflows - Ejemplos Prácticos

Este repositorio contiene 10 ejemplos de workflows de GitHub Actions que demuestran diferentes casos de uso comunes en CI/CD.

## 📁 Estructura de Workflows

```
.github/workflows/
├── 01-nodejs-ci.yml          # CI simple para Node.js
├── 02-python-testing.yml     # Testing con MariaDB y Redis
├── 03-docker-build.yml       # Build Docker con Redis
├── 04-release-automation.yml # Automatización de releases
├── 05-code-quality.yml       # Verificación de calidad
├── 06-security-scan.yml      # Escaneo de seguridad
├── 07-scheduled-jobs.yml     # Trabajos programados
├── 08-multi-platform.yml     # Build multiplataforma
├── 09-deployment.yml         # Despliegue simple
├── 10-dependency-update.yml  # Actualización de dependencias
└── 11-conditional-steps.yml  # Pasos condicionales y outputs
```

## 🚀 Workflows Disponibles

### 1. Node.js Simple CI (`01-nodejs-ci.yml`)
**Propósito**: CI básico para aplicaciones Node.js
- **Triggers**: Push, Pull Requests, ejecución manual
- **Matrix**: Node.js 16, 18, 20
- **Features**: Creación de app simple, tests básicos, variables de entorno

### 2. Build Image Zecore Unittest (`02-python-testing.yml`)
**Propósito**: Testing Python con bases de datos
- **Triggers**: Push, Pull Requests, ejecución manual
- **Services**: MariaDB (wodby/mariadb:10.6) y Redis
- **Features**:
  - Conexión a MariaDB con utf8mb4
  - Testing con Redis
  - Timeout de 30 minutos
  - Ubuntu 24.04

### 3. Docker with Redis (`03-docker-build.yml`)
**Propósito**: Build Docker con integración Redis
- **Triggers**: Push, Pull Requests, ejecución manual
- **Services**: Redis con health checks
- **Features**:
  - Creación de Dockerfile dinámico
  - App Node.js que conecta a Redis
  - Testing del contenedor

### 4. Automated Release (`04-release-automation.yml`)
**Propósito**: Automatización de releases
- **Triggers**: Tags `v*`, ejecución manual
- **Features**: Generación de changelog, creación de releases, publicación npm

### 5. Code Quality Checks (`05-code-quality.yml`)
**Propósito**: Verificación de calidad de código
- **Triggers**: Push, Pull Requests, ejecución manual
- **Features**: ESLint, Prettier, TypeScript, SonarCloud, auditoría de dependencias

### 6. Security Scanning (`06-security-scan.yml`)
**Propósito**: Escaneo de seguridad
- **Triggers**: Push, Pull Requests, ejecución manual, programado
- **Features**: CodeQL, Trivy, Snyk, OWASP Dependency Check

### 7. Scheduled Jobs (`07-scheduled-jobs.yml`)
**Propósito**: Tareas programadas y mantenimiento
- **Triggers**: Push, Pull Requests, ejecución manual, cron diario
- **Features**: Limpieza automática, mantenimiento de BD, health checks

### 8. Multi-Platform Build (`08-multi-platform.yml`)
**Propósito**: Build en múltiples plataformas
- **Triggers**: Push, Pull Requests, ejecución manual
- **Matrix**: Ubuntu, Windows, macOS con Node.js 16, 18, 20
- **Features**: Packaging específico por plataforma, artifacts

### 9. Simple Deployment (`09-deployment.yml`)
**Propósito**: Despliegue a staging y producción
- **Triggers**: Push según rama, ejecución manual con selección de entorno
- **Environments**: Staging y Production
- **Features**:
  - Deploy a staging desde `develop`
  - Deploy a producción desde `main`
  - Health checks y notificaciones

### 10. Dependency Updates (`10-dependency-update.yml`)
**Propósito**: Actualización automática de dependencias
- **Triggers**: Ejecución manual, programado semanalmente
- **Features**: Actualización npm y Python, creación de PRs, auto-merge Dependabot

### 11. Conditional Steps Example (`11-conditional-steps.yml`)
**Propósito**: Demostrar pasos condicionales y paso de valores entre steps
- **Triggers**: Push, Pull Requests, ejecución manual con opción de forzar continuación
- **Features**:
  - Validación inicial con output que controla pasos siguientes
  - Pasos que se ejecutan solo si reciben valores específicos
  - Jobs dependientes que se ejecutan según el resultado
  - Cleanup automático en caso de fallo
  - Notificaciones basadas en el resultado del job

## 🔧 Configuración de Services

Los workflows que usan bases de datos incluyen services configurados correctamente:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    services:
      mariadb:
        image: wodby/mariadb:10.6
        env:
          MYSQL_ROOT_PASSWORD: ${{ secrets.MYSQL_ROOT_PASSWORD }}
          MYSQL_CLIENT_DEFAULT_CHARACTER_SET: utf8mb4
          MYSQL_COLLATION_SERVER: utf8mb4_unicode_ci
        ports:
          - 3306:3306
        options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3
      redis:
        image: redis
        ports:
          - 6379:6379
        options: --health-cmd="redis-cli ping" --health-interval=10s --health-timeout=5s --health-retries=3
```

## 🔐 Secrets Requeridos

### Para workflows básicos:
```bash
GITHUB_TOKEN          # Automáticamente disponible
```

### Para workflow 02 (Python Testing):
```bash
MYSQL_ROOT_PASSWORD   # Password para MariaDB
```

### Para release y deployment:
```bash
NPM_TOKEN            # Token para npm publishing
SLACK_WEBHOOK_URL    # Webhook para notificaciones
STAGING_SSH_KEY      # Clave SSH para staging
PRODUCTION_SSH_KEY   # Clave SSH para producción
```

### Para code quality y security:
```bash
SONAR_TOKEN          # Token de SonarCloud
CC_TEST_REPORTER_ID  # ID de Code Climate
SNYK_TOKEN          # Token de Snyk
```

## 🎯 Características Principales

### Triggers Estándar
Todos los workflows incluyen:
- `push` a branches `main` y `develop`
- `pull_request` hacia `main`
- `workflow_dispatch` para ejecución manual

### Services Integration
- **MariaDB**: Configurado con charset utf8mb4
- **Redis**: Con health checks automáticos
- **Health Checks**: Verificación automática de servicios

### Matrix Strategies
- **Node.js**: Versiones 16, 18, 20
- **Python**: Versión 3.10
- **Platforms**: Ubuntu, Windows, macOS

### Environment Protection
- **Staging**: Deploy automático desde `develop`
- **Production**: Deploy desde `main` con protecciones

### Conditional Execution (Workflow 11)
Ejemplo de cómo controlar la ejecución de pasos basándose en outputs:

```yaml
- name: Initial validation
  id: validation
  run: |
    echo "validation_result=true" >> $GITHUB_OUTPUT

- name: Process data (only if validation passed)
  if: steps.validation.outputs.validation_result == 'true'
  run: |
    echo "Processing data..."
```

**Características**:
- **Step outputs**: Pasar valores entre pasos usando `$GITHUB_OUTPUT`
- **Conditional steps**: Usar `if:` para ejecutar pasos condicionalmente
- **Job dependencies**: Jobs que dependen del resultado de otros jobs
- **Failure handling**: Pasos que se ejecutan solo en caso de fallo

## 📝 Uso Rápido

1. **Clonar el repositorio**
2. **Configurar secrets** en Settings > Secrets and variables > Actions
3. **Personalizar workflows** según tus necesidades
4. **Ejecutar manualmente** usando `workflow_dispatch`

## 🛠️ Personalización

### Variables de entorno comunes:
```yaml
env:
  NODE_VERSION: "18"
  APP_VERSION: "1.0.0"
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

### Modificar triggers:
```yaml
on:
  push:
    branches: [main, develop, feature/*]
  schedule:
    - cron: '0 2 * * *'  # Diario a las 2 AM
```

## 📚 Recursos

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Using Services](https://docs.github.com/en/actions/using-containerized-services)