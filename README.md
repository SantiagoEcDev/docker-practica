# Proyecto Docker - Comunicación entre Contenedores

## 📌 Descripción

Este proyecto tiene como objetivo crear y ejecutar contenedores Docker que se comuniquen entre sí utilizando una red personalizada.  
Se implementaron tres servicios principales:

- MySQL (Base de datos)
- Nginx (Servidor web)
- Node.js (Backend)

Todos los contenedores están conectados mediante una red Docker llamada `app-network`.

---

## 🧰 Tecnologías utilizadas

- Docker Desktop
- Docker Compose
- MySQL
- Nginx
- Node.js

---

## 📁 Estructura del proyecto

```
docker-practica/
│
├── docker-compose.yml
└── README.md
```

---

## 🚀 Cómo ejecutar el proyecto

1. Clonar o descargar el repositorio
2. Abrir una terminal en la carpeta del proyecto
3. Ejecutar el siguiente comando:

```bash
docker compose up -d
```

---

## ⚙️ Configuración de Docker Compose

El archivo `docker-compose.yml` define los servicios:

- mysql-db → Base de datos MySQL
- webserver → Servidor Nginx
- nodeapp → Aplicación Node.js
- app-network → Red para comunicación entre contenedores

---

## 🔗 Comunicación entre contenedores

Los contenedores están conectados a la misma red Docker (`app-network`), lo que permite la comunicación entre ellos usando el nombre del contenedor.

Ejemplo de verificación:

```bash
docker exec webserver getent hosts mysql-db
```

Resultado esperado:

```
172.18.0.2 mysql-db
```

Esto confirma que los contenedores pueden comunicarse correctamente.

---

## 📦 Comandos útiles

Ver contenedores activos:

```bash
docker ps
```

Ver redes Docker:

```bash
docker network inspect app-network
```

Detener servicios:

```bash
docker compose down
```

---

## 🎯 Conclusión

Este proyecto demuestra cómo Docker permite crear entornos aislados, reproducibles y conectados entre sí, facilitando el desarrollo de aplicaciones modernas con múltiples servicios.