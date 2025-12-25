# Sistema de Mesa de Ayuda (Help Desk)

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow)
![Lenguaje](https://img.shields.io/badge/python-3.x-blue)
![Licencia](https://img.shields.io/badge/licencia-educativa-lightgrey)

## 📋 Descripción del Proyecto

Este proyecto corresponde a un **Sistema de Mesa de Ayuda (Help Desk)** diseñado para gestionar tickets de soporte técnico.  
Permite a los usuarios crear solicitudes de soporte con archivos adjuntos y a los agentes administrar, asignar y visualizar información relacionada a dichos tickets.

El sistema está orientado a **fines educativos y demostrativos**, enfocándose en el diseño de interfaces, automatización básica y buenas prácticas de documentación y control de versiones.

---

## 🎓 Objetivo Académico

Este proyecto fue desarrollado con fines educativos para aplicar y reforzar conocimientos en:

- Análisis y diseño de sistemas
- Desarrollo frontend con HTML, CSS y Bootstrap
- Automatización de procesos mediante scripts en Python
- Consumo de APIs REST
- Organización de proyectos y documentación técnica
- Uso de Git y GitHub con control de ramas

⚠️ **Este sistema no está diseñado para uso productivo ni manejo de datos reales.**

---

## 🎯 Funcionalidades Principales

### 👤 Para Usuarios
- Crear tickets de soporte técnico
- Adjuntar archivos (CSV, imágenes, etc.)
- Especificar categoría y prioridad del ticket
- Enviar información de contacto mediante formulario

### 🧑‍💼 Para Agentes
- **Login / Autenticación (visual)**  
- **Dashboard**: Panel principal de control
- **Gestión de Usuarios**
- **Asignación de Tickets**
- **Reportes y estadísticas**
- **Perfil del agente**

---

## 📁 Estructura del Proyecto


```
Servicios_Tecnologicos/
│
├── envio.py                 # Script Python para crear tickets vía API
├── envio.html               # Formulario HTML para crear tickets
│
└── Servicios Tecnologicos/
    └── mesa-de-ayuda/
        ├── Agente/          # Interfaz para agentes de soporte
        │   ├── index.html   # Dashboard principal
        │   ├── login.html   # Página de inicio de sesión
        │   ├── usuarios.html
        │   ├── asignacion.html
        │   ├── reportes.html
        │   ├── perfil.html
        │   ├── css/
        │   │   ├── index.css
        │   │   └── login.css
        │   ├── img/
        │   │   └── logo.png
        │   └── js/          # (Vacío - pendiente implementación)
        │
        └── Usuario/         # Interfaz para usuarios finales
            ├── css/         # (Vacío - pendiente implementación)
            ├── img/         # (Vacío - pendiente implementación)
            └── js/          # (Vacío - pendiente implementación)
```

## 🛠️ Tecnologías Utilizadas

### Frontend
- **HTML5**: Estructura de las páginas
- **CSS3**: Estilos personalizados
- **Bootstrap 5.3.3**: Framework CSS para diseño responsive
- **Font Awesome 5.15.4**: Iconos (en perfil.html)
- **Google Fonts**: Fuentes personalizadas (Nunito, Overpass)

### Backend/Scripts
- **Python 3**: Script para envío de tickets
- **Librerías Python**:
  - `csv`: Lectura de archivos CSV
  - `requests`: Peticiones HTTP a la API
  - `base64`: Codificación de archivos adjuntos
  - `json`: Manejo de datos JSON

## 🚀 Instalación y Configuración

### Requisitos Previos
- Python 3.x
- Navegador web moderno
- Servidor web (para ejecutar los archivos HTML) o usar un servidor local

### Pasos de Instalación

1. **Clonar o descargar el repositorio**

2. **Instalar dependencias de Python**:
   ```bash
   pip install requests
   ```

3. **Configurar el script de envío** (`envio.py`):
   - Actualizar la URL de la API en la línea 46:
     ```python
     url_api = 'https://tu-api-mesa-ayuda.com/tickets'
     ```
   - Asegurarse de tener los archivos necesarios:
     - `catalogo.csv`: Archivo CSV con el catálogo de productos
     - `captura_error.png`: Imagen de captura de pantalla del error

4. **Ejecutar el servidor local** (opcional):
   ```bash
   # Con Python
   python -m http.server 8000
   
   # O con Node.js
   npx http-server
   ```

5. **Acceder a la aplicación**:
   - Agente: `http://localhost:8000/Servicios Tecnologicos/mesa-de-ayuda/Agente/login.html`
   - Usuario: `http://localhost:8000/envio.html`

## 📝 Uso

### Crear un Ticket (Script Python)

1. Preparar los archivos necesarios:
   - `catalogo.csv`: Catálogo de productos
   - `captura_error.png`: Captura de pantalla del error

2. Ejecutar el script:
   ```bash
   python envio.py
   ```

3. El script enviará el ticket a la API especificada con los archivos adjuntos codificados en base64.

### Crear un Ticket (Formulario HTML)

1. Abrir `envio.html` en el navegador
2. Completar el formulario con:
   - Asunto del ticket
   - Descripción detallada
   - Categoría y prioridad
   - Archivos adjuntos
   - Información de contacto
3. Enviar el formulario (requiere backend para procesar)

### Acceso como Agente

1. Navegar a `login.html`
2. Ingresar credenciales (actualmente sin validación backend)
3. Acceder al dashboard principal

## ⚠️ Estado Actual del Proyecto

### ✅ Completado
- Estructura básica de HTML para todas las páginas
- Diseño de login con estilos personalizados
- Navegación entre páginas
- Script Python funcional para envío de tickets
- Formulario HTML para creación de tickets
- Estilos CSS básicos

### 🚧 Pendiente de Implementación
- **Backend/API**: No existe servidor backend para procesar las peticiones
- **Base de Datos**: No hay sistema de almacenamiento de datos
- **Autenticación**: El login no tiene validación real
- **JavaScript**: Las carpetas `js/` están vacías, falta funcionalidad interactiva
- **Interfaz de Usuario**: La carpeta `Usuario/` está vacía
- **Contenido de Páginas**: Las páginas de usuarios, asignación y reportes están vacías
- **Validación de Formularios**: No hay validación del lado del cliente
- **Manejo de Errores**: Falta manejo de errores en el script Python
- **Documentación de API**: No hay documentación sobre la API esperada

## 🔧 Mejoras Sugeridas

1. **Backend**:
   - Implementar API REST con Flask o Django
   - Sistema de autenticación con JWT
   - Base de datos (PostgreSQL, MySQL, o SQLite)

2. **Frontend**:
   - Implementar JavaScript para interactividad
   - Validación de formularios
   - Manejo de estados y carga de datos
   - Diseño responsive mejorado

3. **Seguridad**:
   - Validación de entrada
   - Sanitización de datos
   - Protección CSRF
   - Encriptación de contraseñas

4. **Funcionalidades**:
   - Sistema de notificaciones
   - Búsqueda y filtrado de tickets
   - Historial de cambios
   - Exportación de reportes

5. **Testing**:
   - Pruebas unitarias
   - Pruebas de integración
   - Pruebas end-to-end

## 📄 Licencia

Este proyecto es de uso educativo/demostrativo.

## 👥 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📧 Contacto

Para preguntas o sugerencias sobre este proyecto, por favor contacta al equipo de desarrollo.

---

**Nota**: Este proyecto está en desarrollo activo. Algunas funcionalidades pueden estar incompletas o en proceso de implementación.

