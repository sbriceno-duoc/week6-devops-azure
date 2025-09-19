# Week 6 DevOps - Azure Container Registry Demo

**Autor**: Sebastian Briceño  
**Curso**: DevOps - DUOC UC  
**Experiencia**: Semana 6 - Azure Container Registry y Orquestación  

## 📋 Descripción

Aplicación demo desarrollada con Node.js y Express para demostrar:
- Contenerización con Docker
- Publicación en Azure Container Registry (ACR)
- Orquestación con Docker Compose
- Despliegue en Azure Virtual Machine
- CI/CD con Azure DevOps (opcional)

## 🏗️ Arquitectura

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Desarrollador │────│   GitHub Repo   │────│  Azure DevOps   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                        │
                                │                        ▼
                                │               ┌─────────────────┐
                                │               │   Azure ACR     │
                                │               └─────────────────┘
                                │                        │
                                ▼                        │
                       ┌─────────────────┐              │
                       │   Local Build   │              │
                       └─────────────────┘              │
                                │                        │
                                └────────────────────────┘
                                         │
                                         ▼
                                ┌─────────────────┐
                                │   Azure VM      │
                                │   (Docker Host) │
                                └─────────────────┘
```

## 🚀 Ejecución Local

### Prerrequisitos
- Node.js 18+
- Docker Desktop
- Azure CLI

### Instalación
```bash
# Clonar repositorio
git clone <repo-url>
cd Azure

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm start
```

### Acceder a la aplicación
- **Aplicación**: http://localhost:3000
- **Health Check**: http://localhost:3000/health
- **Info Sistema**: http://localhost:3000/info

## 🐳 Contenerización

### Construir imagen Docker
```bash
docker build -t week6-demo:1.0 .
```

### Ejecutar contenedor
```bash
docker run -d -p 3000:3000 --name week6-app week6-demo:1.0
```

### Usar Docker Compose
```bash
docker compose up -d
```

## ☁️ Despliegue en Azure

### 1. Preparar ACR
```bash
# Login a Azure
az login

# Login a ACR
az acr login --name week6acr2025
```

### 2. Construir y subir imagen
```bash
# Etiquetar para ACR
docker tag week6-demo:1.0 week6acr2025.azurecr.io/demo/week6-app:1.0

# Subir a ACR
docker push week6acr2025.azurecr.io/demo/week6-app:1.0
```

### 3. Verificar en ACR
```bash
az acr repository list --name week6acr2025 --output table
az acr repository show-tags --name week6acr2025 --repository demo/week6-app
```

### 4. Desplegar en VM
```bash
# En la VM de Azure
docker pull week6acr2025.azurecr.io/demo/week6-app:1.0
docker run -d -p 80:3000 week6acr2025.azurecr.io/demo/week6-app:1.0
```

## 📊 Endpoints de la API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/` | Información principal de la aplicación |
| GET | `/health` | Estado de salud del servicio |
| GET | `/info` | Información técnica del sistema |

## 🛠️ Tecnologías Utilizadas

- **Backend**: Node.js + Express
- **Contenerización**: Docker + Docker Compose
- **Cloud**: Microsoft Azure (VM + ACR)
- **Proxy**: Nginx
- **Cache**: Redis (opcional)
- **CI/CD**: Azure DevOps
- **Control de Versiones**: Git + GitHub

## 📝 Estructura del Proyecto

```
Azure/
├── server.js              # Aplicación principal Express
├── package.json            # Dependencias Node.js
├── Dockerfile             # Configuración del contenedor
├── docker-compose.yml     # Orquestación de servicios
├── healthcheck.js         # Script de health check
├── .dockerignore          # Archivos excluidos del build
├── nginx/
│   ├── nginx.conf         # Configuración proxy
│   └── html/
│       └── 404.html       # Página de error personalizada
└── README.md              # Este archivo
```

## 🎯 Objetivos Cumplidos

- ✅ Crear aplicación web contenerizada
- ✅ Configurar Azure Container Registry
- ✅ Subir imagen a ACR
- ✅ Desplegar en Azure VM
- ✅ Configurar proxy con Nginx
- ✅ Implementar health checks
- ✅ Documentar proceso completo

## 📚 Referencias

- [Azure Container Registry Documentation](https://docs.microsoft.com/en-us/azure/container-registry/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Express.js Guide](https://expressjs.com/en/guide/routing.html)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

---

**Desarrollado para**: Experiencia de Aprendizaje Week 6 - DevOps  
**Institución**: DUOC UC  
**Fecha**: Septiembre 2025
