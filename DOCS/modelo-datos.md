Trabajo Práctico: Diseño del Modelo de Datos
Proyecto: Vivero Fuji Garden Center
Base de datos: MongoDB
1. Elección del dominio
La aplicación consiste en un sistema de gestión y consulta de productos para el vivero Fuji Garden Center. Permite visualizar un catálogo de plantas, árboles y accesorios de jardinería. También permite que los administradores gestionen los productos y sus respectivas categorías.
El sistema contará con dos tipos de usuarios:
•	Administrador: puede agregar, modificar y eliminar productos y categorías.
•	Cliente: puede consultar el catálogo y visualizar la información de los productos.
Las tres entidades principales del sistema son:
•	Usuarios: almacena los datos de las personas que utilizan la aplicación y sus respectivos roles.
•	Productos: almacena los artículos que ofrece el vivero.
•	Categorías: permite clasificar los productos según su tipo.
2. Diagrama del modelo de datos
2.1. Colección Usuarios
Campo														Tipo de dato											Descripción
_id														ObjectId											Identificador único del usuario.
nombre														String											Nombre completo.
email														String											Correo electrónico.
password														String											Contraseña del usuario almacenada mediante hash.
rol														String											Rol del usuario: admin o cliente.
activo														Boolean											Indica si la cuenta está activa.
fechaRegistro														Date											Fecha de registro.


2.2. Colección Categorías
Campo									Tipo de dato												Descripción
_id									ObjectId												Identificador único de la categoría.
nombre									String												Nombre de la categoría.
descripcion									String												Descripción de la categoría.
activa									Boolean												Indica si la categoría está disponible.
Las categorías utilizadas serán:
•	Plantas ornamentales.
•	Árboles.
•	Macetas y accesorios.
2.3. Colección Productos
Campo											Tipo de dato												Descripción
_id											ObjectId												Identificador único del producto.
nombre											String												Nombre del producto.
descripcion											String												Descripción del producto.
precio											Number												Precio de venta.
stock											Number												Cantidad de unidades disponibles.
disponible											Boolean												Indica si el producto está disponible.
imagen											String												Ruta o URL de la imagen.
categoriaId											ObjectId												Referencia a la colección Categorías.
creadoPor											ObjectId												Referencia al usuario que registró el producto.
detalles											Object												Información adicional del producto.
etiquetas											Array												Lista de características del producto.
fechaAlta											Date												Fecha de incorporación al catálogo.
El campo categoriaId permite relacionar cada producto con su categoría correspondiente.
El campo creadoPor permite identificar al usuario que registró el producto.
El campo detalles almacena información adicional que puede variar según el tipo de producto. Por ejemplo, en una planta puede contener información sobre iluminación y riego, mientras que en una maceta puede indicar el material y el uso recomendado.
2.4. Diagrama de relaciones
erDiagram
    USUARIOS ||--o{ PRODUCTOS : crea
    CATEGORIAS ||--o{ PRODUCTOS : clasifica

    USUARIOS {
        ObjectId _id
        String nombre
        String email
        String password
        String rol
        Boolean activo
        Date fechaRegistro
    }

    CATEGORIAS {
        ObjectId _id
        String nombre
        String descripcion
        Boolean activa
    }

    PRODUCTOS {
        ObjectId _id
        String nombre
        String descripcion
        Number precio
        Number stock
        Boolean disponible
        String imagen
        ObjectId categoriaId
        ObjectId creadoPor
        Object detalles
        Array etiquetas
        Date fechaAlta
    }
2.5. Relaciones entre las colecciones
Categorías y Productos (1:N)
Una categoría puede contener varios productos, mientras que cada producto pertenece a una sola categoría.
Usuarios y Productos (1:N)
Un usuario administrador puede registrar varios productos dentro del sistema. Cada producto tiene asociado al usuario que lo creó.
3. Justificación de embeber vs. referenciar
En el diseño de la base de datos se decidió utilizar referencias para relacionar las colecciones.
3.1. Referencia entre Productos y Categorías
La colección Categorías se mantiene separada de Productos porque una misma categoría puede ser utilizada por muchos productos.
Si las categorías estuvieran embebidas dentro de cada producto, se repetiría información innecesariamente.
Al utilizar referencias mediante ObjectId, cada producto almacena únicamente el identificador de su categoría.
3.2. Referencia entre Usuarios y Productos
Los usuarios también se almacenan en una colección independiente porque contienen información propia, como nombre, correo electrónico, contraseña y rol.
3.3. Datos embebidos en Productos
Se decidió embeber el campo detalles dentro de Productos porque la información adicional pertenece exclusivamente a cada artículo y no necesita ser compartida con otros documentos.
4. Índices propuestos
Se proponen los siguientes índices para mejorar el rendimiento de las consultas y evitar la duplicación de datos.


Colección										Campo										Tipo de índice	Justificación
Usuarios										email										Único	Evita que dos usuarios se registren con el mismo correo electrónico.
Productos										categoriaId										Normal	Permite filtrar rápidamente los productos por categoría.
Productos										creadoPor										Normal	Facilita consultar los productos registrados por un administrador.
Productos										nombre										Normal	Mejora las búsquedas de productos por nombre.
Productos										disponible										Normal	Facilita obtener los productos disponibles para mostrar en el catálogo.
Categorías										nombre										Único	Evita registrar categorías con el mismo nombre.
Los índices únicos permiten evitar duplicaciones, mientras que los índices normales ayudan a optimizar las consultas más frecuentes del sistema.
5. Documentos de ejemplo

5.1. Colección Usuarios


Documento 1
{
  "_id": {
    "$oid": "650000000000000000000001"
  },
  "nombre": "Carlos Fernandez",
  "email": "carlos@fujigarden.com",
  "password": "$2b$10$hashEjemploAdministrador",
  "rol": "admin",
  "activo": true,
  "fechaRegistro": {
    "$date": "2026-01-10T10:00:00Z"
  }
}







Documento 2
{
  "_id": {
    "$oid": "650000000000000000000002"
  },
  "nombre": "Maria Gonzalez",
  "email": "maria@gmail.com",
  "password": "$2b$10$hashEjemploCliente",
  "rol": "cliente",
  "activo": true,
  "fechaRegistro": {
    "$date": "2026-02-15T14:30:00Z"
  }
}
Documento 3
{
  "_id": {
    "$oid": "650000000000000000000003"
  },
  "nombre": "Juan Perez",
  "email": "juan@gmail.com",
  "password": "$2b$10$hashEjemploCliente2",
  "rol": "cliente",
  "activo": true,
  "fechaRegistro": {
    "$date": "2026-03-01T09:15:00Z"
  }
}
5.2. Colección Categorías
Documento 1
{
  "_id": {
    "$oid": "660000000000000000000001"
  },
  "nombre": "Plantas ornamentales",
  "descripcion": "Plantas destinadas a la decoración de jardines e interiores.",
  "activa": true
}
Documento 2
{
  "_id": {
    "$oid": "660000000000000000000002"
  },
  "nombre": "Arboles",
  "descripcion": "Árboles de distintas especies para jardines y espacios exteriores.",
  "activa": true
}
Documento 3
{
  "_id": {
    "$oid": "660000000000000000000003"
  },
  "nombre": "Macetas y accesorios",
  "descripcion": "Macetas y elementos complementarios para jardinería.",
  "activa": true
}
5.3. Colección Productos
Documento 1
{
  "_id": {
    "$oid": "670000000000000000000001"
  },
  "nombre": "Lavanda",
  "descripcion": "Planta aromática con flores violetas, ideal para jardinería.",
  "precio": 4500,
  "stock": 25,
  "disponible": true,
  "imagen": "img/lavanda.png",
  "categoriaId": {
    "$oid": "660000000000000000000001"
  },
  "creadoPor": {
    "$oid": "650000000000000000000001"
  },
  "detalles": {
    "iluminacion": "Sol directo",
    "riego": "Moderado"
  },
  "etiquetas": [
    "aromatica",
    "exterior",
    "flores"
  ],
  "fechaAlta": {
    "$date": "2026-04-01T10:00:00Z"
  }
}
Documento 2
{
  "_id": {
    "$oid": "670000000000000000000002"
  },
  "nombre": "Hortensia",
  "descripcion": "Planta ornamental con flores grandes y coloridas.",
  "precio": 6500,
  "stock": 18,
  "disponible": true,
  "imagen": "img/hortensia.png",
  "categoriaId": {
    "$oid": "660000000000000000000001"
  },
  "creadoPor": {
    "$oid": "650000000000000000000001"
  },
  "detalles": {
    "iluminacion": "Semisombra",
    "riego": "Frecuente"
  },
  "etiquetas": [
    "ornamental",
    "flores",
    "jardin"
  ],
  "fechaAlta": {
    "$date": "2026-04-02T11:00:00Z"
  }
}
Documento 3
{
  "_id": {
    "$oid": "670000000000000000000003"
  },
  "nombre": "Cala blanca",
  "descripcion": "Planta ornamental de flores blancas.",
  "precio": 5500,
  "stock": 12,
  "disponible": true,
  "imagen": "img/cala_blanca.png",
  "categoriaId": {
    "$oid": "660000000000000000000001"
  },
  "creadoPor": {
    "$oid": "650000000000000000000001"
  },
  "detalles": {
    "iluminacion": "Semisombra",
    "riego": "Frecuente"
  },
  "etiquetas": [
    "ornamental",
    "flores",
    "interior"
  ],
  "fechaAlta": {
    "$date": "2026-04-03T12:00:00Z"
  }
}
Documento 4
{
  "_id": {
    "$oid": "670000000000000000000004"
  },
  "nombre": "Jacaranda",
  "descripcion": "Árbol ornamental con flores de color púrpura.",
  "precio": 18000,
  "stock": 8,
  "disponible": true,
  "imagen": "img/jacaranda.png",
  "categoriaId": {
    "$oid": "660000000000000000000002"
  },
  "creadoPor": {
    "$oid": "650000000000000000000001"
  },
  "detalles": {
    "iluminacion": "Sol directo",
    "riego": "Moderado"
  },
  "etiquetas": [
    "arbol",
    "exterior",
    "ornamental"
  ],
  "fechaAlta": {
    "$date": "2026-04-04T13:00:00Z"
  }
}
Documento 5
{
  "_id": {
    "$oid": "670000000000000000000005"
  },
  "nombre": "Maceta de ceramica",
  "descripcion": "Maceta decorativa de cerámica para plantas de interior.",
  "precio": 7500,
  "stock": 15,
  "disponible": true,
  "imagen": "img/macetas.png",
  "categoriaId": {
    "$oid": "660000000000000000000003"
  },
  "creadoPor": {
    "$oid": "650000000000000000000001"
  },
  "detalles": {
    "material": "Ceramica",
    "uso": "Interior"
  },
  "etiquetas": [
    "maceta",
    "decoracion",
    "interior"
  ],
  "fechaAlta": {
    "$date": "2026-04-05T14:00:00Z"
  }
}

