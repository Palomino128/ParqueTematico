
# 🎢 ParqueTematico

**ParqueTematico** es un proyecto desarrollado en **Java** que simula un sistema para administrar las operaciones de un parque temático, como gestión de atracciones, visitantes y posiblemente actividades internas.

El proyecto fue creado con NetBeans y organizado como aplicación Java estándar con estructura de paquetes, clases y recursos necesarios.


## 📌 Descripción

Este proyecto forma parte de una práctica de programación orientada a objetos en Java.
Su objetivo es crear un sistema interactivo para administrar diversos aspectos de un parque temático (simulación), facilitando:

* Registrar visitantes y atracciones
* Controlar acceso a atracciones
* Simular interacciones dentro del parque

A través de clases Java, se modelan los elementos principales del parque y su lógica de funcionamiento.


## 🚀 Características

✔ Simulación de parque temático en Java
✔ Arquitectura modular por paquetes
✔ Interfaz por consola y/o lógica de interacción basada en clases
✔ Código organizado para fácil extensión


## 🛠️ Tecnologías

Este proyecto fue construido con:

* **Java SE**
* **NetBeans IDE**
* **Ant (build.xml)**
* Estructura de paquetes Java estándar


## 📁 Estructura del Proyecto

```
ParqueTematico/
├── build/
│   └── classes/        # Archivos compilados
├── nbproject/          # Configuración de NetBeans
├── src/
│   └── parquetematico0/pkg5/   # Clases Java del proyecto
│       ├── Main.java            # Clase principal
│       └── otras clases...
├── build.xml            # Script de compilación Ant
└── README.md
```

## 📥 Requisitos Previos

Para compilar o ejecutar este proyecto necesitas:

✔ **Java JDK 8 o superior**
✔ **NetBeans IDE** (recomendado) o cualquier IDE que soporte proyectos Java
✔ Opcional: **Ant** si compilas desde la terminal


## 💻 Instalación y Ejecución

### Clonar el repositorio

```bash
git clone https://github.com/Palomino128/ParqueTematico.git
cd ParqueTematico
```

### Abrir en NetBeans

1. Abre **NetBeans**
2. Selecciona **File → Open Project**
3. Busca la carpeta `ParqueTematico`
4. Ejecuta con **Run Project (F6)**

### Compilar y ejecutar desde terminal

Puedes usar Ant incluido en el proyecto:

```bash
ant compile
ant run
```


## 🧠 ¿Cómo funciona?

ParqueTematico agrupa las clases por paquetes para separar responsabilidades.
La clase principal (por ejemplo `Main.java`) actúa como punto de entrada, y otras clases representan:

* **Atracciones**
* **Visitantes**
* **Gestión de tickets**
* **Operaciones internas del parque**

Este diseño permite extender fácilmente el sistema agregando nuevas funciones.


## 🧱 Posibles Mejoras

Para futuras versiones podrías considerar:

* 💻 Interfaz gráfica (Swing / JavaFX)
* 📊 Reportes y estadísticas de uso
* 🧾 Persistencia de datos con base de datos (MySQL / SQLite)
* 👥 Gestión de empleados y roles
* 🎟️ Sistema de venta de tickets avanzado
* 🌐 Conversión a aplicación web


## 🤝 Contribuciones

Contribuciones, sugerencias y mejoras son bienvenidas.
Para colaborar:

1. Haz *fork* del repositorio
2. Crea una rama nueva (`git checkout -b feature/nombre`)
3. Haz tus cambios
4. Envía *pull request*


## 📄 Licencia

Este proyecto **no tiene licencia definida** actualmente.
Si deseas abrirlo al público, puedes agregar una licencia como **MIT** o **GPL-3.0**.


