# Ropa Hub System - Infraestructura como Código

Sistema completo de gestión de inventario de ropa con despliegue automatizado en Kubernetes desde cero.

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│                    AWS Cloud                             │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │              VPC (10.0.0.0/16)                    │  │
│  │                                                    │  │
│  │  ┌──────────────┐      ┌──────────────┐         │  │
│  │  │ Public Subnet│      │ Private Subnet│         │  │
│  │  │              │      │              │         │  │
│  │  │ ┌──────────┐│      │ ┌──────────┐ │         │  │
│  │  │ │K8s Master││      │ │   RDS    │ │         │  │
│  │  │ │          ││      │ │ PostgreSQL│ │         │  │
│  │  │ └──────────┘│      │ └──────────┘ │         │  │
│  │  │              │      │              │         │  │
│  │  │ ┌──────────┐│      │              │         │  │
│  │  │ │K8s Worker││      │              │         │  │
│  │  │ │          ││      │              │         │  │
│  │  │ └──────────┘│      │              │         │  │
│  │  └──────────────┘      └──────────────┘         │  │
│  └──────────────────────────────────────────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │          Kubernetes Cluster (kubeadm)            │  │
│  │                                                    │  │
│  │  ┌──────────────┐      ┌──────────────┐         │  │
│  │  │   Backend    │      │   Frontend    │         │  │
│  │  │  (Express)   │      │   (React)     │         │  │
│  │  └──────────────┘      └──────────────┘         │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────────────┐   │  │
│  │  │        Prometheus + Grafana              │   │  │
│  │  └──────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 📦 Stack Tecnológico

| Componente | Tecnología | Propósito |
|-----------|-----------|-----------|
| **Infraestructura** | Pulumi (TypeScript) | Definir y desplegar toda la infraestructura |
| **Orquestador** | Kubernetes (kubeadm) | Cluster Kubernetes desde cero |
| **Despliegue** | Helm | Gestión de aplicaciones |
| **Monitoreo** | Prometheus + Grafana | Métricas y alertas |
| **CI/CD** | GitHub Actions | Automatización de despliegue |
| **Base de Datos** | RDS PostgreSQL | Persistencia de datos |
| **Backend** | Express.js + Sequelize | API REST |
| **Frontend** | React + Vite | Interfaz de usuario |

## 📁 Estructura del Proyecto

```
ropa-hub-sys/
├── backend/                 # Backend Express.js
│   ├── src/
│   ├── models/
│   ├── routes/
│   └── Dockerfile
├── frontend/               # Frontend React
│   ├── src/
│   └── Dockerfile
├── charts/                 # Helm Charts
│   ├── backend/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   └── frontend/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
├── infra/                  # Infraestructura como Código
│   └── pulumi/
│       ├── index.ts        # Definición de infraestructura
│       ├── package.json
│       ├── stacks/         # Configuración por ambiente
│       └── scripts/       # Scripts auxiliares
├── prometheus/            # Configuración de Prometheus
│   └── values-kube-prometheus-stack.yaml
└── .github/
    └── workflows/
        └── ci-cd.yaml     # Pipeline de CI/CD
```

## 🚀 Inicio Rápido

### Opción 1: Probar Localmente Primero (Recomendado)

Antes de desplegar en AWS, prueba en Kubernetes local:

1. **Sigue la [Guía de Prueba Local](GUIA_PRUEBA_LOCAL.md)** para configurar Minikube o Kind
2. Construye imágenes y despliega localmente
3. Verifica que todo funcione correctamente

### Opción 2: Despliegue en AWS

**Prerrequisitos:**

1. **AWS CLI** configurado
2. **Pulumi CLI** instalado: `npm install -g @pulumi/pulumi`
3. **Clave SSH** generada
4. **Token de Pulumi** (crear en https://app.pulumi.com)
5. **Cuenta de Docker Hub** y token configurado

**Despliegue:**

Sigue la [Guía de Prueba](GUIA_PRUEBA.md) para un despliegue paso a paso.

**Resumen rápido:**

```bash
# 1. Configurar infraestructura
cd infra/pulumi
pnpm install
npx pulumi stack init dev
npx pulumi config set aws:region us-east-1
npx pulumi config set --secret ropa-hub-sys:dbPassword "tu-password"
npx pulumi config set ropa-hub-sys:sshPublicKey "$(cat ~/.ssh/k8s-key.pub)"

# 2. Desplegar
npx pulumi up

# 3. Obtener kubeconfig
./scripts/get-kubeconfig.sh ~/.ssh/k8s-key
export KUBECONFIG=$(pwd)/kubeconfig

# 4. Unir workers
./scripts/join-workers.sh ~/.ssh/k8s-key

# 5. Desplegar aplicaciones
cd ../..
export DB_HOST=$(cd infra/pulumi && npx pulumi stack output dbHost)
# ... (ver GUIA_PRUEBA.md para más detalles)
```

## 🔧 Configuración

### Variables de Entorno del Backend

El backend espera estas variables:

- `DB_HOST`: Host de PostgreSQL
- `DB_PORT`: Puerto (default: 5432)
- `DB_NAME`: Nombre de la base de datos
- `DB_USER`: Usuario
- `DB_PASSWORD`: Contraseña
- `PORT`: Puerto del servidor (default: 3000)
- `FRONTEND_URL`: URL del frontend para CORS

### Configuración de Pulumi

Variables configurables en `infra/pulumi/stacks/`:

- `masterInstanceType`: Tipo de instancia para master (default: t3.medium)
- `workerInstanceType`: Tipo de instancia para workers (default: t3.medium)
- `workerCount`: Número de workers (default: 2)
- `dbInstanceClass`: Clase de instancia RDS (default: db.t3.micro)
- `kubernetesVersion`: Versión de Kubernetes (default: 1.29.0)

## 🔄 CI/CD

El pipeline de GitHub Actions automatiza:

1. **Build**: Construye imágenes Docker
2. **Test**: Ejecuta tests (si existen)
3. **Push**: Publica imágenes en GHCR
4. **Infraestructura**: Despliega con Pulumi
5. **Aplicaciones**: Despliega con Helm

### Secrets Requeridos en GitHub

- `AWS_ROLE_ARN`: ARN del rol IAM para GitHub Actions
- `AWS_REGION`: Región de AWS
- `PULUMI_ACCESS_TOKEN`: Token de Pulumi
- `DB_PASSWORD`: Password de la base de datos
- `SSH_PUBLIC_KEY`: Clave pública SSH
- `SSH_PRIVATE_KEY`: Clave privada SSH
- `DOCKERHUB_USERNAME`: Usuario de Docker Hub
- `DOCKERHUB_TOKEN`: Token de acceso de Docker Hub
- `FRONTEND_URL`: URL del frontend (opcional)

**Nota**: Para obtener el token de Docker Hub:
1. Ve a https://hub.docker.com/settings/security
2. Crea un nuevo "Access Token"
3. Copia el token y guárdalo como secret en GitHub

## 📊 Monitoreo

Prometheus y Grafana se instalan automáticamente:

```bash
# Acceder a Grafana
kubectl -n monitoring port-forward svc/monitoring-grafana 3001:80
# Abre http://localhost:3001
# Usuario: admin
# Password: admin (cambiar en prometheus/values-kube-prometheus-stack.yaml)
```

## 🔍 Troubleshooting

### Master no está listo

```bash
MASTER_IP=$(cd infra/pulumi && npx pulumi stack output masterPublicIp)
ssh -i ~/.ssh/k8s-key ubuntu@$MASTER_IP
sudo systemctl status kubelet
sudo journalctl -u kubelet -f
```

### Workers no se unen

Verifica que el master esté listo, luego ejecuta el script de join nuevamente.

### Pods no inician

```bash
kubectl get events -n app --sort-by='.lastTimestamp'
kubectl describe pod <pod-name> -n app
```

## 📚 Documentación

- [Guía de Prueba Local](GUIA_PRUEBA_LOCAL.md) - **Empieza aquí**: Probar en Kubernetes local
- [Guía de Prueba AWS](GUIA_PRUEBA.md) - Despliegue en AWS
- [README de Infraestructura](infra/pulumi/README.md) - Documentación de Pulumi
- [README Backend](backend/README.md) - Documentación del backend
- [README Frontend](frontend/README.md) - Documentación del frontend

## 🧹 Limpieza

```bash
cd infra/pulumi
npx pulumi destroy
```

**⚠️ Advertencia**: Esto eliminará toda la infraestructura.

## 📝 Notas

- **Costos**: Las instancias EC2 y RDS generan costos. Destruye cuando no uses.
- **Seguridad**: Cambia passwords y configura security groups apropiadamente.
- **Producción**: Considera alta disponibilidad, backups, y seguridad mejorada.

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.

# almacenRopa
