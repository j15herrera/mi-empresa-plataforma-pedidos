# 🚀 Plataforma de Pedidos SaaS

Una plataforma completa de pedidos con soporte para múltiples tipos de negocios (E-commerce, Restaurantes, B2B) con dos roles principales: **Compradores** y **Repartidores**.

## 📋 Características

- ✅ Catálogo de productos dinámico
- ✅ Carrito de compras en tiempo real
- ✅ Sistema completo de pedidos
- ✅ Gestión de usuarios (Comprador/Repartidor)
- ✅ Mapa en tiempo real con ubicación de repartidores
- ✅ Sistema de pagos integrado
- ✅ Seguimiento de pedidos en tiempo real
- ✅ Panel administrativo completo
- ✅ Escalable para miles de usuarios
- ✅ SaaS multi-tenant

## 🛠 Stack Tecnológico

### Backend
- **Node.js** con NestJS
- **PostgreSQL** como base de datos
- **JWT** para autenticación
- **Socket.io** para tiempo real
- **Stripe/PayPal** para pagos
- **Google Maps API** para geolocalización
- **Redis** para caché

### Frontend
- **React** 18+
- **Redux Toolkit** para estado
- **Leaflet/Google Maps** para mapas
- **Tailwind CSS** para estilos
- **Axios** para API calls
- **React Router** para navegación

### Infraestructura
- **Docker** y Docker Compose
- **Nginx** como reverse proxy
- **PostgreSQL** como base de datos
- **Redis** para caché y sesiones

## 📁 Estructura del Proyecto

```
mi-empresa-plataforma-pedidos/
├── backend/                      # API NestJS
│   ├── src/
│   │   ├── auth/                 # Autenticación y JWT
│   │   ├── users/                # Gestión de usuarios
│   │   ├── products/             # Catálogo de productos
│   │   ├── orders/               # Sistema de pedidos
│   │   ├── payments/             # Sistema de pagos
│   │   ├── deliveries/           # Gestión de entregas
│   │   ├── locations/            # Geolocalización en tiempo real
│   │   ├── notifications/        # Sistema de notificaciones
│   │   ├── reviews/              # Reseñas y calificaciones
│   │   ├── admin/                # Panel administrativo
│   │   └── common/               # Utilidades comunes
│   ├── package.json
│   ├── .env.example
│   └── Dockerfile
├── frontend/                     # Aplicación React
│   ├── public/
│   ├── src/
│   │   ├── components/           # Componentes reutilizables
│   │   ├── pages/                # Páginas principales
│   │   ├── features/             # Redux slices
│   │   ├── services/             # Servicios API
│   │   ├── hooks/                # Hooks personalizados
│   │   ├── styles/               # Estilos globales
│   │   ├── utils/                # Funciones auxiliares
│   │   └── App.jsx
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml            # Orquestación de servicios
├── .env.example                  # Variables de entorno ejemplo
├── .gitignore
└── docs/                         # Documentación
    ├── API.md
    ├── SETUP.md
    └── ARCHITECTURE.md
```

## 🚀 Inicio Rápido

### Con Docker (Recomendado)
```bash
# Clonar repositorio
git clone https://github.com/j15herrera/mi-empresa-plataforma-pedidos.git
cd mi-empresa-plataforma-pedidos

# Copiar variables de entorno
cp .env.example .env

# Iniciar servicios
docker-compose up -d

# Backend: http://localhost:3001
# Frontend: http://localhost:3000
# Base de datos: localhost:5432
```

### Sin Docker
```bash
# Backend
cd backend
npm install
npm run start:dev

# Frontend (en otra terminal)
cd frontend
npm install
npm start
```

## 👥 Roles de Usuario

### 1. Comprador
- ✅ Crear cuenta y perfil
- ✅ Explorar catálogo de productos
- ✅ Filtrar por categoría y precio
- ✅ Agregar productos al carrito
- ✅ Realizar pedidos
- ✅ Múltiples métodos de pago
- ✅ Rastrear pedidos en tiempo real
- ✅ Ver historial de pedidos
- ✅ Calificar servicios y productos
- ✅ Gestionar direcciones de envío

### 2. Repartidor
- ✅ Crear cuenta y validación
- ✅ Ver pedidos disponibles
- ✅ Aceptar/Rechazar pedidos
- ✅ Ruta optimizada en mapa
- ✅ Actualizar estado de entrega
- ✅ Comunicación con compradores
- ✅ Historial de entregas
- ✅ Calificaciones y ganancias
- ✅ Disponibilidad on/off

## 🔐 Seguridad

- 🔒 Autenticación JWT con refresh tokens
- 🔒 Encriptación de contraseñas (bcrypt)
- 🔒 CORS configurado
- 🔒 Rate limiting por IP
- 🔒 Validación de entrada (DTO)
- 🔒 HTTPS en producción
- 🔒 Sanitización de datos
- 🔒 Autorización por roles

## 📊 Base de Datos (PostgreSQL)

### Tablas principales
- **users** - Usuarios (Compradores/Repartidores)
- **products** - Catálogo de productos
- **categories** - Categorías de productos
- **orders** - Pedidos
- **order_items** - Items dentro de pedidos
- **payments** - Historial de pagos
- **deliveries** - Entregas
- **locations** - Ubicaciones en tiempo real
- **reviews** - Reseñas y calificaciones
- **carts** - Carrito de compras
- **addresses** - Direcciones de usuario

## 🔄 Flujo Principal de un Pedido

```
1. Comprador explora productos → 2. Agrega al carrito →
3. Realiza pedido → 4. Sistema procesa pago →
5. Repartidor acepta pedido → 6. Mapa muestra ubicación en tiempo real →
7. Comprador recibe notificaciones → 8. Repartidor completa entrega →
9. Ambos se califican mutuamente
```

## 🌐 Variables de Entorno (.env)

```env
# Backend
DATABASE_URL=postgresql://user:password@localhost:5432/plataforma_pedidos
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRATION=24h
PORT=3001

# Frontend
REACT_APP_API_URL=http://localhost:3001
REACT_APP_GOOGLE_MAPS_KEY=your_google_maps_key

# Pagos
STRIPE_PUBLIC_KEY=your_stripe_public_key
STRIPE_SECRET_KEY=your_stripe_secret_key

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
```

## 📚 Documentación

Ver carpeta `docs/` para:
- **SETUP.md** - Guía de instalación detallada
- **API.md** - Documentación de endpoints
- **ARCHITECTURE.md** - Arquitectura del sistema

## 🚢 Deployment

### Heroku
```bash
git push heroku main
```

### AWS/DigitalOcean
- Docker Compose ready
- Nginx configuration included

### GCP/Azure
- Cloud SQL support
- Docker images available

## 📈 Escalabilidad

- ✅ Base de datos normalizada
- ✅ Índices optimizados
- ✅ Caché con Redis
- ✅ API stateless
- ✅ Load balancing ready
- ✅ Microservicios listos

## 📝 Licencia

MIT

## 👨‍💻 Autor

J15 Herrera - 2024

## 🤝 Contribuir

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/amazing-feature`)
3. Commit tus cambios (`git commit -m 'Add amazing feature'`)
4. Push a la rama (`git push origin feature/amazing-feature`)
5. Abre un Pull Request
