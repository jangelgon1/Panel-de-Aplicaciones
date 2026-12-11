![Licencia](https://img.shields.io/github/license/jangelgon1/Panel-de-Aplicaciones?style=for-the-badge)
![Versión](https://img.shields.io/badge/versión-v21-blue?style=for-the-badge)
![Dependencias](https://img.shields.io/badge/dependencias-cero-brightgreen?style=for-the-badge)
![Estado](https://img.shields.io/github/deployments/jangelgon1/Panel-de-Aplicaciones/github-pages?label=GitHub%20Pages&style=for-the-badge)
![Tamaño](https://img.shields.io/github/repo-size/jangelgon1/Panel-de-Aplicaciones?style=for-the-badge)
# DI v21 - Panel de Control de Equipos y Aplicaciones

Un panel de control web ligero, autocontenido en un único archivo HTML (`index.html`), diseñado para centralizar el acceso a servidores, aplicaciones web, servicios de red y herramientas de administración organizados por **Pantallas** y **Departamentos**.

---

## ✨ Características principales

* **Cero dependencias y sin backend:** Funciona directamente abriendo el archivo HTML en cualquier navegador moderno o alojándolo en GitHub Pages, Nginx, Apache o un NAS. Toda la configuración se guarda en `localStorage`.
* **Organización jerárquica (Pantallas y Departamentos):**
  * Agrupa tus servicios por **Pantallas** (*Screens*) y **Departamentos** desplegables.
  * Plegado/desplegado individual o global (`↕ Plegar/Desplegar`) y buscador en tiempo real.
* **Monitor de estado Online / Offline:**
  * Comprobación de disponibilidad HTTP/HTTPS con medición de latencia (`ms`) y contadores globales.
  * Intervalo de **auto-comprobación personalizable** (de `5s` a `3600s`) y botón de comprobación manual individual o global.
  * Soporte de **URL de comprobación HTTP alternativa** para monitorizar equipos cuyo acceso principal sea por `ssh://`, `rdp://`, `vnc://`, etc.
* **Integración con Dashboard Icons:**
  * Sincronización directa con el catálogo de [Dashboard Icons](https://github.com/walkxcode/dashboard-icons) (`🔄 Sincronizar Índice`).
  * Autodetección de iconos por nombre (`Auto`), previsualización en vivo, soporte para URLs externas o emojis, y exportación/importación del índice en JSON.
* **Seguridad y Modo Admin:**
  * Interfaz protegida por contraseña (clave inicial por defecto: `admin1234`).
  * Cambio de contraseña desde la interfaz (`🔑 Clave Admin`) y bloqueo automático opcional al recargar la página.
* **Copias de seguridad y personalización:**
  * Exportación e importación completa del panel en formato `.json`.
  * Selector de tema claro/oscuro (`🌓 Tema`) y color de acento personalizable.
  * Soporte para múltiples protocolos: `http://`, `https://`, `ssh://`, `rdp://`, `vnc://`, `receiver://`, `citrix://`, `ftp://`, `ftps://`, `sftp://`, `scp://`.

---

## 📸 Capturas de pantalla

### Vista general
![Vista general del panel](docs/screenshots/vista-principal.png)

### Vistas y modos

| Modo Oscuro | Modo Claro | Modo Admin |
| :---: | :---: | :---: |
| ![Modo Oscuro](docs/screenshots/modo-oscuro.png) | ![Modo Claro](docs/screenshots/modo-claro.png) | ![Modo Admin](docs/screenshots/modo-admin.png) |

---

## 🚀 Instalación y uso

### Uso local
1. Descarga el archivo `panel_control_v20.html` (puedes renombrarlo a `index.html`).
2. Ábrelo con doble clic en tu navegador web (Chrome, Firefox, Edge, Safari, Brave).

### Despliegue en GitHub Pages
1. Sube `index.html` (junto con `README.md` y `LICENSE`) a tu repositorio de GitHub.
2. Ve a **Settings → Pages** en tu repositorio.
3. En **Source**, selecciona la rama principal (`main`) y la carpeta raíz (`/root`), y guarda los cambios.

---

## 🔒 Primeros pasos en Modo Admin

1. Haz clic en el botón **🔒 Modo Admin** en la esquina superior derecha.
2. Introduce la clave por defecto: `admin1234`.
3. Haz clic en **🔑 Clave Admin** para establecer tu propia contraseña.
4. Haz clic en **🔄 Sincronizar Índice** para descargar la lista de iconos disponibles de *Dashboard Icons*.
5. Crea tus **Pantallas**, **Departamentos** y añade tus **Aplicaciones**.

> **Nota sobre copias de seguridad:** Como los datos se almacenan en el `localStorage` del navegador, recuerda usar **📤 Exportar Panel** periódicamente para conservar una copia de seguridad en `.json`.

---

## ⚠️ Nota técnica sobre el monitor Online/Offline

Por restricciones de seguridad de los navegadores (*CORS*), las comprobaciones se realizan mediante peticiones `fetch` en modo `no-cors`:
* Un servidor se marcará como **Online** si responde a nivel de red/HTTP dentro del tiempo límite (`4,5s`).
* Si un servicio utiliza certificados autofirmados no confiables o bloquea peticiones externas desde el navegador, puede mostrarse como *Offline* aunque sea accesible al hacer clic sobre él.
* Si alojas el panel en `HTTPS` (por ejemplo, en GitHub Pages) e intentas monitorizar servidores en `HTTP` local, el navegador puede bloquear las sondas por política de *Mixed Content*; para entornos locales con `HTTP` se recomienda abrir el archivo HTML en local o servirlo por `HTTP` en la red interna.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
