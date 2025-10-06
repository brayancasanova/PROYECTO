/**
 * @file README.md
 * @brief Documentación general del proyecto *PROYECTO* (frontend + backend)
 * @author Brayan Casanova / Valentina Tobar / Samuel Zuñiga
 * @date 2025‑10‑06
 */

# PROYECTO

## 🎯 Descripción general

Este repositorio **PROYECTO** integra los componentes del sistema completo (frontend + backend) para una aplicación de notas con autenticación, CRUD de notas, rutas seguras, etc.  
Permite desplegar y desarrollar todo el sistema de manera coordinada.

## 🧰 Tecnologías usadas

- Frontend: React, Vite, Tailwind CSS, react-hook-form, js-cookie, Axios  
- Backend: Node.js / Express  
- Base de datos: MongoDB  
- Autenticación: JWT  
- Validaciones: express-validator  
- Orquestación: Docker / Docker Compose  
- Configuración: variables de entorno (.env)

## 📁 Estructura del proyecto

```text
PROYECTO/
├── frontend/
│   ├── public/
│   └── src/
│       ├── api/
│       ├── components/
│       ├── context/
│       ├── pages/
│       ├── App.jsx
│       └── index.jsx
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middlewares/
│   │   ├── services/
│   │   └── config/
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── .env
└── README.md
```

## 🚀 Instalación y ejecución (modo conjunto)

### Opción Docker Compose

```bash
git clone https://github.com/brayancasanova/PROYECTO.git
cd PROYECTO

# Crear archivo .env
# FRONTEND_API_URL=http://backend:3000/api
# DB_HOST=db
# DB_PORT=27017
# JWT_SECRET=tu_secreto

docker-compose up --build
```

### Opción modo desarrollo local

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend
cd frontend
npm install
npm run dev
```

## 🛠 Características principales

- Autenticación de usuarios con JWT  
- CRUD completo de notas  
- Manejo de errores unificado  
- Comunicación cliente-servidor por API REST  
- Despliegue con Docker Compose

## 🧩 Arquitectura y diseño

- Capas separadas: UI ↔ API ↔ lógica ↔ persistencia  
- Docker Compose integra frontend, backend y base de datos  
- Comunicación HTTP/REST  
- Variables .env controlan la configuración

## 🤝 Contribución

1. Haz *fork* del repositorio  
2. Crea una rama `feature/nueva_funcionalidad`  
3. Realiza los cambios y prueba el sistema  
4. Envía un *pull request* con tu descripción

## 👤 Autores / Créditos

- Brayan Casanova — autor principal 
- Brayan Casanova / Valentina Tobar / Samuel Zuñiga 

## 📄 Licencia

MIT License
