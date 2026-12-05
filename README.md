<div align="center">

# Fika

**Frontend para la gestión de pedidos y reportes de repostería.**

<img src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Material%20UI-007FFF?style=flat-square&logo=mui&logoColor=white" alt="Material UI">
<img src="https://img.shields.io/badge/JavaScript-A16207?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">

[Funcionalidades](#funcionalidades) · [Arquitectura](#arquitectura) · [Instalación](#instalación) · [Configuración](#configuración)

</div>

---

## Acerca del proyecto

Aplicación web para organizar pedidos de repostería, consultar fechas de recolección y facilitar las tareas operativas del personal. Este repositorio contiene el frontend, que consume una API externa para acceder a los datos del sistema.

## Funcionalidades

| Módulo | Funcionalidad |
| --- | --- |
| Acceso | Inicio de sesión y navegación según el rol |
| Inicio | Calendario y consulta de pedidos por fecha de recolección |
| Producción | Cantidades diarias y detalle de pedidos |
| Administración | Panel de gestión |
| Reportes | Selección de pedidos, hoja de trabajo y etiquetas |

## Arquitectura

```mermaid
flowchart LR
  A[Personal] --> B[React / Vite]
  B -->|HTTP| C[API externa]
  C --> B
```

El código utiliza React Router, Tailwind CSS, Material UI y librerías de fechas y PDF. La autorización de las operaciones debe validarse también en el backend; las rutas protegidas del frontend por sí solas no garantizan la seguridad.

## Rutas

| Ruta | Vista | Roles |
| --- | --- | --- |
| `/` | Inicio de sesión | Pública |
| `/home` | Calendario y pedidos | ADMIN, CAJA |
| `/admin` | Administración | ADMIN |
| `/report` | Reportes y etiquetas | ADMIN, CAJA |

## Instalación

Requisitos: Node.js, npm y Git.

```bash
git clone https://github.com/AILC03/Fika.git
cd Fika
npm install
```

## Configuración

El frontend lee la URL de la API mediante `VITE_URI`. Crea un archivo `.env.local` con la dirección correspondiente a tu entorno:

```dotenv
VITE_URI=http://localhost:3000
```

La URL anterior es un ejemplo, no una API incluida en este repositorio. Para utilizar login, pedidos y reportes se necesita el servicio backend correspondiente. No incluyas secretos en variables `VITE_*`, porque se incorporan al cliente.

## Ejecutar el proyecto

```bash
npm run dev
```

Abre la dirección que indica Vite, normalmente `http://localhost:5173`.

| Comando | Acción |
| --- | --- |
| `npm run dev` | Desarrollo |
| `npm run build` | Compilar a `dist/` |
| `npm run preview` | Previsualizar compilación |
| `npm start` | Servir la compilación existente |

## Estructura

```text
src/
├── App.jsx                 # Composición de la aplicación
├── router/mainRouter.jsx   # Navegación y rutas por rol
├── views/                  # Acceso, inicio, administración y reportes
├── components/             # Componentes reutilizables
└── context/                # Estado y validación de usuario
```

## Recursos

- [React](https://react.dev/)
- [Vite](https://vite.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Material UI](https://mui.com/)

## Contribuciones

Para colaborar, crea una rama, realiza los cambios y abre un pull request para revisión.
