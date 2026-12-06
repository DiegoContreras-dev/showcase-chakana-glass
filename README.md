<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:14477E,100:2BC0E4&height=220&section=header&text=Chakana%20Glass&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=E-commerce%20de%20vasos%20con%20microservicios&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="Chakana Glass"/>

## 🥃 E-commerce de vasos con microservicios

![Next.js](https://img.shields.io/badge/Next.js-14477E?style=for-the-badge) ![TypeScript](https://img.shields.io/badge/TypeScript-14477E?style=for-the-badge) ![Go](https://img.shields.io/badge/Go-14477E?style=for-the-badge) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14477E?style=for-the-badge) ![Redis](https://img.shields.io/badge/Redis-14477E?style=for-the-badge) ![MinIO](https://img.shields.io/badge/MinIO-14477E?style=for-the-badge) ![Nginx](https://img.shields.io/badge/Nginx-14477E?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-14477E?style=for-the-badge)

![Rol](https://img.shields.io/badge/Proyecto%20individual-2BC0E4?style=flat-square) ![Código](https://img.shields.io/badge/C%C3%B3digo-privado-0F2027?style=flat-square&logo=github)

</div>

---

## 📌 Qué es
> Tienda en línea B2C con catálogo, carrito, pagos con MercadoPago, cupones, seguimiento de pedidos y panel de administración.

## ✨ Funciones
| | Función |
|:-:|---|
| ⚡ | Catálogo, carrito y favoritos |
| ⚡ | Pagos con MercadoPago |
| ⚡ | Panel de administración |
| ⚡ | Login con Google y correo |
| ⚡ | API Gateway y microservicios en Go |

## 🏗️ Arquitectura
```mermaid
flowchart LR
  U[Cliente] --> N[Nginx]
  N --> F[Next.js]
  N --> GW[API Gateway Go]
  GW --> MS[Microservicios Go]
  MS --> DB[(PostgreSQL)]
  MS --> R[(Redis)]
  MS --> M[(MinIO)]
  classDef n fill:#14477E,stroke:#2BC0E4,color:#fff
  class DB,F,GW,M,MS,N,R,U n
```

> 🔒 El código es privado. Este repositorio solo muestra el proyecto: no contiene código fuente, credenciales ni datos personales.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:14477E,100:2BC0E4&height=120&section=footer" width="100%" alt=""/>
