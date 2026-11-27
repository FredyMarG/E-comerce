# 🚀 BIT Shop — E-Commerce Tecnológico con Carrito Offcanvas & Pedidos en Base de Datos

> **Autor:** Fredy Leonardo Martinez Galeano — *Full-Stack Software Developer & Certified Scrum Master*  
> **Portafolio en Vivo:** [https://portafoliofredy.netlify.app/](https://portafoliofredy.netlify.app/) • **GitHub:** [@FredyMarG](https://github.com/FredyMarG)

---

## 📋 Descripción General

Tienda virtual de equipamiento tecnológico para desarrolladores con filtrado dinámico por categorías en Mega-Menú, buscador instantáneo, carrito de compras sincronizado y registro real de órdenes de compra en Base de Datos SQL.

---

## 🛠️ Stack Tecnológico

- **JavaScript ES6+**
- **Bootstrap 5 Offcanvas**
- **Node.js + SQLite3**
- **REST API Pedidos**
- **Mega-Menú**

---

## 🗄️ Persistencia en Base de Datos Real + Sincronización Híbrida

Este proyecto cuenta con arquitectura de persistencia dual:
1. **Base de Datos Relacional SQL / NoSQL (`tienda_pedidos, portfolio_kv_store`)**: Incluye su esquema SQL en `database/` y conexión directa mediante endpoints REST (`/api/*`).
2. **Respaldo Híbrido en Navegador (`localStorage` / `IndexedDB`)**: Garantiza funcionamiento continuo e instantáneo tanto conectado al servidor de base de datos como en entornos estáticos.

---

## ⚡ Instalación y Ejecución Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/FredyMarG/08-BIT-Shop-Ecommerce-Tienda-Online.git
cd 08-BIT-Shop-Ecommerce-Tienda-Online

# 2. Iniciar la aplicación y la Base de Datos
npm start
```

### 🧪 Verificación / Tests
```bash
node --check server.mjs
```

---

## 📬 Contacto Profesional

- **Nombre:** Fredy Leonardo Martinez Galeano
- **Correo:** [fredymartinezquinto@hotmail.com](mailto:fredymartinezquinto@hotmail.com)
- **WhatsApp / Teléfono:** [+57 315 238 8315](https://wa.me/573152388315)
- **LinkedIn:** [fredy-leonardo-martinez-galeano](https://www.linkedin.com/in/fredy-leonardo-martinez-galeano-84b5511a0)
