# Frontend - MiColección

Frontend React para el sistema de gestión de colecciones MiColección.

## Estructura del Proyecto

```
frontend/
├── public/
│   ├── index.html       # Plantilla HTML principal
│   └── manifest.json    # Configuración PWA
├── src/
│   ├── components/
│   │   ├── Navbar.jsx      # Barra de navegación
│   │   ├── ProtectedRoute.jsx  # Componente para rutas protegidas
│   │   ├── ItemForm.jsx    # Formulario para agregar/editar objetos
│   │   └── ItemCard.jsx    # Tarjeta para mostrar objetos
│   ├── pages/
│   │   ├── Home.jsx        # Página de inicio
│   │   ├── Login.jsx       # Página de inicio de sesión
│   │   ├── Register.jsx    # Página de registro
│   │   └── Dashboard.jsx   # Dashboard privado
│   ├── services/
│   │   └── api.js          # Configuración de Axios y API calls
│   ├── App.js              # Componente principal con routing
│   ├── index.js            # Punto de entrada de React
│   └── index.css           # Estilos con TailwindCSS
├── package.json            # Dependencias y scripts
├── tailwind.config.js      # Configuración de TailwindCSS
├── postcss.config.js       # Configuración de PostCSS
└── README.md              # Este archivo
```

## Instalación

1. Instalar dependencias:
```bash
npm install
```

2. Configurar TailwindCSS (ya está configurado):
   - `tailwind.config.js` - configuración personalizada
   - `postcss.config.js` - integración con PostCSS
   - `src/index.css` - importación de TailwindCSS

## Ejecución

### Desarrollo
```bash
npm start
```
La aplicación estará disponible en: http://localhost:3000

### Compilar para producción
```bash
npm run build
```

## Características

### 🔐 Autenticación
- Registro de usuario con validación
- Inicio de sesión con JWT
- Protección automática de rutas privadas
- Logout con limpieza de datos locales
- Redirección automática según estado de autenticación

### 📱 Páginas
- **Home**: Página de bienvenida con enlaces de registro/login
- **Register**: Formulario de registro con validaciones
- **Login**: Formulario de inicio de sesión
- **Dashboard**: Página privada con gestión completa de colección

### 🛠️ Funcionalidades del Dashboard
- ✅ Lista de objetos agrupados por categoría
- ✅ Estadísticas de la colección
- ✅ Formulario para agregar nuevos objetos
- ✅ Edición de objetos existentes
- ✅ Eliminación con confirmación
- ✅ Vista previa de imágenes
- ✅ Validaciones en tiempo real

### 🎨 Diseño
- TailwindCSS para estilos responsivos
- Componentes reutilizables con clases CSS personalizadas
- Interfaz moderna y limpia
- Adaptable a dispositivos móviles
- Animaciones y transiciones suaves

### 🔄 Gestión de Estado
- localStorage para persistencia de autenticación
- Axios con interceptores para manejo automático de JWT
- Manejo centralizado de errores de API
- Feedback visual para operaciones CRUD

## Configuración de API

El frontend está configurado para conectarse al backend en:
- **Desarrollo**: http://localhost:5000 (proxy configurado)
- **Producción**: Variable de entorno `REACT_APP_API_URL`

### Proxy Development
El `package.json` incluye:
```json
"proxy": "http://localhost:5000"
```

Esto permite hacer requests a `/api/*` que se redirigen automáticamente al backend.

## Componentes Principales

### ProtectedRoute
Protege rutas que requieren autenticación, redirige a `/login` si no hay token válido.

### Navbar
Barra de navegación que muestra diferentes opciones según el estado de autenticación.

### ItemForm
Formulario reutilizable para agregar y editar objetos con validaciones.

### ItemCard
Tarjeta para mostrar información de cada objeto con botones de edición y eliminación.

## Flujo de Autenticación

1. **Registro/Login**: Guarda token y datos de usuario en localStorage
2. **Interceptor de Axios**: Agrega automáticamente JWT a requests
3. **ProtectedRoute**: Verifica autenticación antes de mostrar páginas privadas
4. **Auto-logout**: Si el token expira, limpia datos y redirige a login

## Comandos Útiles

```bash
# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm start

# Compilar para producción
npm run build

# Ejecutar tests
npm test

# Analizar el bundle
npm run build && npx serve -s build
```

## Dependencias Principales

- **React 18**: Framework frontend
- **React Router DOM**: Enrutamiento SPA
- **Axios**: Cliente HTTP para API calls
- **TailwindCSS**: Framework de utilidades CSS
- **React Scripts**: Herramientas de desarrollo
