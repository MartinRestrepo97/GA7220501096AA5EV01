# Registro e Inicio de Sesión - PHP + MySQL

## Evidencia de desempeño: GA7-220501096-AA5-EV01
**Diseño y desarrollo de servicios web - caso**

## Descripción del Proyecto
Este proyecto implementa un servicio web básico en PHP para el registro de usuarios y el inicio de sesión, utilizando una base de datos MySQL. Permite a los usuarios registrarse con su nombre y correo electrónico, y autentica el acceso mediante usuario y contraseña.

### Funcionalidades
- **Registro de usuario:**
  - Formulario para ingresar nombre y correo electrónico.
  - Al enviar el formulario, los datos se almacenan en la base de datos `registro`, tabla `datos`.
  - Mensajes de éxito o error según el resultado.
  ![Logo mysql](assets/logo-01.png)  
- **Inicio de sesión:**
  - (Por implementar) Formulario para ingresar usuario y contraseña.
  - Verificación de credenciales contra la base de datos.
  - Mensaje de autenticación satisfactoria o error.
  ![Logo url](assets/logo-001.png) 
  ![Logo formulario](assets/logo-02.png) 
  ![Logo formulario error campos sin datos](assets/logo-03.png) 
  ![Logo formulario succefuly campos con datos](assets/logo-04.png) 

### Estructura de Archivos
- `index.php`: Formulario de registro y punto de entrada principal.
- `registrar.php`: Lógica de registro y validación de datos.
- `con_db.php`: Conexión a la base de datos MySQL.
- `estilo.css`: Estilos para el formulario.
- `crear_tabla_datos.sql`: Script para crear la tabla `datos`.

### Comandos de Ejecución
1. **Iniciar MAMP** y asegurarse de que Apache y MySQL estén activos.
2. **Crear la base de datos y tabla:**
   ```sh
   /usr/local/mysql/bin/mysql -u root -proot -P 3306 -h 127.0.0.1 registro < crear_tabla_datos.sql
   ```
3. **Abrir el proyecto en el navegador:**
   - Ir a: `http://localhost/GA7220501096AA5EV01/index.php`

### Requisitos
- PHP 7.x o superior
- MySQL (MAMP recomendado)
- Navegador web

### Comentarios en el Código
El código contiene comentarios explicativos en cada archivo PHP para facilitar su comprensión y mantenimiento.

### Versionamiento
Se recomienda utilizar Git para el control de versiones:
```sh
git init
git add .
git commit -m "Proyecto registro e inicio de sesión PHP-MySQL"
```

---

## Por implementar
- Lógica de inicio de sesión con autenticación de usuario y contraseña.
- Mejoras de seguridad (hash de contraseñas, validaciones adicionales, etc).

---

**Autor:** Martin Ernesto Restrepo Palacios
**Fecha:** 3 de agosto de 2025
