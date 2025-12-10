# Marketplace - TP Final Java

Este proyecto utiliza **Spring Boot** con **H2 Database** para que el profesor pueda ejecutar y probar la aplicación sin instalar MySQL.

## 🧪 Acceso a la Base de Datos H2

Cuando la aplicación está corriendo, se puede acceder a la consola de H2 desde:

👉 `http://localhost:5500/h2-console`

En la pantalla de inicio ingresar:

* **JDBC URL:** `jdbc:h2:mem:marketplace_db`
* **User:** `sa`
* **Pass:** *(vacío)*

Esto permitirá visualizar todas las tablas creadas (productos, categorías, pedidos, usuarios, etc.) y los datos cargados mediante `products.sql`.


---

## 🔧 Tecnologías utilizadas

- **Java 21**
- **Spring Boot 3.5.8**
- **Spring Data JPA**
- **H2 Database** (en memoria)
- **Maven** (gestión de dependencias)
- **Insomnia** (para pruebas de endpoints)

---

## 🔗 Repositorio Git  :
https://github.com/alfoLore/marketplace-TPFinalJAVA.git

## 🔗 Clonar el proyecto desde GitHub:


git clone https://github.com/alfoLore/marketplace-TPFinalJAVA.git


## 🔗 👤 Autor / Entrega

Repositorio GitHub: https://github.com/alfoLore/marketplace-TPFinalJAVA

Autor: Lorena Febbraro
