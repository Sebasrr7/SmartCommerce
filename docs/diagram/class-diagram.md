# Documento de Arquitectura y Diagrama de Clases del Sistema

Este documento proporciona una análisis integral y detallado de la arquitectura de software, patrones de diseño y estructura de clases del proyecto **Car Sales API** (`backend-mono-api`).

---

## 1. Visión General de la Arquitectura

El sistema está diseñado bajo una **Arquitectura en Capas (Layered Architecture)** con separación clara de responsabilidades y modularidad orientada a dominios (**Customer**, **Products**, **Shopping**). Cada dominio mantiene límites claros para facilitar una futura migración a microservicios.

```
┌─────────────────────────────────────────────────────────┐
│              Capa de API / Controladores                │
│    (customer.js, products.js, shopping.js, auth.js)     │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│             Capa de Servicios de Negocio                │
│ (customer-service.js, products-service.js, shopping)    │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│            Capa de Acceso a Datos (Repositorios)        │
│(customer-repository.js, product-repository.js, shopping) │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│            Capa de Modelos y ODM (Mongoose)             │
│        (Customer.js, Address.js, Product.js)            │
└─────────────────────────────────────────────────────────┘
```

### Principales Patrones de Diseño Utilizados:
1. **Repository Pattern**: Aísla la lógica de consulta a la base de datos MongoDB (Mongoose) de la lógica de negocio.
2. **Service Layer Pattern**: Encapsula las reglas de negocio y transacciones de la aplicación.
3. **Domain Boundary Isolation**: Los servicios de un dominio no acceden directamente a los repositorios o modelos de otro dominio, sino a través de la interfaz pública de su `Service`.
4. **Custom Error Handling & Inheritance**: Jerarquía de errores personalizada que extiende de `Error` nativo de JavaScript para un manejo estructurado de respuestas HTTP.

---

## 2. Diagrama de Clases del Sistema (Mermaid)

El siguiente diagrama detalla la totalidad de las clases, estructuras de datos embebidas, repositorios, servicios, controladores de API y utilidades del sistema.

```mermaid
classDiagram
    %% ==========================================
    %% CAPA DE ERRORES (Error Hierarchy)
    %% ==========================================
    class Error {
        <<Built-in>>
        +string message
        +string name
        +string stack
    }

    class APIError {
        +string name
        +number statusCode
        +string description
        +constructor(name, statusCode, description)
    }

    class BadRequestError {
        +constructor(description)
    }

    class NotFoundError {
        +constructor(description)
    }

    class UnauthorizedError {
        +constructor(description)
    }

    Error <|-- APIError
    APIError <|-- BadRequestError
    APIError <|-- NotFoundError
    APIError <|-- UnauthorizedError

    %% ==========================================
    %% CAPA DE MODELOS Y ESQUEMAS (Mongoose Schemas)
    %% ==========================================
    class Address {
        +ObjectId _id
        +String street
        +String postalCode
        +String city
        +String country
        +Date createdAt
        +Date updatedAt
    }

    class Product {
        +ObjectId _id
        +String name
        +String desc
        +String type
        +String banner
        +Number price
        +Boolean available
        +Date createdAt
        +Date updatedAt
    }

    class EmbeddedProduct {
        +String _id
        +String name
        +String desc
        +String type
        +String banner
        +Number price
        +Boolean available
    }

    class CartItem {
        +EmbeddedProduct product
        +Number unit
    }

    class WishlistItem {
        +String _id
        +String name
        +String desc
        +String type
        +String banner
        +Boolean available
        +Number price
    }

    class OrderItem {
        +Object product
        +Number unit
    }

    class Order {
        +String _id
        +Number amount
        +String txnId
        +String status
        +OrderItem[] items
        +Date date
    }

    class Customer {
        +ObjectId _id
        +String email
        +String password
        +String salt
        +String phone
        +ObjectId[] address
        +CartItem[] cart
        +WishlistItem[] wishlist
        +Order[] orders
        +Date createdAt
        +Date updatedAt
        +toJSON()
    }

    Customer "1" o-- "*" Address : references
    Customer "1" *-- "*" CartItem : embeds
    Customer "1" *-- "*" WishlistItem : embeds
    Customer "1" *-- "*" Order : embeds
    CartItem "1" *-- "1" EmbeddedProduct : contains
    Order "1" *-- "*" OrderItem : contains

    %% ==========================================
    %% CAPA DE REPOSITORIOS (Data Access Layer)
    %% ==========================================
    class CustomerRepository {
        +CreateCustomer(data) Promise
        +FindCustomer(params) Promise
        +AddNewAddress(customerId, addressData) Promise
        +GetProfile(customerId) Promise
        +GetWishList(customerId) Promise
        +AddToWishlist(customerId, product) Promise
        +RemoveFromWishlist(customerId, productId) Promise
        +AddToCart(customerId, product, qty) Promise
        +RemoveFromCart(customerId, productId) Promise
        +GetCart(customerId) Promise
        +PlaceOrder(customerId, order) Promise
    }

    class ProductRepository {
        +FindAll() Promise
        +FindById(id) Promise
    }

    class ShoppingRepository {
        <<Placeholder>>
    }

    CustomerRepository ..> Customer : manipula
    CustomerRepository ..> Address : crea y asocia
    ProductRepository ..> Product : consulta

    %% ==========================================
    %% CAPA DE SERVICIOS (Business Logic Layer)
    %% ==========================================
    class CustomerService {
        -CustomerRepository repository
        +constructor()
        +SignIn(userInputs) Promise
        +SignUp(userInputs) Promise
        +AddNewAddress(id, addressData) Promise
        +GetProfile(params) Promise
        +GetShopingDetails(id) Promise
        +GetWishList(id) Promise
        +AddToWishlist(id, product) Promise
        +RemoveFromWishlist(id, productId) Promise
        +AddToCart(id, product, qty) Promise
        +RemoveFromCart(id, productId) Promise
        +GetCart(id) Promise
        +PlaceOrder(id, order) Promise
    }

    class ProductsService {
        -ProductRepository repository
        +constructor()
        +GetProducts() Promise
        +GetProductById(id) Promise
    }

    class ShoppingService {
        -CustomerService customerService
        +constructor()
        +PlaceOrder(customerId, txnId) Promise
    }

    CustomerService "1" *-- "1" CustomerRepository : encapsula
    ProductsService "1" *-- "1" ProductRepository : encapsula
    ShoppingService "1" *-- "1" CustomerService : delega operaciones

    %% ==========================================
    %% CAPA DE CONTROLADORES / RUTAS DE API
    %% ==========================================
    class CustomerAPI {
        <<Route Controller>>
        +POST /customer/signup
        +POST /customer/login
        +POST /customer/address
        +GET /customer/profile
        +GET /customer/shoping-details
        +GET /customer/wishlist
    }

    class ProductsAPI {
        <<Route Controller>>
        +GET /
        +GET /:id
        +PUT /wishlist
        +DELETE /wishlist/:id
        +PUT /cart
        +DELETE /cart/:id
    }

    class ShoppingAPI {
        <<Route Controller>>
        +POST /shopping/order/
    }

    CustomerAPI ..> CustomerService : consume
    ProductsAPI ..> ProductsService : consume
    ProductsAPI ..> CustomerService : consume
    ShoppingAPI ..> ShoppingService : consume

    %% ==========================================
    %% UTILIDADES Y MIDDLEWARES
    %% ==========================================
    class SecurityUtils {
        <<Utility Module>>
        +GenerateSalt() Promise
        +GeneratePassword(password, salt) Promise
        +ValidatePassword(entered, saved, salt) Promise
        +GenerateSignature(payload) Promise
        +FormateData(data) Object
    }

    class UserAuthMiddleware {
        <<Middleware>>
        +UserAuth(req, res, next)
    }

    CustomerService ..> SecurityUtils : utiliza
    CustomerAPI ..> UserAuthMiddleware : protegido por
    ProductsAPI ..> UserAuthMiddleware : protegido por
    ShoppingAPI ..> UserAuthMiddleware : protegido por
```

---

## 3. Desglose Detallado de los Componentes

### 3.1. Capa de Modelos (Mongoose Schemas & Data Structures)

- **`Customer` (`src/database/models/Customer.js`)**: Entidad principal que almacena las credenciales, teléfono, referencias a direcciones (`address`), y estructuras embebidas de `cart`, `wishlist` y `orders`.
  - **`toJSON`**: Método de transformación para excluir la contraseña (`password`), la sal (`salt`) y la versión de documento (`__v`) al serializar a JSON.
- **`Address` (`src/database/models/Address.js`)**: Almacena las direcciones físicas registradas por los clientes (`street`, `postalCode`, `city`, `country`).
- **`Product` (`src/database/models/Product.js`)**: Representa los vehículos en el catálogo (`name`, `desc`, `type`, `banner`, `price`, `available`).

---

### 3.2. Capa de Repositorios (Data Access)

- **`CustomerRepository` (`src/database/repository/customer-repository.js`)**:
  - Implementa la persistencia de clientes, gestión de direcciones, actualización de carrito, wishlist y persistencia de órdenes en el arreglo `orders` del documento cliente.
- **`ProductRepository` (`src/database/repository/product-repository.js`)**:
  - Encargado de consultas de lectura sobre la colección de productos (`FindAll`, `FindById`).
- **`ShoppingRepository` (`src/database/repository/shopping-repository.js`)**:
  - Repositorio marcador de posición (*placeholder*) destinado a futuras migraciones donde el dominio de compras tenga su propia colección independiente.

---

### 3.3. Capa de Servicios (Business Logic)

- **`CustomerService` (`src/database/services/customer-service.js`)**:
  - Administra el flujo de registro (`SignUp`) e inicio de sesión (`SignIn`) integrando utilidades de hash (bcrypt) y firma JWT.
  - Ofrece operaciones para la gestión del perfil, direcciones, carrito y órdenes.
- **`ProductsService` (`src/database/services/products-service.js`)**:
  - Procesa la obtención de productos del catálogo y agrupa las categorías únicas extraídas de los vehículos disponibles.
- **`ShoppingService` (`src/database/services/shopping-service.js`)**:
  - Coordina la creación de órdenes (`PlaceOrder`). Calcula el monto total a partir de los ítems del carrito traídos mediante `CustomerService.GetCart` y delega la confirmación a `CustomerService.PlaceOrder`.

---

### 3.4. Manejo de Errores y Utilidades

- **`APIError` y subclases (`src/utils/app-errors.js`)**:
  - Ofrece excepciones fuertemente tipadas: `BadRequestError` (400), `UnauthorizedError` (401), y `NotFoundError` (404).
- **`SecurityUtils` (`src/utils/index.js`)**:
  - Funciones utilitarias para encriptación de contraseñas (`GenerateSalt`, `GeneratePassword`, `ValidatePassword`), generación de tokens JWT (`GenerateSignature`), y empaquetado estandarizado de respuestas (`FormateData`).
- **`UserAuthMiddleware` (`src/api/middlewares/auth.js`)**:
  - Middleware encargado de la inspección del token Bearer JWT en las cabeceras HTTP de solicitudes protegidas.

---

## 4. Matriz de Trazabilidad entre Capas

| Módulo / Endpoint | Controladores (`src/api/`) | Servicio Usado | Repositorio Usado | Modelo de Datos Principal |
|---|---|---|---|---|
| **Registro** | `POST /customer/signup` | `CustomerService.SignUp` | `CustomerRepository.CreateCustomer` | `CustomerModel` |
| **Login** | `POST /customer/login` | `CustomerService.SignIn` | `CustomerRepository.FindCustomer` | `CustomerModel` |
| **Direcciones** | `POST /customer/address` | `CustomerService.AddNewAddress` | `CustomerRepository.AddNewAddress` | `CustomerModel`, `AddressModel` |
| **Perfil** | `GET /customer/profile` | `CustomerService.GetProfile` | `CustomerRepository.GetProfile` | `CustomerModel` |
| **Catálogo** | `GET /` | `ProductsService.GetProducts` | `ProductRepository.FindAll` | `ProductModel` |
| **Detalle Producto**| `GET /:id` | `ProductsService.GetProductById` | `ProductRepository.FindById` | `ProductModel` |
| **Agregar Wishlist**| `PUT /wishlist` | `CustomerService.AddToWishlist` | `CustomerRepository.AddToWishlist` | `CustomerModel` |
| **Agregar Carrito** | `PUT /cart` | `CustomerService.AddToCart` | `CustomerRepository.AddToCart` | `CustomerModel` |
| **Realizar Pedido** | `POST /shopping/order/` | `ShoppingService.PlaceOrder` | `CustomerRepository.PlaceOrder` (vía `CustomerService`) | `CustomerModel` |

---
*Documentación generada automáticamente por análisis estático del proyecto.*
