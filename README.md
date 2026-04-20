<div align="center">
  <h1>🚀 SynCode - Collaborative Coding Platform</h1>
  <p><strong>Transformando la programación en una experiencia colectiva y en tiempo real.</strong></p>

  <p>
    <a href="http://4.232.137.224"><b>🌐 Demo en Vivo (no disponible actualmente)</b></a> | 
    <a href="#repositorios"><b>📦 Repositorios</b></a> | 
    <a href="#tecnologías"><b>🛠️ Tecnologías</b></a>
  </p>
</div>

---

### 📖 Sobre SynCode
SynCode es un **IDE de código abierto y colaborativo** diseñado para desarrolladores que buscan una solución ligera y potente para programar en pareja o en equipo. Nuestra misión es facilitar el **Collaborative Coding** eliminando las barreras de configuración y permitiendo la sincronización instantánea de código, chat y cursores.

### 🏗️ Arquitectura del Proyecto
La plataforma se divide en dos pilares fundamentales que trabajan en armonía:

#### 1. [SynCode - Backend](https://github.com/SynCode-CollaborativeCoding/back-end)
El núcleo de la aplicación, encargado de la persistencia y la sincronización masiva.
- **Motor de Tiempo Real:** Gestión de salas vía WebSockets y señalización WebRTC.
- **Seguridad:** Autenticación robusta mediante JWT y almacenamiento de contraseñas con MD5+Salt.
- **Gestión de Datos:** CRUD de proyectos y sistema de historial de versiones (snapshots).
- **Stack:** Node.js, Express, MySQL, Socket.io.

#### 2. [SynCode - Frontend](https://github.com/SynCode-CollaborativeCoding/front-end)
Una interfaz minimalista y ultra rápida diseñada para la productividad.
- **Editor:** Potenciado por CodeMirror 5 con soporte para múltiples lenguajes.
- **Experiencia de Usuario:** SPA (Single Page Application) nativa, sin frameworks pesados, garantizando compatibilidad total.
- **Colaboración Visual:** Visualización de cursores y selecciones de otros usuarios en tiempo real.

### 🛠️ Stack Tecnológico
| Componente | Tecnologías |
| :--- | :--- |
| **Lenguaje** | JavaScript (ES6+) |
| **Servidor** | Node.js / Express |
| **Base de Datos** | MySQL |
| **Real-time** | WebSockets (Socket.io) |
| **Infraestructura** | Azure |
| **Editor Core** | CodeMirror |

---

### 🚀 Cómo empezar
Si quieres contribuir o desplegar tu propia instancia de **SynCode**, puedes encontrar las instrucciones detalladas de instalación en cada repositorio:
1. Configura el [Servidor de API](https://github.com/SynCode-CollaborativeCoding/back-end) para gestionar la lógica y base de datos.
2. Lanza el [Cliente Frontend](https://github.com/SynCode-CollaborativeCoding/back-end) para empezar a codear.

---

### 🤝 Contribuciones
¡SynCode es un proyecto de **Collaborative Coding** y está abierto a la comunidad! Si tienes ideas para mejorar el editor, optimizar el backend o añadir nuevas funcionalidades, ¡haz un Fork y envía tu Pull Request!

---

<div align="center">
  <p>Desarrollado con ❤️ para la comunidad Open Source.</p>
  <p><b>© 2026 SynCode Organization</b></p>
</div>
