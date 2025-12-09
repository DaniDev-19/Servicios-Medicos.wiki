Cuidarte Yutong - Frontend Wiki
Bienvenido a la Wiki oficial del Frontend de Cuidarte Yutong.
Aquí encontrarás toda la documentación técnica, guías de uso, estructura y buenas prácticas para desarrolladores y usuarios.

Índice
Descripción General
Estructura del Proyecto
Guía de Instalación
Guía de Uso
Arquitectura y Componentes
Preguntas Frecuentes (FAQ)
Enlaces Útiles
Descripción General
El frontend de Cuidarte Yutong es una SPA (Single Page Application) desarrollada con React y Vite. Permite la gestión integral de historias médicas, usuarios, medicamentos, notificaciones y reportes, con una interfaz moderna, responsiva y segura.

Estructura del Proyecto

src/
  assets/           # Imágenes y recursos estáticos
  components/       # Componentes reutilizables (cards, modals, sidebar, etc.)
  Formularios/      # Formularios para cada entidad (usuarios, pacientes, etc.)
  images/           # Imágenes específicas del sistema
  pages/            # Vistas principales (Dashboard, Historias, Pacientes, etc.)
  styles/           # Archivos CSS y módulos de estilos
  utils/            # Funciones auxiliares y helpers
  App.jsx           # Componente raíz
  main.jsx          # Punto de entrada principal
  index.css         # Estilos globales

Guía de Instalación

git clone https://github.com/tuusuario/cuidarte-yutong-frontend.git
cd cuidarte-yutong-frontend
npm install
npm run dev

Configura la URL del backend y otras variables en el archivo .env.
Personaliza los estilos en src/styles/.
Guía de Uso
Inicio de sesión:
Ingresa tus credenciales para acceder a la plataforma.

Navegación:
Utiliza la barra lateral para acceder a los módulos: Dashboard, Historias, Pacientes, Medicamentos, etc.

Gestión de entidades:
Crea, edita, elimina y consulta historias médicas, usuarios, pacientes y medicamentos desde sus respectivos formularios y tablas.

Notificaciones:
Visualiza alertas y notificaciones internas en tiempo real.

Reportes:
Exporta datos en PDF o Excel desde los dashboards y módulos de reportes.

Arquitectura y Componentes
React + Vite: SPA rápida y moderna.
Componentes reutilizables: Cards, modals, sidebar, tooltips, tablas, formularios.
Gestión de estado: Hooks de React (useState, useEffect), contextos para alertas y permisos.
Rutas protegidas: Acceso controlado por roles y permisos.
Integración con backend: Axios para llamadas HTTP seguras.
Estilos: CSS Modules y archivos globales para personalización.

Diagrama de Flujo Simplificado

flowchart TD
    A[Usuario] --> B[Login]
    B --> C{¿Autenticado?}
    C -- Sí --> D[Dashboard]
    D --> E[Gestión de Historias]
    D --> F[Gestión de Pacientes]
    D --> G[Gestión de Medicamentos]
    D --> H[Notificaciones]
    D --> I[Reportes]
    C -- No --> Z[Acceso Denegado]

 ¿Qué navegador es compatible?
Google Chrome, Firefox, Edge y Safari. Recomendado: última versión de Chrome.
