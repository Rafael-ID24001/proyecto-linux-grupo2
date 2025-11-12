![Ingeniería en Desarrollo de Software](https://github.com/user-attachments/assets/00de7ae6-c2e0-43fe-ab7c-dd6b595b68a8)

# 🐧Proyecto Final - Servidor Linux Automatizado

## 🎯 Objetivo
Aplicar los conocimientos adquiridos en la asignatura *Introducción al Software Libre* para implementar un servidor Linux automatizado mediante tecnologías de contenedores (Docker), integrando prácticas de administración de sistemas, control de versiones y virtualización.

----

## 🗂️ Estructura del Proyecto
----

```plaintex
🗂️proyecto-linux-grupoX/
├── datos/
│   ├── nginx.conf
│   ├── usuarios.txt
│   └── permisos.sh
├── web/
│   ├── index.html
│   ├── styles.css
│   └── script.js
├── scripts/
│   ├── setup_servidor.sh
│   ├── crear_usuarios.sh
│   ├── configurar_permisos.sh
│   ├── docker_setup.sh
│   ├── reporte_sistema.sh
│   └── backup.sh
├── capturas/
│   └── (imágenes .png de evidencias)
├── Dockerfile
├── docker-compose.yml
├── README.md
└── .gitignore
```
----

## ⚙️ Configuración del Sistema

- **Nombre del host**: `servidor-grupoX`
- **Usuarios creados**:
  - `adminsys` → con privilegios sudo
  - `tecnico` → pertenece al grupo `soporte`
  - `visitante` → pertenece al grupo `web`
- **Grupos creados**: `soporte`, `web`
- **Permisos de directorios**:
  - `datos/` → grupo `soporte`
  - `web/` → grupo `web`
  - Herencia de grupo activada con `chmod g+s`

----

## 📈 Automatización y Monitoreo

- **Script**: `reporte_sistema.sh` ubicado en `/proyecto/scripts/`
- **Contenido del script**:
  - Fecha y hora actual
  - Nombre del host
  - Número de usuarios conectados
  - Espacio libre en disco
  - RAM disponible
  - Contenedores Docker activos
- **Cron configurado**:
  - Ejecuta el script cada 30 minutos
  - Guarda la salida en `/var/log/proyecto/reporte_sistema.log`

----

## 🔄 Control de Versiones

- Repositorio Git inicializado en `/proyecto/`
- Primer commit con estructura del proyecto
- Repositorio remoto en GitHub: `https://github.com/TU_USUARIO/proyecto-linux-grupoX`
- Archivo `README.md` con descripción del proyecto y pasos de instalación

----

## 🐳 Docker

- Docker instalado y servicio iniciado
- Usuarios `adminsys` y `tecnico` añadidos al grupo `docker`
- Verificación con contenedor `hello-world`
- Comandos usados:
  ```bash
  docker run hello-world
  docker ps -a
----  
## 👥 Integrantes del Grupo 2

- Belkis Carolina Ramirez Flores 
- Rafael Armando Ibañez Diego
- Julio Cesar Ortiz Gonzalez     
- Eileen Marisol Reyes Rodriguez 
  
----
## 👩🏽‍💻Tutora

- Ing. Graciela Albaluz Escalante Grijalva
  
----
## ✅ Estado del Proyecto

✔️ Configuración del sistema  
✔️ Automatización con script y cron  
✔️ Control de versiones con Git y GitHub  
✔️ Docker instalado y verificado  
✔️ Servidor web funcional con Nginx

