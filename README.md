# API de Gestión Financiera Personal

Una API RESTful completa para la gestión de finanzas personales, construida con Node.js, Express y MongoDB. Permite a los usuarios administrar cuentas bancarias, realizar seguimiento de transacciones (ingresos y egresos), y organizar gastos por categorías.

## 📋 Tabla de Contenidos

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Requisitos Previos](#requisitos-previos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Uso](#uso)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [API Endpoints](#api-endpoints)
- [Modelos de Datos](#modelos-de-datos)
- [Planes de Usuario](#planes-de-usuario)
- [Seguridad](#seguridad)
- [Despliegue](#despliegue)

## ✨ Características

- 🔐 **Autenticación y Autorización**: Sistema completo con JWT
- 💰 **Gestión de Cuentas**: Múltiples cuentas con diferentes monedas (UYU, USD)
- 📊 **Transacciones**: Registro de ingresos y egresos
- 🏷️ **Categorización**: Organiza transacciones por categorías personalizadas
- 👤 **Planes de Usuario**: Sistema de planes Plus y Premium con límites diferenciados
- 🔒 **Rate Limiting**: Protección contra abuso de API
- ✅ **Validación de Datos**: Validación robusta con Joi
- 🌐 **CORS**: Configuración de seguridad para peticiones cruzadas
- 🚀 **Despliegue Vercel**: Configuración lista para producción

## 🛠️ Tecnologías

- **Runtime**: Node.js
- **Framework**: Express 5.x
- **Base de Datos**: MongoDB + Mongoose
- **Autenticación**: JWT (jsonwebtoken)
- **Encriptación**: bcryptjs
- **Validación**: Joi
- **Rate Limiting**: express-rate-limit
- **Variables de Entorno**: dotenv
- **CORS**: cors

## 📦 Requisitos Previos

- Node.js (v14 o superior)
- MongoDB (local o Atlas)
- npm o yarn

## 🚀 Instalación

1. **Clonar el repositorio**
```bash
git clone <url-del-repositorio>
cd Obligatorio-main
```

2. **Instalar dependencias**
```bash
npm install
```

3. **Configurar variables de entorno**

Crear un archivo `.env` en la raíz del proyecto:

```env
MONGO_URI_DEV=mongodb://localhost:27017/tu-base-de-datos
JWT_SECRET=tu-secreto-super-seguro
NODE_ENV=development
JWT_EXPIRES_IN=1d
```

## ⚙️ Configuración

### Base de Datos

La configuración de MongoDB se encuentra en `v1/config/db.js`. Asegúrate de tener MongoDB corriendo localmente o configura la URI de MongoDB Atlas en el archivo `.env`.

### Rate Limiting

La API está configurada con límite de 100 peticiones por ventana de 30 segundos por IP. Puedes modificar estos valores en `v1/app.js`.

## 💻 Uso

### Desarrollo

```bash
npm run dev
```

El servidor se iniciará en `http://localhost:3000` con recarga automática mediante nodemon.

### Producción

```bash
npm start
```

## 📁 Estructura del Proyecto

```
Obligatorio-main/
├── api/
│   └── index.js              # Punto de entrada para Vercel
├── v1/
│   ├── app.js                # Configuración de Express
│   ├── index.js              # Enrutador principal
│   ├── config/
│   │   └── db.js             # Configuración de MongoDB
│   ├── controllers/          # Controladores de lógica de negocio
│   │   ├── auth.controller.js
│   │   ├── categorias.controller.js
│   │   ├── cuentas.controller.js
│   │   ├── transacciones.controller.js
│   │   └── usuario.controller.js
│   ├── data/                 # Constantes y datos estáticos
│   │   ├── transacciones.data.js
│   │   └── usuarios.data.js
│   ├── middlewares/          # Middlewares personalizados
│   │   ├── auth.middleware.js
│   │   ├── error.middleware.js
│   │   ├── notFound.middleware.js
│   │   ├── validateBody.middleware.js
│   │   └── verificarPlan.middleware.js
│   ├── models/               # Modelos de Mongoose
│   │   ├── categoria.model.js
│   │   ├── cuenta.model.js
│   │   ├── transaccion.model.js
│   │   └── usuario.model.js
│   ├── routes/               # Definición de rutas
│   │   ├── auth.routes.js
│   │   ├── categorias.routes.js
│   │   ├── cuentas.routes.js
│   │   ├── transacciones.routes.js
│   │   └── usuario.routes.js
│   ├── services/             # Lógica de negocio
│   │   ├── auth.services.js
│   │   ├── categorias.services.js
│   │   ├── cuentas.services.js
│   │   ├── transacciones.services.js
│   │   └── usuarios.services.js
│   └── validators/           # Esquemas de validación Joi
│       ├── auth.validator.js
│       ├── cuentas.validator.js
│       └── transacciones.validator.js
├── server.js                 # Punto de entrada principal
├── vercel.json              # Configuración de Vercel
└── package.json
```

## 🌐 API Endpoints

### Autenticación

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/v1/auth/register` | Registrar nuevo usuario | No |
| POST | `/v1/auth/login` | Iniciar sesión | No |

**Ejemplo de Registro:**
```json
POST /v1/auth/register
{
  "username": "usuario123",
  "email": "usuario@example.com",
  "password": "contraseña123",
  "plan": "plus"
}
```

**Ejemplo de Login:**
```json
POST /v1/auth/login
{
  "username": "usuario123",
  "password": "contraseña123"
}
```

### Cuentas

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/v1/cuenta/crear` | Crear nueva cuenta | Sí |
| GET | `/v1/cuenta/:cuentaId` | Obtener cuenta por ID | Sí |
| GET | `/v1/cuenta/total-ingresos/:cuentaId` | Total de ingresos | Sí |
| GET | `/v1/cuenta/total-egresos/:cuentaId` | Total de egresos | Sí |

**Ejemplo de Crear Cuenta:**
```json
POST /v1/cuenta/crear
Headers: { "Authorization": "Bearer <token>" }
{
  "nombre": "Cuenta Principal",
  "moneda": "UYU"
}
```

### Transacciones

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/v1/transaccion/crear` | Crear transacción | Sí |
| GET | `/v1/transaccion/recientes/:cuentaId` | Transacciones recientes | Sí |
| GET | `/v1/transaccion/obtener/:transaccionId` | Obtener por ID | Sí |
| PUT | `/v1/transaccion/modificar/:transaccionId` | Modificar transacción | Sí |
| DELETE | `/v1/transaccion/eliminar/:transaccionId` | Eliminar transacción | Sí |
| GET | `/v1/transaccion/filtrar` | Filtrar transacciones | Sí |

**Ejemplo de Crear Transacción:**
```json
POST /v1/transaccion/crear
Headers: { "Authorization": "Bearer <token>" }
{
  "cuentaId": "60d5ec49f1b2c8b1f8c3a1b2",
  "tipo": "ingreso",
  "monto": 5000,
  "descripcion": "Salario mensual",
  "categoria": "60d5ec49f1b2c8b1f8c3a1b3"
}
```

### Categorías

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/v1/categoria` | Crear categoría | Sí |
| GET | `/v1/categoria` | Listar categorías | Sí |
| PUT | `/v1/categoria/:categoriaId` | Modificar categoría | Sí |
| DELETE | `/v1/categoria/:categoriaId` | Eliminar categoría | Sí |

### Usuario

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| GET | `/v1/usuario/perfil` | Obtener perfil | Sí |
| PUT | `/v1/usuario/actualizar` | Actualizar perfil | Sí |

## 📊 Modelos de Datos

### Usuario
```javascript
{
  username: String (único, requerido),
  password: String (hasheado, requerido),
  email: String (requerido),
  plan: String (plus/premium, default: plus),
  cuentas: [ObjectId] (ref: Cuenta),
  categorias: [ObjectId] (ref: Categoria),
  cantidadTransacciones: Number (default: 0)
}
```

### Cuenta
```javascript
{
  userId: ObjectId (ref: Usuario),
  moneda: String (UYU/USD, requerido),
  transacciones: [ObjectId] (ref: Transaccion),
  saldo: Number (default: 0),
  nombre: String (requerido)
}
```

### Transacción
```javascript
{
  userId: ObjectId (ref: Usuario, requerido),
  cuentaId: ObjectId (ref: Cuenta),
  tipo: String (ingreso/egreso, requerido),
  fecha: Date (default: now, requerido),
  monto: Number (min: 1, requerido),
  descripcion: String (max: 140 caracteres),
  categoria: ObjectId (ref: Categoria)
}
```

### Categoría
```javascript
{
  userId: ObjectId (ref: Usuario),
  nombre: String (requerido),
  tipo: String (ingreso/egreso)
}
```

## 💎 Planes de Usuario

### Plan Plus (Gratuito)
- Máximo 10 transacciones
- Todas las funcionalidades básicas
- Categorías ilimitadas

### Plan Premium
- Transacciones ilimitadas
- Todas las funcionalidades avanzadas
- Sin restricciones

## 🔒 Seguridad

### Características de Seguridad Implementadas

1. **Autenticación JWT**: Tokens seguros para autenticación de usuarios
2. **Hashing de Contraseñas**: Uso de bcryptjs para encriptar contraseñas
3. **Rate Limiting**: Límite de 100 peticiones por 30 segundos
4. **Validación de Datos**: Validación exhaustiva con Joi en todos los endpoints
5. **CORS**: Configurado para permitir solo orígenes específicos
6. **Middleware de Autorización**: Verificación de permisos en rutas protegidas

### Headers Requeridos

Para endpoints protegidos, incluir el token JWT:

```
Authorization: Bearer <tu-token-jwt>
```

## 🚀 Despliegue

### Vercel

El proyecto está configurado para desplegarse en Vercel. El archivo `vercel.json` ya está incluido.

```bash
npm install -g vercel
vercel
```

### Variables de Entorno en Producción

Asegúrate de configurar en Vercel:
- `MONGODB_URI`: URI de MongoDB Atlas
- `JWT_SECRET`: Secreto para JWT
- `NODE_ENV`: production

## 📝 Notas Adicionales

### Monedas Soportadas
- UYU (Peso Uruguayo)
- USD (Dólar Estadounidense)

### Tipos de Transacción
- `ingreso`: Entrada de dinero
- `egreso`: Salida de dinero

### Limitaciones
- Descripción de transacción: máximo 140 caracteres
- Monto mínimo: 1
- Plan Plus: máximo 10 transacciones

## 🤝 Contribución

Para contribuir al proyecto:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

## 📄 Licencia

ISC

## 👥 Autor

Proyecto desarrollado como parte de un obligatorio académico.

---

**Nota**: Este es un proyecto educativo. Para uso en producción, considera implementar características adicionales de seguridad y escalabilidad.
