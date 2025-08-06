## 📘 README – Instalación local de Omeka Classic con XAMPP

Este documento explica cómo instalar y configurar **Omeka Classic** en un equipo local con **XAMPP**, útil para crear una colección fotográfica o de archivos digitales sin necesidad de conexión a internet.

---

### 🔧 Requisitos previos

* Sistema operativo: Windows (recomendado)
* Acceso de administrador en tu equipo
* XAMPP instalado

---

### 🧱 Paso 1: Instalar XAMPP

1. Descarga XAMPP desde: [https://www.apachefriends.org/index.html](https://www.apachefriends.org/index.html)
2. Ejecuta el instalador y **elige una carpeta fuera de `C:\Program Files`**, por ejemplo:

   ```
   C:\xampp
   ```

   > ⚠️ Esto evita conflictos con los permisos del sistema (UAC).
3. Abre el **Panel de Control de XAMPP** y haz clic en **Start** para los servicios **Apache** y **MySQL**.

---

### 📂 Paso 2: Descargar e instalar Omeka Classic

1. Descarga Omeka Classic desde: [https://omeka.org/classic/download/](https://omeka.org/classic/download/)
2. Extrae el archivo ZIP descargado.
3. Copia la carpeta extraída dentro del directorio web de XAMPP:

   ```
   C:\xampp\htdocs\omeka
   ```

---

### 🗄️ Paso 3: Crear la base de datos con phpMyAdmin

1. Abre tu navegador y visita:

   ```
   http://localhost/phpmyadmin
   ```
2. En el menú izquierdo, haz clic en **Nuevo**.
3. Ingresa el nombre de la base de datos (por ejemplo `omeka_db`).
4. Elige la **intercalación** (`collation`) como `utf8mb4_general_ci`.
5. Haz clic en **Crear**.
6. No es necesario crear tablas manualmente — Omeka lo hará durante la instalación.
7. Puedes usar el usuario por defecto:

   * Usuario: `root`
   * Contraseña: *(dejar en blanco)*

---

### ⚙️ Paso 4: Configurar el archivo `db.ini`

1. Ve a la carpeta:

   ```
   C:\xampp\htdocs\omeka\db
   ```
2. Abre el archivo `db.ini` con un editor de texto.
3. Modifica el contenido como se muestra a continuación:

   ```ini
   host     = "localhost"
   username = "root"
   password = ""
   dbname   = "omeka_db"
   prefix   = "omeka_"
   ```

---

### 🌐 Paso 5: Ejecutar el instalador web de Omeka

1. En tu navegador, visita:

   ```
   http://localhost/omeka/install/install.php
   ```

2. Completa los campos del formulario:

   * Título del sitio
   * Correo y contraseña del administrador
   * Configuraciones regionales

3. Haz clic en **Instalar**.

---

### ✅ Resultado

Tu instalación local de Omeka estará lista. Podrás ingresar a la interfaz de administración en:

```
http://localhost/omeka/admin
```

Usa el correo y la contraseña que configuraste durante la instalación.

---

### 📝 Notas adicionales

* Para evitar conflictos de puertos, asegúrate de que no haya otras aplicaciones usando el puerto 80.
* Si más adelante deseas mover tu colección a otro equipo o servidor, puedes exportar la base de datos y copiar los archivos del proyecto.
