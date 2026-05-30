# gitpractice

Proyecto Java de ejemplo creado con IntelliJ IDEA y Maven, orientado a la práctica de Git.

## Descripción

Aplicación de consola en Java que imprime un mensaje de bienvenida e itera un bucle mostrando mensajes por pantalla. Sirve como punto de partida para aprender el flujo de trabajo con Git y control de versiones.

## Requisitos

- Java 24 o superior
- Maven 3.x

## Estructura del proyecto

```
gitpractice/
├── src/
│   └── main/
│       └── java/
│           └── org/example/
│               └── Main.java
├── pom.xml
└── README.md
```

## Instalación y ejecución

1. Clona el repositorio:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd gitpractice
   ```

2. Compila el proyecto con Maven:
   ```bash
   mvn compile
   ```

3. Ejecuta la aplicación:
   ```bash
   mvn exec:java -Dexec.mainClass="org.example.Main"
   ```

## Salida esperada

```
Hello and welcome!
i = 1
holitas chicos
pepito
lolitoo
i = 2
holitas chicos
pepito
lolitoo
...
```

## Tecnologías

- **Java 24**
- **Maven** – gestión de dependencias y construcción
- **IntelliJ IDEA** – entorno de desarrollo
