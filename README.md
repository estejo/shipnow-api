# ShipNow API

API RESTful desarrollada en Node.js y Express para la gestión de usuarios, pedidos, entregas y generación de datos simulados (mocks) en la plataforma ShipNow.



## Requisitos Previos

- Node.js (v18.0.0 o superior)
- MongoDB (Instancia local o cluster de MongoDB Atlas)
- npm o yarn

---

## Instalación y Configuración

1. Clonar el repositorio e instalar dependencias:
   ```bash
   npm install


## **Justificación Arquitectónica: Separación de Capas (Service vs. Repository) **
En este proyecto se implementó el patrón de diseño en capas desacoplando explícitamente la Capa de Servicio (Service) de la Capa de Repositorio (Repository). Esta decisión responde a los siguientes principios de diseño de software:

***1. Capa de Repositorio (src/repositories/)**
a. Responsabilidad Única: Se encarga de la abstracción y el acceso directo al mecanismo de persistencia (MongoDB a través de Mongoose).

b. Aislamiento de la Base de Datos: Los repositorios concentran todas las consultas (find, create, findById, updateOne, etc.). Si en el futuro se cambia el motor de base de datos (por ejemplo, de MongoDB a PostgreSQL), únicamente se modifican los repositorios sin alterar la lógica de negocio.

**2. Capa de Servicio (src/services/)**
a. Lógica de Negocio y Orquestación: Modela las reglas operativas de la aplicación. Realiza validaciones complejas, maneja la lógica interna de dominio, orquesta múltiples llamadas a repositorios y lanza errores personalizados de negocio (CustomError).

b. Reutilización y Desacoplamiento: Al no estar atada a Mongoose ni a los objetos de solicitud HTTP (req, res), la lógica de negocio se vuelve independiente y fácil de probar de forma aislada mediante pruebas unitarias.

**Beneficios Principales**
* Mantenibilidad: Cambios en la persistencia no afectan la lógica de negocio ni las rutas.

* Testeabilidad: Facilita el uso de mocks o stubs de los repositorios durante las pruebas unitarias del servicio.

* Escalabilidad: Permite organizar y hacer crecer el código de manera limpia a medida que se incorporan nuevas funcionalidades al sistema.