# 📱 Gestión de Contactos Android

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![XML](https://img.shields.io/badge/XML-E34F26?style=for-the-badge)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

## 📖 Descripción del proyecto

Aplicación móvil desarrollada en Java utilizando Android Studio,
destinada al registro, almacenamiento y consulta de contactos.

El sistema permite ingresar datos personales, información de
contacto, estudios, intereses y preferencias de comunicación,
almacenando los registros de forma persistente mediante SQLite.

Proyecto académico colaborativo desarrollado en el marco de la
materia Programación IV de la Tecnicatura Universitaria en
Programación de la UTN FRGP.

---

## ⚙️ Funcionalidades principales

### Registro de contactos

- Ingreso de nombre y apellido.
- Registro de número de teléfono.
- Selección del tipo de teléfono.
- Registro de correo electrónico.
- Selección del tipo de correo.
- Ingreso de dirección.
- Selección de fecha de nacimiento mediante DatePickerDialog.

### Información adicional

- Selección del nivel de estudios.
- Selección múltiple de intereses.
- Configuración de preferencias para recibir información.
- Transferencia de datos entre Activities mediante Intent.

### Validaciones

- Validación de campos obligatorios.
- Validación de nombre y apellido.
- Validación del formato del teléfono.
- Validación del correo electrónico.
- Mensajes de error en los campos incorrectos.

### Listado de contactos

- Consulta de contactos almacenados.
- Visualización mediante ListView.
- Presentación del nombre, apellido y correo electrónico.
- Visualización del detalle completo mediante un cuadro de diálogo.
- Mensaje informativo cuando no existen contactos registrados.

### Persistencia de datos

- Almacenamiento local mediante SQLite.
- Creación y administración de la base de datos.
- Registro y recuperación de contactos.
- Persistencia de la información entre ejecuciones.

### Navegación

- Menú de navegación.
- Comunicación entre Activities.
- Navegación entre formularios y listado de contactos.

---

## 💻 Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Java | Lenguaje de programación |
| Android SDK | Desarrollo de aplicaciones móviles |
| XML | Diseño de interfaces |
| SQLite | Base de datos local |
| SQLiteOpenHelper | Administración de la base de datos |
| Android Studio | Entorno de desarrollo |
| Gradle | Gestión de dependencias y compilación |

---

## 🧩 Componentes utilizados

- Activities.
- Intent.
- EditText.
- Spinner.
- RadioGroup.
- RadioButton.
- CheckBox.
- Switch.
- ListView.
- AlertDialog.
- DatePickerDialog.
- Menús de navegación.

---

## 📸 Capturas de la aplicación

### Formulario de contacto

<p align="center">
  <img src="capturas/formulario-contacto.webp" width="350">
</p>

### Selector de fecha y validaciones

<p align="center">
  <img src="capturas/selector-fecha.webp" width="350">
</p>

### Listado de contactos

<p align="center">
  <img src="capturas/listado-contactos.webp" width="500">
</p>

### Detalle del contacto

<p align="center">
  <img src="capturas/detalle-contacto.webp" width="350">
</p>

### Listado sin registros

<p align="center">
  <img src="capturas/listado-vacio.webp" width="350">
</p>

---

## 📂 Estructura del proyecto

| Directorio | Contenido |
|---|---|
| app/src/main/java | Código fuente Java |
| app/src/main/res/layout | Interfaces gráficas XML |
| app/src/main/res/menu | Menús de navegación |
| app/src/main/res/values | Colores, textos y estilos |
| app/src/main/AndroidManifest.xml | Configuración de la aplicación |
| gradle | Configuración de compilación |
| capturas | Imágenes de la aplicación |

---

## 🗄️ Base de datos

La aplicación utiliza SQLite para almacenar los contactos
directamente en el dispositivo.

La base de datos se crea automáticamente mediante
SQLiteOpenHelper durante la ejecución de la aplicación.

### Información almacenada

- Nombre y apellido.
- Teléfono y tipo de teléfono.
- Correo electrónico y tipo de correo.
- Dirección.
- Fecha de nacimiento.
- Nivel de estudios.
- Intereses.
- Preferencias de comunicación.

No requiere un servidor de base de datos externo ni una
conexión a Internet para almacenar los contactos.

---

## 🚀 Instalación y ejecución

### Requisitos

- Android Studio.
- Android SDK.
- JDK compatible con la configuración del proyecto.
- Emulador Android o dispositivo físico.

### Pasos de instalación

1. Clonar o descargar el repositorio.
2. Abrir el proyecto en Android Studio.
3. Sincronizar las dependencias mediante Gradle.
4. Configurar un emulador o conectar un dispositivo Android.
5. Compilar y ejecutar la aplicación.
6. Registrar contactos y consultar los datos almacenados.

La base de datos SQLite se genera automáticamente.

---

## 👨‍💻 Desarrollador

**Albano Suárez**

- GitHub: [@albazeraw](https://github.com/albazeraw)
- Universidad Tecnológica Nacional - FRGP.
- Tecnicatura Universitaria en Programación.

---

## 📄 Contexto académico

Proyecto académico colaborativo desarrollado con fines
educativos en el marco de la materia Programación IV
de la Universidad Tecnológica Nacional.
