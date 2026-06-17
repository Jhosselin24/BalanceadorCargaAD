# 📄 Hojas de Vida — Jhosselin Naula & Dilan Obando

Proyecto de presentación de perfiles profesionales desplegado con **Docker Compose** y balanceo de carga mediante **Nginx**. Cada hoja de vida es una aplicación web estática independiente, servida por su propio contenedor Apache.

---

## 📁 Estructura del Proyecto

```
.
├── app/                  # Hoja de vida — Jhosselin Britani Naula Charco
│   └── index.html
├── app2/                 # Hoja de vida — Dilan Obando
│   └── index.html
├── app3/                 # Página de cierre / agradecimiento
│   └── index.html
├── docker-compose.yml    # Orquestación de servicios
└── nginx.conf            # Configuración del proxy inverso y balanceo de carga
```

---

## 🧩 Descripción de Servicios

### `app` — Hoja de vida de Jhosselin Naula
Página web estática. Incluye:
- Foto de perfil
- Información de contacto
- Sección "Sobre mí"
- Educación (Escuela Politécnica Nacional)
- Habilidades técnicas: Java, C++, Python, JavaScript, MySQL, PostgreSQL, MongoDB, Flutter, HTML, CSS
- Idiomas
<img width="1897" height="957" alt="image" src="https://github.com/user-attachments/assets/db7901ed-80d3-439f-995e-62a5f367d08d" />


### `app2` — Hoja de vida de Dilan Obando
Página web estática. Incluye:
- Foto de perfil
- Perfil profesional
- Conocimientos clave (Frontend, Backend, UX/UI, Flutter)
- Tecnologías: HTML, CSS, JS, TypeScript, React, Next.js, Node.js, Flutter, Java, PostgreSQL, Git
- Proyectos destacados: KIKU Commerce Platform, Deckmind Web Experience, Flutter Mobile Suite, Backend Solutions
- Fortalezas personales
<img width="1892" height="951" alt="image" src="https://github.com/user-attachments/assets/611d0c3f-3523-4779-aa93-18a82ffb9b2e" />


### `app3` — Página de agradecimiento
Pantalla de cierre con mensaje de agradecimiento.
<img width="1917" height="957" alt="image" src="https://github.com/user-attachments/assets/949afe47-7b2a-42c3-a7ab-748321fd6eb1" />


### `nginx` — Proxy inverso con balanceo de carga
Actúa como punto de entrada único en el puerto `8080`. Distribuye el tráfico entrante entre `app`, `app2` y `app3`.

---

## ⚙️ Arquitectura

```
Cliente (navegador)
        │
        ▼
  [Nginx :8080]          ← Balanceador de carga
        │
   ┌────┴────────┐
   ▼             ▼
[app:80]     [app2:80]   [app3:80]
(Apache)     (Apache)    (Apache)
Jhosselin    Dilan       Gracias
```

> Cada recarga del navegador puede mostrar una hoja de vida diferente, ya que Nginx alterna entre los tres backends.

---

## 🚀 Cómo ejecutar el proyecto

### Prerrequisitos

- [Docker](https://docs.docker.com/get-docker/) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado

### Pasos

1. Clona el repositorio:
   ```bash
   git clone <url-del-repositorio>
   cd <nombre-del-proyecto>
   ```

2. Levanta todos los servicios:
   ```bash
   docker compose up -d
   ```

3. Abre el navegador en:
   ```
   http://localhost:8080
   ```

4. Para detener los servicios:
   ```bash
   docker compose down
   ```

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Rol |
|---|---|
| HTML / CSS | Estructura y estilos de cada hoja de vida |
| [Apache HTTPD (alpine)](https://hub.docker.com/_/httpd) | Servidor web para cada aplicación estática |
| [Nginx](https://hub.docker.com/_/nginx) | Proxy inverso y balanceo de carga |
| [Docker Compose](https://docs.docker.com/compose/) | Orquestación de contenedores |

---

## 📝 Configuración de Nginx

```nginx
events {}

http {
    upstream backend {
        server app:80;
        server app2:80;
        server app3:80;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

El bloque `upstream` define el grupo de servidores. Nginx resuelve los nombres `app`, `app2` y `app3` mediante la red interna de Docker Compose.

---

## 👩‍💻 Autores

-Jhosselin Naula
-Dilan Obando
