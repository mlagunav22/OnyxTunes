<div align="center">

<img src="documentation/img/logo.svg" alt="Logo de OnyxTunes" width="96" height="96" />

# OnyxTunes

**Una plataforma de música con perfiles, playlists, recomendaciones, chat y roles de artista y administrador.**

![Angular](https://img.shields.io/badge/Angular-18-dd0031?logo=angular&logoColor=white)
![PrimeNG](https://img.shields.io/badge/PrimeNG-17-e8a317)
![Node.js](https://img.shields.io/badge/Node.js-Express-5fa04e?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Sequelize-4479a1?logo=mysql&logoColor=white)
![Socket.io](https://img.shields.io/badge/chat-Socket.io-010101?logo=socketdotio&logoColor=white)
![Licencia](https://img.shields.io/badge/licencia-MIT-f2b134)

</div>

---

## ✨ Qué hace

| | |
| --- | --- |
| 🔎 **Búsqueda** | Busca canciones, playlists, artistas o álbumes. |
| ▶️ **Reproductor** | Barra fija con anterior, siguiente, barra de progreso y bucle. |
| 🎧 **Playlists** | Crea playlists y guarda las que te gusten en tu biblioteca. |
| 💡 **Recomendaciones** | «Especialmente para ti», calculado con tu historial, tus géneros más escuchados y tus likes. Se pueden activar o desactivar. |
| 🕘 **Historial y popularidad** | «Escuchado recientemente» y los artistas y canciones más escuchados. |
| ❤️ **Likes y seguidores** | Da «me gusta» y sigue a tus artistas favoritos. |
| 💬 **Chat en tiempo real** | Mensajes entre usuarios con Socket.io. |
| 🎤 **Artistas** | Los artistas gestionan sus álbumes y canciones. |
| 🛠️ **Administración** | Los administradores gestionan usuarios, música, artistas y géneros. |
| 🔑 **Recuperar contraseña** | Enlace por correo (opcional, requiere configurar Gmail). |

## 🖼️ Capturas

<table>
  <tr>
    <td align="center" width="50%"><img src="documentation/img/landing.png" alt="Página de inicio" /><br /><sub><b>Inicio, sin sesión</b></sub></td>
    <td align="center" width="50%"><img src="documentation/img/home.png" alt="Página principal con la sesión iniciada" /><br /><sub><b>Página principal</b></sub></td>
  </tr>
</table>

<sub>Las capturas usan datos de ejemplo.</sub>

## 🧱 Arquitectura

```
OnyxTunes/
├── back/            API REST en Node.js + Express, Sequelize y Socket.io
│   ├── migrations/  Estructura de la base de datos
│   ├── seeders/     Datos de ejemplo (usuarios, roles, géneros, álbumes...)
│   └── env.example  Plantilla de configuración
├── front/           Aplicación Angular 18 con PrimeNG
└── documentation/   Endpoints, colección de Postman y documento del proyecto
```

## 🚀 Puesta en marcha

### Requisitos

- Node.js 18.19 o superior (recomendado 20)
- MySQL o MariaDB
- MinIO, solo si quieres subir canciones y portadas (opcional)

### 1. Base de datos

Crea una base de datos vacía con el nombre que pongas en `DB_DEV`.

### 2. Backend

```bash
cd back
cp env.example .env     # rellena DB_USER, DB_PASSWORD y SECRETORPRIVATEKEY
npm install
npm run deploy-db       # migraciones + datos de ejemplo
npm run dev             # o npm start
```

La API queda en <http://localhost:9292>. Para empezar de cero: `npm run refresh`.

### 3. Frontend

```bash
cd front
npm install
npm start
```

Abre <http://localhost:4200>.

### 4. Opcional

- **Subida de canciones y portadas:** configura las variables `MINIO_*` del `.env` con tu servidor MinIO.
- **Recuperar contraseña:** rellena las variables `MAIL_*` con las credenciales OAuth2 de tu cuenta de Gmail.

> El repositorio **no incluye canciones**. Las que subas desde la aplicación se guardan fuera del control de versiones.

## 🧪 Cuentas de ejemplo

Los seeders crean estas cuentas, todas con la contraseña `1234`:

| Rol | Correo |
| --- | --- |
| Administrador | `admin@onyxtunes.com` |
| Artista | `artista@onyxtunes.com` |
| Usuario | `usuario@onyxtunes.com` |

Son solo para desarrollo: cámbialas si despliegas la aplicación en algún sitio.

## 📚 Documentación

- [Endpoints de la API](documentation/endpoints.md)
- [Colección de Postman](documentation/OnyxTunes.postman_collection.json)
- [Documento del proyecto (PDF)](documentation/ONYXTUNES.pdf)

## ⚠️ Limitaciones conocidas

- Es un proyecto de formación hecho en equipo: no tiene pruebas automáticas.
- No hay modo offline: la música se reproduce por streaming desde el servidor.
- Sin canciones subidas, las listas de la aplicación aparecen vacías.

## 📄 Licencia

MIT. Proyecto realizado en equipo; esta es la copia mantenida por Marina Laguna ([@mlagunav22](https://github.com/mlagunav22)).
