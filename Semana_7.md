# Documentación del Panel de Administración de Joomla!

Este documento explica la función de cada una de las secciones principales del **CMS Joomla! 5.4.10** utilizadas durante la práctica en servidor local (`localhost/mi_web2`) [^1].

> "Un Sistema de Gestión de Contenidos (CMS) permite crear, administrar y publicar contenido web sin necesidad de programar cada página desde cero."

---

## 1. Secciones Principales del Menú Lateral

### Home Dashboard (Panel de Inicio)
Es la pantalla principal de bienvenida al ingresar al administrador. Su función es ofrecer una **vista rápida y centralizada** del estado del sitio web.
* **Accesos directos (Site):** Permite crear rápidamente *Usuarios*, *Artículos*, *Categorías*, *Multimedia*, *Módulos* y *Plugins*.
* **Estado del sistema (System):** Muestra alertas de seguridad, estado de la caché, configuración global y actualizaciones pendientes.
* **Actividad reciente:** Lista los últimos usuarios conectados (`Logged-in Users`) y las acciones realizadas en el sistema (`Latest Actions`).

![Vista superior del Home Dashboard de Joomla! 5.4.10](images/joomla/01-home-dashboard-superior.png)

*Figura 1.1: Vista superior del Home Dashboard de Joomla! 5.4.10.*

![Vista completa del panel de control con notificaciones y actividad reciente](images/joomla/02-home-dashboard-completo.png)

*Figura 1.2: Vista completa del panel de control con notificaciones y actividad reciente.*

### Content (Contenido)
Esta sección sirve para **gestionar todo el material visual y textual** que verán los visitantes en la página web:
1. **Articles (Artículos):** Creación y edición de las publicaciones o páginas informativas del sitio.
2. **Categories (Categorías):** Organización temática para agrupar los artículos de forma ordenada.
3. **Featured Articles (Artículos Destacados):** Selección de las publicaciones más importantes que aparecerán en la portada.
4. **Media (Multimedia):** Administrador de archivos para subir imágenes, documentos y videos al servidor.
5. **Site & Administrator Modules (Módulos):** Bloques de contenido secundario (como barras laterales, buscadores o pies de página).

![Panel de administración de Content](images/joomla/03-content-dashboard.png)

*Figura 2: Panel de administración de Contenido (Content Dashboard).*

### Menus (Menús)
Controla la **estructura de navegación** del sitio web. Permite crear barras de navegación (como el *Main Menu*) y definir qué enlaces, categorías o artículos se muestran cuando el usuario hace clic en cada opción.

![Panel general de Menus](images/joomla/04-menus-dashboard.png)

*Figura 3.1: Panel general de Menús (Menu Dashboard).*

![Gestor de menús donde se administra el Main Menu del sitio](images/joomla/05-main-menu.png)

*Figura 3.2: Gestor de menús donde se administra el Main Menu del sitio.*

### Components (Componentes)
Son **aplicaciones integradas** que añaden funcionalidades avanzadas y específicas al sitio web:
* **Banners:** Gestión de anuncios publicitarios y seguimiento de clics.
* **Contacts (Contactos):** Creación de directorios y formularios de contacto para los visitantes.
* **News Feeds (Canales de noticias):** Integración de noticias externas mediante fuentes RSS.
* **Smart Search (Búsqueda inteligente):** Motor de búsqueda interno indexado para encontrar contenido rápido.
* **Tags (Etiquetas):** Clasificación transversal de contenido mediante palabras clave.

![Panel de componentes integrados en Joomla](images/joomla/06-components-dashboard.png)

*Figura 4: Panel de Componentes integrados en Joomla!.*

### Users (Usuarios y Privacidad)
Administra las **cuentas, roles y permisos** de las personas que interactúan con la plataforma, además del cumplimiento legal:
* **Manage / Groups / Access Levels:** Controla quién puede registrarse, editar contenido o administrar el sitio (*Super Users*, *Registered*, etc.).
* **Privacy Dashboard (Panel de Privacidad):** Verifica el cumplimiento de protección de datos, políticas de privacidad publicadas y solicitudes de información de los usuarios.
* **User Actions Log:** Registro de auditoría que guarda qué cambios hizo cada usuario y a qué hora.

![Panel de administración de Users](images/joomla/07-users-dashboard.png)

*Figura 5.1: Panel de administración de Usuarios (Users Dashboard).*

![Panel de Privacidad y estado de políticas](images/joomla/08-privacy-dashboard.png)

*Figura 5.2: Panel de Privacidad (Privacy Dashboard) y estado de políticas.*

### System (Sistema)
Es el **centro técnico y de mantenimiento** de toda la instalación de Joomla:
* **Setup (`Global Configuration`):** Configura el nombre del sitio, base de datos, servidor y ajustes SEO.
* **Install & Manage:** Permite instalar, activar o desactivar *Extensiones*, *Plantillas (Templates)*, *Idiomas* y *Plugins*.
* **Maintenance:** Herramientas para limpiar la memoria caché (`Clear Cache`), reparar tablas de la base de datos y desbloquear elementos (`Global Check-in`).
* **Update:** Comprueba e instala nuevas versiones tanto del núcleo de Joomla como de sus complementos.

![Panel de configuración técnica y mantenimiento de System](images/joomla/09-system-dashboard.png)

*Figura 6: Panel de configuración técnica y mantenimiento (System Dashboard).*

---

## 2. Resumen Comparativo de Secciones

| Sección | Función principal | Ejemplo de uso |
| :--- | :--- | :--- |
| **Home Dashboard** | Monitoreo general | Revisar alertas y accesos rápidos |
| **Content** | Gestión de publicaciones | Redactar una noticia o subir fotos |
| **Menus** | Navegación web | Agregar el botón "Inicio" o "Contacto" |
| **Components** | Funciones extra | Crear un formulario de contacto |
| **Users** | Seguridad y permisos | Crear un nuevo administrador |
| **System** | Configuración técnica | Limpiar caché o cambiar plantilla |

---

## 3. Lista de Verificación de la Práctica

- [x] Instalar Joomla! en servidor local (`localhost`)
- [x] Explorar el *Home Dashboard* y sus módulos
- [x] Revisar las secciones de *Content*, *Menus*, *Components*, *Users* y *System*
- [x] Documentar las funciones en formato Markdown en GitHub

[^1]: Capturas tomadas del entorno de pruebas local en `http://localhost/mi_web2/administrator/`.