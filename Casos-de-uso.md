A continuación se describen los casos de uso asociados a los requerimientos funcionales del proyecto Tangerine, divididos por Módulos.
# Módulo 1
## Módulo de ingreso, seguridad, Dashboard inicial
Este módulo se encargará del ingreso al sistema y seguridad por medio de un Login para acceder al dashboard inicial y los distintos módulos.
<table>
<tbody><tr  bgcolor="#FF0000">
<th >
Caso de Uso
</th>
<td>
SP_CU_01_01_01 Inicio de sesión.
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>
<ul><li>Conexión de red.</li></ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Ingreso del usuario al sistema.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
Que el usuario no logre ingresar al sistema.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Usuario.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
Introduce su “Usuario” y “Password” y luego selecciona la opción “Aceptar”.
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">
<ol>
<li>El usuario introduce su Usuario y Password y luego selecciona la opción Aceptar.</li>
<li>El sistema despliega el Dashboard inicial desde donde se accede a los distintos módulos. El CU termina.</li>
</ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
1-A. El Usuario o el Password introducido es incorrecto.
<dl><dd>A1. El sistema muestra un mensaje informativo “Usuario o Contraseña Incorrecta”. El CU termina.</dd></dl>
</td></tr>
</tbody></table>


<table>
<tbody><tr>
<th>
Caso de Uso
</th>
<td>
SP_CU_01_03_02 Verificar Usuario.
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>
<ul><li>Obtención de “Usuario” y “Password” introducidos por el usuario.</li></ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Usuario verificado.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
El usuario no es verificado en el sistema.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Sistema.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
El sistema recibe el  “Usuario” y “Password” de un usuario determinado.
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">
<ol>
<li>El sistema recibe el Usuario y Password de un usuario del sistema.</li>
<li>El sistema verifica que el usuario existe.</li>
<li>El sistema verifica que el password corresponde al usuario.</li>
</ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
1-A. El Usuario no existe en el sistema o el Password recibido es incorrecto.
<dl><dd>A1.  El sistema no autoriza el ingreso del usuario al sistema.</dd></dl>
</td></tr>
</tbody></table>

<table>
<tbody><tr>
<th>
Caso de Uso
</th>
<td>
SP_CU_01_04_04 Recuperación de Contraseña.
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>
<ul>
<li>Conexión de Red.</li>
<li>Usuario registrado en el sistema.</li>
</ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
El usuario cambia su Password.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
El Password del usuario no logra modificarse.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Usuario.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
Introducir “Usuario” y seleccionar la opción “Recuperar contraseña”
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">
<ol>
<li>El usuario introduce su nombre de Usuario y selecciona la opción “Recuperar contraseña”.</li>
<li>El sistema despliega un formulario donde debe introducir su “Correo” y un código de “Activación”.</li>
<li>El usuario presiona la opción “Aceptar”.</li>
<li>El sistema despliega un formulario donde debe introducir su nuevo “Password” y confirmarlo.</li>
<li>El usuario introduce la nueva contraseña y selecciona la opción “Aceptar”</li>
<li>El sistema despliega nuevamente la el formulario de “Inicio de Sesión”. El CU termina.</li>
</ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
1-A. El usuario no introduce su nombre de Usuario
<dl><dd>A1.  El sistema muestra un mensaje informativo “Por favor introduzca su nombre de usuario para recuperar su contraseña”.</dd></dl>
2-A. El nombre de usuario introducido no está registrado en la base de datos del sistema
<dl><dd>A2.   El sistema muestra un mensaje informativo “El nombre de usuario introducido no se encuentra registrado en el sistema”.</dd></dl>
3-A. El código de activación o el correo introducido no son los correctos.
<dl><dd>A3.   El sistema muestra un mensaje informativo “Los datos introducidos son incorrectos”.</dd></dl>
4-A. La confirmación del nuevo Password es distinto
<dl><dd>A3.   El sistema muestra un mensaje informativo “Por favor introduzca nuevamente la contraseña”. El CU termina.</dd></dl>
</td></tr>
</tbody></table>

<table>
<tbody><tr>
<th>
Caso de Uso
</th>
<td>
SP_CU_01_07_03 Gestionar aplicación.
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>
<ul>
<li>Conexión de Red</li>
<li>Usuario verificado.</li>
</ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Acceso del usuario a los módulos correspondientes del sistema.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
El usuario no tiene accesos a los módulos del sistema.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Sistema.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
Verificación de usuario.
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">
<ol>
<li>El sistema verifica al usuario para que pueda ingresar al sistema.</li>
<li>El sistema despliega el Dashboard inicial desde donde se accede a los distintos módulos del mismo.</li>
</ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
1-A. El Usuario no tiene acceso a los diferentes módulos del sistema.
</td></tr>
</tbody></table>

<table>
<tbody><tr>
<th>
Caso de Uso
</th>
<td>
SP_CU_01_02_04 Cierre de sesión
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>
<ul>
<li>Conexión de Red</li>
<li>Sesión del usuario iniciada.</li>
</ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Sesión de usuario cerrada.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
No se logró realizar el cierre de sesión.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Usuario</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
El usuario selecciona la opción “Cerrar Sesión”.
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">
<ol>
<li>El usuario selecciona la opción “Cerrar Sesión”.</li>
<li>El sistema cierra la sesión del usuario..</li>
<li>El sistema muestra un mensaje informativo “Sesión Cerrada”. El CU termina.</li>
</ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
No existen extensiones para este caso de uso.
</td></tr>
</tbody></table>



# Módulo 3
## Módulo de Bienes
Este módulo se encargará  de gestionar lo referente a los bienes.
<table>
<tbody><tr  bgcolor="#FF0000">
<th >
Caso de Uso
</th>
<td>
SP_CU_03_01_01 Agregar Bien
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>

<ul><li>Conexión de red.</li>
<li>Inicio de sesión en el sistema.</li></ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Registro del bien en la base de datos.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
No se registra el bien.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Usuario.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
Seleccionar la modulo Bienes → Registro de bienes → Nuevo.
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">

<ol>
<li>El usuario selecciona la opción Bienes → Registro de bienes → Nuevo.</li>
<li>El sistema despliega un formulario para el ingreso de datos de bien.</li>
<li>El usuario ingresa exitosamente datos validos del bien a agregar.</li>
<li>El sistema notifica que el registro fue exitoso</li></ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
No existen extensiones para este caso de uso
</td></tr>
</tbody></table>






<table>
<tbody><tr  bgcolor="#FF0000">
<th >
Caso de Uso
</th>
<td>
SP_CU_03_03_07 Verificacion existencial del bien
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>

<ul><li>Conexión de red.</li>
<li>Inicio de sesión en el sistema.</li></ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Registro existencial del  bien en la base de datos.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
No se registra la verificacion existencial del bien.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Usuario.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
Seleccionar la modulo Bienes → Verificación existencial de bienes
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">

<ol>
<li>El usuario selecciona la opción Bienes → Verificación existencial de bienes.</li>
<li>El sistema pide que se escoja una ubicación.</li>
<li>El sistema muestra bienes correspondiente ala ubicación seleccionada.</li>
<li>Puede marcar el bien(s).</li>
<li>Puede desmarcar el bien(s).</li>
<li>El sistema verifica el bien(s)</li></ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">
No existen extensiones para este caso de uso
</td></tr>
</tbody></table>







<table>
<tbody><tr  bgcolor="#FF0000">
<th >
Caso de Uso
</th>
<td>
SP_CU_03_04_08 Verificación existencial del bien mediante una aplicación(android)
</td>
</tr>
<tr>
<th>
Precondición
</th>
<td>

<ul><li>Conexión de red.</li>
<li>Inicio de sesión en el sistema.</li></ul>
</td>
</tr>
<tr>
<th>
Condición Final de Éxito
</th>
<td>
Registro existencial del  bien en la base de datos.
</td>
</tr>
<tr>
<th>
Condición Final de Fallo
</th>
<td>
No se registra la verificación existencial del bien.
</td>
</tr>
<tr>
<th>
Actor Primario
</th>
<td>
<ul><li>Usuario.</li></ul>
</td>
</tr>
<tr>
<th>
Disparador
</th>
<td>
Seleccionar Iniciar la aplicación → Se identifica 
</td>
</tr>
<tr><th colspan="2">
Escenario Principal de Éxito
</th></tr>
<tr><td colspan="2">

<ol>
<li>La aplicación  pide que se escoja una ubicación.</li>
<li>La aplicación  muestra bienes correspondiente ala ubicación seleccionada.</li>
<li>El usuario Escanea el código de barra del bien para verificar .</li>
<li>La aplicación  verifica el bien(s)</li>
<li>La aplicación  actualiza la lista de bienes</li></ol>
</td></tr>
<tr><th colspan="2">
Extensiones
</th></tr>
<tr><td colspan="2">


1-A. El código de barra escaneado no exista en la ubicación .
<dl><dd>A1.  El sistema muestra un mensaje informativo “El bien no pertenece a la ubicación, muestra la ubicación en la que se registro”.</dd></dl>
2-A. El código de barra escaneado no exista en el sistema.
<dl><dd>A2.   El sistema muestra un mensaje informativo “El bien no existe”.</dd></dl>


</td></tr>
</tbody></table>