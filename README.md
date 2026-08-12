**🇲🇽 Español** | [🇬🇧 English](#-gke-autopilot-deployment--observability)

# ☸️ Implementación y Observabilidad en GKE Autopilot

Documentación técnica de un laboratorio práctico de despliegue de una carga de trabajo en producción sobre **GKE Autopilot**, con inspección profunda de observabilidad a nivel de Deployment y de Pod individual.

---

## 📌 Resumen Ejecutivo

En este laboratorio práctico se creó un clúster administrado mediante **GKE Autopilot**, se desplegó una carga de trabajo en producción basada en el servidor web Nginx, y se realizaron inspecciones profundas de observabilidad a nivel de Deployment y de Pod individual mediante manifiestos YAML, logs y eventos.

| Detalle | Valor |
|---|---|
| Proveedor de nube | Google Cloud Platform (GCP) |
| Servicio | Google Kubernetes Engine (GKE Autopilot) |
| Región | `northamerica-south1` (Querétaro, México) |

---

## 🎯 Objetivos Alcanzados

- **Aprovisionamiento de infraestructura:** creación de un clúster de Kubernetes completamente administrado por Google en la región de México.
- **Despliegue de aplicaciones:** creación de un Deployment con 3 réplicas de contenedores `nginx:latest`.
- **Análisis de observabilidad:** inspección del estado del clúster, eventos de inicialización, logs de contenedor y manifiestos declarativos en YAML.

---

## 📋 Desglose de Tareas Realizadas

### Tarea 1 — Creación del Clúster de GKE Autopilot

| Parámetro | Valor |
|---|---|
| Clúster | `cluster-1-cluster` (GKE Autopilot) |
| Ubicación | `northamerica-south1` (Querétaro, México) |

**Resultado:** Google Cloud aprovisionó el Control Plane y la infraestructura subyacente sin necesidad de gestionar máquinas virtuales de forma manual.

---

### Tarea 2 — Despliegue de la Carga de Trabajo (`nginx-1`)

| Parámetro | Valor |
|---|---|
| Nombre de la carga de trabajo | `nginx-1` |
| Imagen utilizada | `nginx:latest` |
| Réplicas iniciales | 3 Pods en estado `Running` / `Ready` |
| Ajuste automático de recursos | GKE Autopilot asignó automáticamente `500m` CPU y `2Gi` RAM por Pod para garantizar la disponibilidad |

---

### Tarea 3 — Inspección Técnica y Observabilidad

**Manifiesto YAML (Deployment):**
- Verificación de la estrategia `RollingUpdate` (25% máximo de indisponibilidad) para actualizaciones sin tiempo de inactividad.

**Seguridad (SecurityContext):**

Confirmación de políticas de endurecimiento por defecto en Autopilot:
- Eliminación de capacidades de red peligrosas (`drop: - NET_RAW`).
- Aplicación del perfil Seccomp predeterminado (`seccompProfile: RuntimeDefault`).

**Inspección de Pod individual (`nginx-1-6cf7976684-gvnr5`):**

| Parámetro | Valor |
|---|---|
| IP privada del Pod | `10.46.0.133` |
| IP del nodo host | `10.224.0.7` |
| Optimizaciones | Uso de **Image Streaming** de GCP para acelerar el tiempo de arranque |

---

## 🎓 Conceptos Aprendidos

- Aprovisionamiento de clústeres Kubernetes sin gestión manual de nodos (modelo serverless de GKE Autopilot)
- Estrategias de despliegue sin downtime mediante `RollingUpdate`
- Políticas de seguridad aplicadas por defecto a nivel de Pod (SecurityContext, Seccomp)
- Observabilidad a múltiples niveles: clúster, Deployment y Pod individual
- Optimización de arranque de contenedores mediante Image Streaming

---

## 📌 Notas

Este laboratorio forma parte de mi preparación continua para la certificación **Google Associate Cloud Engineer (ACE)**, con enfoque práctico en Kubernetes administrado y observabilidad en GCP.

---
---

[⬆ Español version above](#️-implementación-y-observabilidad-en-gke-autopilot)

# ☸️ GKE Autopilot Deployment & Observability

Technical documentation of a hands-on lab deploying a production-ready workload on **GKE Autopilot**, with deep observability inspection at both the Deployment and individual Pod levels.

---

## 📌 Executive Summary

In this hands-on lab, a managed cluster was created using **GKE Autopilot**, a production-ready workload based on the Nginx web server was deployed, and deep observability inspections were conducted at both the Deployment and individual Pod levels using YAML manifests, logs, and events.

| Detail | Value |
|---|---|
| Cloud provider | Google Cloud Platform (GCP) |
| Service | Google Kubernetes Engine (GKE Autopilot) |
| Region | `northamerica-south1` (Querétaro, Mexico) |

---

## 🎯 Objectives Achieved

- **Infrastructure provisioning:** created a fully Google-managed Kubernetes cluster in the Mexico region.
- **Application deployment:** deployed a workload (Deployment) running 3 replicas of the `nginx:latest` container.
- **Observability analysis:** inspected cluster health, initialization events, container logs, and declarative YAML manifests.

---

## 📋 Task Breakdown

### Task 1 — GKE Autopilot Cluster Creation

| Parameter | Value |
|---|---|
| Cluster name | `cluster-1-cluster` (GKE Autopilot) |
| Location | `northamerica-south1` (Querétaro, Mexico) |

**Result:** Google Cloud provisioned the Control Plane and underlying infrastructure automatically, without manual virtual machine management.

---

### Task 2 — Workload Deployment (`nginx-1`)

| Parameter | Value |
|---|---|
| Workload name | `nginx-1` |
| Container image | `nginx:latest` |
| Replicas | 3 Pods in `Running` / `Ready` status |
| Resource management | GKE Autopilot automatically calculated and allocated `500m` CPU and `2Gi` RAM per Pod to ensure reliability |

---

### Task 3 — Technical Inspection & Observability

**YAML Manifest (Deployment):**
- Verified the `RollingUpdate` strategy (25% max surge/unavailable) for zero-downtime updates.

**Security Controls (SecurityContext):**

Confirmed default Autopilot security hardening rules:
- Dropping dangerous raw network capabilities (`drop: - NET_RAW`).
- Applying default Seccomp profiles (`seccompProfile: RuntimeDefault`).

**Individual Pod inspection (`nginx-1-6cf7976684-gvnr5`):**

| Parameter | Value |
|---|---|
| Pod internal IP | `10.46.0.133` |
| Host node IP | `10.224.0.7` |
| Optimizations | Enabled GCP **Image Streaming** for fast container startup times |

---

## 🎓 Key Concepts Learned

- Provisioning Kubernetes clusters without manual node management (GKE Autopilot's serverless model)
- Zero-downtime deployment strategies via `RollingUpdate`
- Default Pod-level security policies (SecurityContext, Seccomp)
- Multi-level observability: cluster, Deployment, and individual Pod
- Container startup optimization via Image Streaming

---

## 📌 Notes

This lab is part of my ongoing preparation for the **Google Associate Cloud Engineer (ACE)** certification, with a hands-on focus on managed Kubernetes and observability in GCP.
