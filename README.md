# Proyecto DevOps — Innovatech Chile (EP3)

Aplicación de gestión de **Ventas y Despachos** contenerizada con Docker y orquestada en
**Amazon EKS (Kubernetes)**, con pipeline **CI/CD (GitHub Actions)** que despliega vía
`kubectl`, autoescalado con **HPA** y observabilidad con **Amazon CloudWatch**.

**Integrantes:** Franco Alarcón · Cristóbal Núñez · Máximo García
**Asignatura:** Introducción a Herramientas DevOps (ISY1101)

🔗 **Presentación:** https://francoabl.github.io/EV2DevOPS/presentacion/presentacion.html

---

## ¿Qué hace la aplicación?

Sistema de gestión logística con dos dominios:

- **Órdenes de compra (Ventas):** se listan las órdenes existentes.
- **Despachos:** desde una orden de compra se **genera un despacho** (fecha, patente de camión),
  y luego se puede **cerrar** el despacho o registrar intentos de entrega.

Flujo de uso: abrir la URL pública → *Consultar Órdenes de compra* → *Generar Despacho* →
*Revisar Órdenes de despacho* → *Cerrar despacho*.

## Componentes

| Servicio | Tecnología | Puerto | Ruta pública |
|----------|------------|--------|--------------|
| `front_despacho` | React + Vite + nginx | 80 | `/` |
| `back-Ventas_SpringBoot` | Spring Boot (Java 17) | 8080 | `/api-ventas/*` |
| `back-Despachos_SpringBoot` | Spring Boot (Java 17) | 8080 | `/api-despachos/*` |
| MySQL | mysql:8.0 | 3306 | interno (Service `mysql:3306`) |

## Arquitectura

![Arquitectura de despliegue en Amazon EKS](presentacion/img/diagrama-arquitectura.png)

El tráfico entra por un **ELB público** (Service tipo LoadBalancer) hacia el **frontend**, que
con nginx **enruta por path**: `/` sirve el SPA, `/api-ventas` y `/api-despachos` van a cada
backend. Ambos backends acceden a **MySQL** por el **DNS interno** de Kubernetes (`mysql:3306`).

## Estructura del repositorio

```
├── front_despacho/            # Frontend React + Vite (Dockerfile, nginx.conf)
├── back-Ventas_SpringBoot/    # Backend Ventas (Spring Boot)
├── back-Despachos_SpringBoot/ # Backend Despachos (Spring Boot)
├── k8s/                       # Manifiestos de Kubernetes (Deployments, Services, Secret, HPA)
├── eks/                       # cluster-config.yaml (eksctl) + guía de despliegue
├── infra/                     # Versión previa en ECS/CloudFormation (referencia)
├── presentacion/              # Presentación (HTML/PDF), guion y guía de demo
├── docker-compose.yml         # Entorno local (Front + Back + MySQL + gateway)
└── .github/workflows/         # Pipeline CI/CD (deploy-eks.yml)
```

## Requisitos

- **Docker** (para el entorno local)
- **AWS CLI v2**, **kubectl** y **eksctl** (para el despliegue en la nube)
- Cuenta **AWS Academy Learner Lab**

## Endpoints principales de la API

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api-ventas/api/v1/ventas` | Lista las órdenes de compra |
| `PUT` | `/api-ventas/api/v1/ventas/{id}` | Marca una orden como despachada |
| `GET` | `/api-despachos/api/v1/despachos` | Lista los despachos |
| `POST` | `/api-despachos/api/v1/despachos` | Crea un despacho |
| `PUT` | `/api-despachos/api/v1/despachos/{id}` | Actualiza/cierra un despacho |

Documentación Swagger: `/api-ventas/v3/api-docs` y `/api-despachos/v3/api-docs`.

---

## Cómo usar el proyecto

### 1) Pruebas en local (Docker Compose)

Replica la arquitectura en tu PC (un `gateway` nginx enruta como el balanceador):

```bash
docker compose up --build      # la primera vez compila los Spring Boot
```
Abre **http://localhost:8080**. Un *seeder* carga 4 órdenes de ejemplo automáticamente.
Para detener: `docker compose down` (`-v` borra también los datos).

### 2) Despliegue en AWS EKS

Guía completa paso a paso: **[`eks/README.md`](eks/README.md)**. Resumen:

1. Inicia el **Learner Lab** y crea el clúster: `eksctl create cluster -f eks/cluster-config.yaml`.
2. Instala `metrics-server` (necesario para el HPA).
3. Configura los **GitHub Secrets**: credenciales AWS + `AWS_REGION`, `EKS_CLUSTER_NAME` (`innova-eks`), `EKS_NAMESPACE` (`innova`).
4. Haz `push` a `main` → el pipeline construye, sube a ECR y aplica los manifiestos con `kubectl`.
5. Obtén la URL pública: `kubectl get svc front -n innova` (campo `EXTERNAL-IP`).

## Cómo funciona (resumen técnico)

- **Integración:** navegador → ELB → frontend (nginx) → backend (Spring Boot) → MySQL (JDBC vía DNS de K8s).
- **Contenedores:** una imagen Docker por componente, con **multi-stage build** e imágenes base **alpine** (ligeras). Entorno local con Docker Compose.
- **Registro de imágenes:** publicadas en **Amazon ECR**, etiquetadas con el **hash del commit** (trazabilidad).
- **CI/CD:** GitHub Actions — *build → push a ECR → deploy con kubectl* — automático en cada push a `main`.
- **Infraestructura:** clúster **EKS** (K8s 1.32), 2 nodos `t3.medium` multi-AZ, VPC/subredes/SG por eksctl, IAM con `LabRole`.
- **Secretos:** contraseña de BD en **Kubernetes Secret**; credenciales AWS en **GitHub Secrets** (fuera del código).
- **Autoescalado:** **HPA** al 50% de CPU (1→4 réplicas).
- **Observabilidad:** logs del pipeline en GitHub Actions + logs y métricas en **CloudWatch** (Container Insights / Logs Insights).
- **Seguridad:** imágenes slim, solo el frontend expuesto (puerto 80), backends y BD internos, Security Groups restrictivos.

## Documentación adicional

- 📊 Presentación: [`presentacion/presentacion.html`](presentacion/presentacion.html) · [PDF](presentacion/Presentacion-EP3-EKS.pdf)
- 📄 Informe técnico: [`Informe-Tecnico-EKS.docx`](Informe-Tecnico-EKS.docx)
- ☸️ Guía de despliegue EKS: [`eks/README.md`](eks/README.md)
