# 🚀 BitShop REST API — Autenticación JWT, Hashing scrypt, RBAC & Studio Interactivo

> **Autor:** Fredy Leonardo Martinez Galeano — *Full-Stack Software Developer & Certified Scrum Master*  
> **Portafolio en Vivo:** [https://portafoliofredy.netlify.app/](https://portafoliofredy.netlify.app/) • **GitHub:** [@FredyMarG](https://github.com/FredyMarG)

---

## 📋 Descripción General

Plataforma completa de **E-Commerce Tecnológico (BIT Shop)** que unifica tanto el **Backend REST API con seguridad empresarial** como el **Storefront de Tienda Online**:
1. **BitShop REST API & Studio (`src/` y `public/index.html`)**: Autenticación con **JSON Web Tokens (JWT)**, hashing criptográfico de contraseñas con `crypto.scrypt`, control de acceso basado en roles (**RBAC**: `admin` y `client`), CRUD de catálogo e inventario, documentación interactiva en `/docs` y suite de pruebas automatizadas con `node:test`.
2. **BIT Shop Storefront (`public/tienda/`)**: Tienda virtual interactiva con Mega-Menú de categorías, buscador en tiempo real, carrito de compras lateral (Offcanvas) y procesamiento de órdenes de compra en Base de Datos SQL/MongoDB.

---

## 🛠️ Stack Tecnológico

- **Node.js & Express.js (Arquitectura MVC)**
- **JWT Auth & Hashing Criptográfico `scrypt`**
- **RBAC (Control de Acceso por Roles: Admin / Cliente)**
- **Base de Datos SQL (MySQL / SQLite3) & MongoDB (Mongoose)**
- **Storefront E-Commerce en JavaScript ES6+ & Bootstrap 5 Offcanvas**
- **Pruebas Automatizadas con `node:test`**

---

## 🗄️ Persistencia en Base de Datos Real + Sincronización Híbrida

Este proyecto cuenta con arquitectura de persistencia dual:
1. **Base de Datos Relacional SQL / NoSQL (`bitshop_users, bitshop_products, tienda_pedidos`)**: Incluye su esquema SQL en `database/` y conexión directa mediante endpoints REST (`/api/*`).
2. **Respaldo Híbrido (`data/db.json` & `localStorage`)**: Garantiza funcionamiento continuo e instantáneo tanto conectado al servidor de base de datos como en entornos estáticos.

---

## ⚡ Instalación y Ejecución Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/FredyMarG/E-comerce.git
cd E-comerce

# 2. Instalar dependencias e iniciar servidor Full-Stack
npm install && npm run dev
```

### 🧪 Verificación / Tests
```bash
npm test
```

---

## 📬 Contacto Profesional

- **Nombre:** Fredy Leonardo Martinez Galeano
- **Correo:** [fredymartinezquinto@hotmail.com](mailto:fredymartinezquinto@hotmail.com)
- **WhatsApp / Teléfono:** [+57 315 238 8315](https://wa.me/573152388315)
- **LinkedIn:** [fredy-leonardo-martinez-galeano](https://www.linkedin.com/in/fredy-leonardo-martinez-galeano-84b5511a0)
