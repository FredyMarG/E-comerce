# 🚀 BitShop REST API — Autenticación JWT, Hashing scrypt, RBAC & Studio Interactivo

> **Autor:** Fredy Leonardo Martinez Galeano — *Full-Stack Software Developer & Certified Scrum Master*  
> **Portafolio en Vivo:** [https://portafoliofredy.netlify.app/](https://portafoliofredy.netlify.app/) • **GitHub:** [@FredyMarG](https://github.com/FredyMarG)

---

## 📋 Descripción General

API RESTful de comercio electrónico orientada a producción con autenticación JWT, hashing criptográfico de contraseñas con `scrypt`, control de acceso basado en roles (RBAC), Studio interactivo Login-first en `/`, documentación en `/docs` y pruebas automatizadas.

---

## 🛠️ Stack Tecnológico

- **Node.js**
- **Express.js**
- **JWT Auth**
- **crypto scrypt**
- **RBAC (admin/client)**
- **SQL & MongoDB**
- **node:test**

---

## 🗄️ Persistencia en Base de Datos Real + Sincronización Híbrida

Este proyecto cuenta con arquitectura de persistencia dual:
1. **Base de Datos Relacional SQL / NoSQL (`bitshop_users, bitshop_products`)**: Incluye su esquema SQL en `database/` y conexión directa mediante endpoints REST (`/api/*`).
2. **Respaldo Híbrido en Navegador (`localStorage` / `IndexedDB`)**: Garantiza funcionamiento continuo e instantáneo tanto conectado al servidor de base de datos como en entornos estáticos.

---

## ⚡ Instalación y Ejecución Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/FredyMarG/09-BitShop-REST-API-JWT-RBAC.git
cd 09-BitShop-REST-API-JWT-RBAC

# 2. Iniciar la aplicación y la Base de Datos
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
