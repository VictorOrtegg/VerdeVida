# 🌿 VerdeVida
### Plataforma de comercio electrónico de cosmética natural y cuidado de la piel

**VerdeVida** es una plataforma de comercio electrónico desarrollada con Python y Django, enfocada en la comercialización de productos naturales y artesanales para el cuidado de la piel.

El proyecto integra funcionalidades de venta en línea, administración de productos, gestión de clientes, procesamiento de pedidos, pagos electrónicos y seguimiento logístico, con el propósito de ofrecer una experiencia de compra sencilla y una administración organizada del negocio.

---

## 📌 Descripción del proyecto

VerdeVida surge como una propuesta de negocio electrónico orientada a personas interesadas en productos de cuidado personal elaborados con ingredientes de origen natural.

La plataforma permite consultar un catálogo de productos, conocer sus características, gestionar un carrito de compras y realizar pedidos. También incorpora herramientas administrativas para el seguimiento de clientes, inventario y operaciones comerciales.

El sistema se desarrolla mediante una arquitectura basada en Django, organizada en diferentes aplicaciones que permiten separar las responsabilidades de cada módulo.

## ✨ Características principales

### 🛍️ Comercio electrónico
- Catálogo de productos naturales y artesanales.
- Clasificación de productos por categorías.
- Información detallada de cada producto.
- Búsqueda y filtros de productos.
- Carrito de compras dinámico.
- Gestión de cantidades y cupones de descuento.
- Proceso de checkout y generación de pedidos.
- Confirmación de compras.

### 💳 Integración de pagos
- Integración con Mercado Pago.
- Implementación de Checkout Pro.
- Procesamiento de pagos mediante servicios del lado del servidor.
- Configuración de credenciales de prueba (Sandbox).
- Recepción de notificaciones mediante Webhooks.
- Seguimiento del estado de las transacciones.

### 👥 Gestión de clientes (CRM)
- Administración de información de clientes.
- Registro de diagnósticos relacionados con el tipo de piel.
- Seguimiento de clientes.
- Sistema de puntos de fidelización.
- Clasificación de clientes por niveles.
- Herramientas de comunicación mediante WhatsApp.

### 📦 Gestión de la cadena de suministro (SCM)
- Seguimiento de pedidos.
- Control de etapas logísticas.
- Registro de información de envíos.
- Asignación de números de seguimiento.
- Bitácora de eventos logísticos.
- Integración con Odoo mediante XML-RPC.

### ⚙️ Administración
- Panel administrativo de Django.
- Administración de productos y categorías.
- Gestión de pedidos.
- Administración de clientes.
- Gestión de información comercial y logística.

---

## 🧰 Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje principal |
| Django | Framework de desarrollo web |
| SQLite | Base de datos de desarrollo |
| HTML5 | Estructura de las páginas |
| CSS3 | Diseño y estilos |
| JavaScript | Interactividad de la interfaz |
| Mercado Pago | Integración de pagos electrónicos |
| Odoo | Integración para operaciones SCM |
| XML-RPC | Comunicación con Odoo |
| Git y GitHub | Control de versiones y alojamiento del código |

---

## 🏗️ Arquitectura del proyecto

El sistema está organizado mediante aplicaciones independientes dentro de Django, facilitando el mantenimiento y la ampliación de sus funcionalidades.

```text
VerdeVida/
│
├── accounts/              # Gestión de cuentas de usuario
├── api/                   # Servicios y vistas de API
├── cart/                  # Carrito, pedidos y pagos
├── core/                  # Página principal y navegación
├── crm/                   # Gestión de clientes
├── scm/                   # Cadena de suministro y Odoo
├── store/                 # Catálogo y productos
│
├── templates/             # Plantillas HTML
├── static/                # Archivos estáticos
├── verde_vida_config/     # Configuración principal de Django
│
├── manage.py              # Administración del proyecto
├── populate_db.py         # Carga de datos de demostración
├── requirements.txt       # Dependencias de Python
├── .env.example           # Plantilla de variables de entorno
├── .gitignore             # Archivos excluidos de Git
└── README.md              # Documentación del proyecto
```

---

## 🚀 Instalación y ejecución

Para ejecutar VerdeVida en un entorno local, sigue estos pasos.

### 1. Clonar el repositorio

```bash
git clone https://github.com/VictorOrtegg/VerdeVida.git
```

### 2. Entrar al directorio

```bash
cd VerdeVida
```

### 3. Crear un entorno virtual

```bash
python -m venv .venv
```

Activar en Windows:

```powershell
.venv\Scripts\activate
```

### 4. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 5. Configurar variables de entorno

Crea una copia del archivo `.env.example` y nómbrala `.env`.

Configura tus propias credenciales y valores locales. Entre las variables utilizadas se encuentran:

- `DJANGO_SECRET_KEY`
- `DJANGO_DEBUG`
- `MERCADOPAGO_SANDBOX`
- `MERCADOPAGO_PUBLIC_KEY`
- `MERCADOPAGO_ACCESS_TOKEN`
- `MERCADOPAGO_WEBHOOK_SECRET`
- `ODOO_URL`
- `ODOO_DB`
- `ODOO_USER`
- `ODOO_PASSWORD`

Las credenciales de Mercado Pago y Odoo deben obtenerse y configurarse por separado. No compartas el archivo `.env`.

### 6. Aplicar migraciones

```bash
python manage.py migrate
```

### 7. Crear un usuario administrador

```bash
python manage.py createsuperuser
```

Sigue las instrucciones para definir tu propio usuario y contraseña.

### 8. Ejecutar el servidor

```bash
python manage.py runserver
```

Abre el navegador en:

http://127.0.0.1:8000/

El panel administrativo se encuentra en:

http://127.0.0.1:8000/admin/

---

## 🔐 Seguridad

Para proteger el proyecto y sus configuraciones:

- No publicar archivos `.env`.
- No compartir contraseñas, tokens ni claves privadas.
- Utilizar credenciales Sandbox durante las pruebas de Mercado Pago.
- Configurar `DEBUG=False` en producción.
- Definir correctamente los dominios permitidos y las opciones de seguridad HTTPS.
- Utilizar contraseñas seguras para las cuentas administrativas.

---

## 📚 Historial de desarrollo

El repositorio documentará la evolución de VerdeVida mediante versiones y actualizaciones registradas en GitHub.

| Versión | Descripción |
|---|---|
| v1.0.0 | Estructura inicial y funcionalidades de comercio electrónico |
| v2.0.0 | Integración de Mercado Pago y mejoras en el procesamiento de pedidos |
| Versiones posteriores | Actualizaciones, nuevas funcionalidades y optimizaciones |

El historial se actualizará conforme se incorporen las siguientes versiones del proyecto.

---

## 🎯 Objetivo

Desarrollar una plataforma de comercio electrónico funcional que permita comercializar productos naturales para el cuidado de la piel, integrando herramientas tecnológicas para la administración de ventas, clientes, pagos e inventario.

## 👨‍💻 Autores

**Víctor Manuel Ortega Morales**
**Brandon Luna Rodriguez**

Proyecto académico de desarrollo de software y comercio electrónico.

**Tecnologías principales:** Python · Django · JavaScript · SQLite · Mercado Pago · Odoo

---

## 📄 Licencia

Este proyecto se publica con fines académicos y de demostración. No se ha especificado una licencia de uso o distribución.
