# API REST - Gestión de Productos y Proveedores

<p align="center">
  <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="300" alt="Laravel Logo">
</p>

<p align="center">
  <strong>API RESTful completa para la gestión de productos y proveedores</strong>
</p>

---

## 📋 Descripción del Proyecto

Este proyecto es una API REST desarrollada con **Laravel 11** que proporciona endpoints para gestionar productos y proveedores. Incluye validación de datos, autenticación con Sanctum y una base de datos SQLite estructurada.

### Características Principales

- ✅ **CRUD Completo** de Productos y Proveedores
- ✅ **Validación de Datos** robuста en todas las operaciones
- ✅ **Autenticación** con Laravel Sanctum
- ✅ **Base de Datos** con migraciones incluidas
- ✅ **Seeders** para datos de prueba
- ✅ **Endpoints RESTful** bien estructurados
- ✅ **Respuestas JSON** consistentes

---

## 🚀 Requisitos Previos

- PHP 8.2 o superior
- Composer
- SQLite (incluido)
- Node.js y npm (para assets)

---

## 📦 Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/Yosefhxh/Laravel-app.git
cd Laravel-app
```

### 2. Instalar Dependencias

```bash
composer install
npm install
npm run build
```

### 3. Configurar Archivo .env

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Ejecutar Migraciones y Seeders

```bash
php artisan migrate
php artisan db:seed
```

### 5. Iniciar el Servidor

```bash
php artisan serve
```

La API estará disponible en `http://localhost:8000`

---

## 📚 Endpoints Disponibles

### Productos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/products` | Obtener todos los productos activos |
| `POST` | `/api/products` | Crear un nuevo producto |
| `GET` | `/api/products/{id}` | Obtener un producto específico |
| `PUT` | `/api/products/{id}` | Actualizar un producto |
| `DELETE` | `/api/products/{id}` | Eliminar un producto |

### Proveedores

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/providers` | Obtener todos los proveedores activos |
| `POST` | `/api/providers` | Crear un nuevo proveedor |
| `GET` | `/api/providers/{id}` | Obtener un proveedor específico |
| `PUT` | `/api/providers/{id}` | Actualizar un proveedor |
| `DELETE` | `/api/providers/{id}` | Eliminar un proveedor |

### Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/user` | Obtener usuario autenticado |
| `GET` | `/api/health` | Verificar estado de la API |

---

## 📊 Estructura de la Base de Datos

### Tabla: Products

```sql
- id: ID único
- name: Nombre del producto
- description: Descripción
- price: Precio
- stock: Cantidad en stock
- is_active: Estado del producto
- timestamps: created_at, updated_at
```

### Tabla: Providers

```sql
- id: ID único
- name: Nombre del proveedor
- rfc: RFC o identificador fiscal
- contact_name: Nombre del contacto
- email: Correo electrónico
- phone: Teléfono
- address: Dirección
- website: Sitio web (opcional)
- is_active: Estado del proveedor
- timestamps: created_at, updated_at
```

---

## 🔐 Autenticación

Este proyecto utiliza **Laravel Sanctum** para autenticación basada en tokens. 

Para usar endpoints protegidos, incluye el header:
```
Authorization: Bearer {token}
```

---

## 📝 Ejemplos de Uso

### Obtener todos los productos

```bash
curl -X GET "http://localhost:8000/api/products" \
  -H "Accept: application/json"
```

### Crear un nuevo producto

```bash
curl -X POST "http://localhost:8000/api/products" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laptop",
    "description": "Laptop de alta performance",
    "price": 1500.00,
    "stock": 10
  }'
```

### Obtener un proveedor específico

```bash
curl -X GET "http://localhost:8000/api/providers/1" \
  -H "Accept: application/json"
```

---

## 🏗️ Estructura del Proyecto

```
app/
├── Http/
│   └── Controllers/
│       └── API/
│           ├── ProductController.php
│           └── ProvidersController.php
└── Models/
    ├── Product.php
    └── Providers.php

database/
├── migrations/
├── seeders/
│   ├── ProductSeeder.php
│   └── ProviderSeeder.php
└── database.sqlite

routes/
└── api.php

config/
└── sanctum.php
```

---

## 🛠️ Tecnologías Utilizadas

- **Laravel 11** - Framework web PHP
- **Sanctum** - Autenticación API
- **Eloquent ORM** - Gestión de base de datos
- **SQLite** - Base de datos
- **Vite** - Build tool para assets

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver archivo LICENSE para más detalles.

---

## 👤 Autor

Creado como proyecto educativo para la gestión de productos y proveedores.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, crea un fork del proyecto y envía tus cambios mediante un pull request.

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
