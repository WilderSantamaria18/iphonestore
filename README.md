# iPhone Store - Sistema de Gestión de Tienda

## Descripción
Sistema de gestión para tienda de iPhones desarrollado con Spring Boot. Incluye funcionalidades para la gestión de productos, clientes, pedidos, proveedores y usuarios.

## Características

### Módulos Principales
- **Gestión de Productos**: CRUD completo para productos iPhone
- **Gestión de Clientes**: Registro y administración de clientes
- **Gestión de Pedidos**: Creación, edición y anulación de pedidos
- **Gestión de Proveedores**: Administración de proveedores
- **Gestión de Usuarios**: Sistema de usuarios con roles
- **Comprobantes**: Generación de comprobantes y tickets
- **Sistema de Login**: Autenticación y autorización

### Tecnologías Utilizadas
- **Backend**: Spring Boot 3.x
- **Base de Datos**: MySQL
- **Frontend**: Thymeleaf, HTML, CSS
- **Seguridad**: Spring Security
- **Build Tool**: Maven
- **Java**: JDK 17+

## Requisitos Previos
- Java JDK 17 o superior
- MySQL 8.0 o superior
- Maven 3.6 o superior

## Instalación y Configuración

### 1. Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/iphone-store.git
cd iphone-store
```

### 2. Configurar la base de datos
1. Crear una base de datos MySQL llamada `iphone_store`
2. Ejecutar el script SQL incluido: `iphone_store.sql`
3. Configurar las credenciales en `application.properties`

### 3. Configuración de application.properties
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/iphone_store
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
```

### 4. Compilar y ejecutar
```bash
# Compilar el proyecto
mvn clean package -DskipTests

# Ejecutar la aplicación
mvn spring-boot:run
```

O usar los scripts incluidos:
- Windows: `run_spring.bat` o `run-spring-boot.ps1`

### 5. Acceder a la aplicación
- URL: http://localhost:8080
- Usuario por defecto: Verificar en la base de datos

## Estructura del Proyecto

```
src/
├── main/
│   ├── java/com/idat/continua2/demo/
│   │   ├── Controller/          # Controladores REST
│   │   ├── Service/             # Lógica de negocio
│   │   ├── Impl/               # Implementaciones de servicios
│   │   ├── Repository/         # Repositorios JPA
│   │   ├── model/              # Entidades JPA
│   │   ├── config/             # Configuraciones
│   │   └── util/               # Utilidades
│   └── resources/
│       ├── templates/          # Plantillas Thymeleaf
│       ├── static/            # Archivos estáticos (CSS, JS)
│       └── application.properties
└── test/                      # Pruebas unitarias
```

## Funcionalidades Principales

### Gestión de Productos
- Listar todos los productos
- Crear nuevos productos
- Editar productos existentes
- Eliminar productos

### Gestión de Pedidos
- Crear pedidos con múltiples productos
- Editar pedidos pendientes
- Anular pedidos
- Ver detalles de pedidos

### Sistema de Comprobantes
- Generación automática de comprobantes
- Visualización de detalles
- Impresión de tickets

## Scripts de Utilidad
- `run_spring.bat`: Script para Windows (CMD)
- `run-spring-boot.ps1`: Script para PowerShell
- `iphone_store.sql`: Script de base de datos

## Documentación Adicional
- Ver `TRANSACCIONES_PEDIDO_DOCUMENTACION.md` para detalles sobre transacciones de pedidos

## Contribuir
1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para detalles.

## Contacto
- Desarrollador: [WILDER SANTAMARIA OLIVOS]
- Email: [wildersantamaria14@gmail.com]
- GitHub: [WilderSAantamaria18]

## Historial de Versiones
- **v1.0.0** - Versión inicial con funcionalidades básicas de gestión
