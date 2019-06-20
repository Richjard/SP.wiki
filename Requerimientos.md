# Especificación de Estándares
El formato para la identificación de los requerimientos y casos de uso es el siguiente:
  **Requerimientos Funcionales y No Funcionales:** 
![Nomenclatura](https://scontent.flim5-3.fna.fbcdn.net/v/t1.0-9/61431969_259744708204786_467660198379520000_o.png?_nc_cat=107&_nc_ht=scontent.flim5-3.fna&oh=f0f83812996db52cce8b50cb906599c6&oe=5D9B699E)

**Nomenclaturas**

     * SP: Identificación del Proyecto SISTEMA PATRIMONIO
     * RF: Requerimiento Funcional
     * RNF: Requerimiento NO Funcional.
     * NM: Número de Módulo
     * NR: Número de Requerimiento Funcional

  **Casos de Uso:**
![Nomenclatura Casos de uso](https://scontent.flim5-3.fna.fbcdn.net/v/t1.0-9/61546650_259790578200199_6321764476106309632_o.png?_nc_cat=105&_nc_ht=scontent.flim5-3.fna&oh=e94c6f8e4ab6f758dfa8c24ca16ad3a7&oe=5D9B5843)

**Nomenclaturas**
    
     * SP: Identificación del Proyecto SISTEMA PATRIMONIO
     * CU: Caso de Uso
     * NM: Número de Módulo
     * NCU: Número Caso de Uso

# Requerimientos Funcionales
A continuación se describen los requerimientos Funcionales asociados al proyecto SP, divididos por Módulos de funcionalidades.

## Modulo 1
### Módulo de ingreso, seguridad y Dashboard inicial
<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_01</td>
<td >El sistema deberá permitir el inicio de sesión, pidiendo a los usuarios un Username y una Contraseña.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_02</td>
<td >El sistema deberá permitir el cierre de la sesión de un usuario.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_03</td>
<td >El sistema debe proteger las contraseñas del usuario mediante una función de encriptamiento.</td>
<td >Alta</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_04</td>
<td >El sistema debe permitir recuperar la contraseña del usuario.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_05</td>
<td >El sistema solo permitirá una sola sesión activa por usuario al mismo tiempo.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_06</td>
<td >Si la sesión de un usuario está abierta e inactiva durante determinado tiempo se cerrará la sesión automáticamente.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_07</td>
<td >El dashboard inicial contará con un menú horizontal para acceder a todos los módulos del sistema.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_01_08</td>
<td >El sistema debe validar el acceso a los distintos módulos en el menú vertical según la permisología de cada rol de usuario.</td>
<td >Alta</td>
</tr>
</tbody>
</table>


## Modulo 3 

### Módulo de Bienes
Módulo para la gestión de bienes.
Este módulo se encargará de gestionar lo referente a los bienes.

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_03_01</td>
<td >El sistema deberá permitir agregar, modificar,eliminar, buscar, generar etiqueta(s) y generar un excel  de bienes.</td>
<td >Alta</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_03_02</td>
<td >


El sistema deberá permitir al usuario registrar. Los datos a registrar concernientes a un bien serán los siguientes:
* Tipo de bien
* Codigo de bien(autogenerar)
* cantidad
* Descripcion
* Cuenta contable asociada
* Valor adquirido
* valor neto
* Estado(bueno, malo etc)
* Orden de compra
* fecha de orden de compra
* forma de adquisicion
* factura
* pecosa
* fecha de pecosa
* guia de remision
* Ubicacion(Local/area/oficina)
* Empleado asignado
* provedor /ruc/ asegudado?
* datos tecnicos
* * Detalle tecnico
* * * Marca
* * * Modelo
* * * tipo
* * * Color
* * * Serie
* * * Otros
* * Detalle técnico-Computo
* * * Disco duro /marca / serie
* * * Procesador /marca / serie
* * * Memoria RAM /marca / serie
* * * Tarjeta principal /marca / serie


</td>
<td >Alta</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_03_03</td>
<td >
El sistema deberá permitir la verificación existencial de bienes según lo siguiente.

* Seleccionar la Ubicación
* Mostrar listado de bienes
* Marcar verificado el bien(s) seleccionado
* Quitar verificado el bien(s) seleccionado

</td>
<td >Alta</td>
</tr>
</tbody>
</table>



<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RF_03_04</td>
<td >
El sistema deberá permitir la verificación existencial mediante una aplicación móvil(android)  según lo siguiente.

* Iniciar sesión
* Seleccionar la Ubicación
* Mostrar listado de bienes (con su estado si esta verificado)
* Escanear el código de barra del bien
* Marcar verificado
* Actualizar la lista de bienes que se muestra (con su estado si esta verificado)

</td>
<td >Alta</td>
</tr>
</tbody>
</table>



# Requerimientos No Funcionales
A continuación se describen los Requerimientos generales No Funcionales del Proyecto SP.
<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RNF_00_01</td>
<td >El sistema garantizará la confiabilidad y el buen
desempeño en el manejo de la concurrencia para
todos los usuarios del sistema.</td>
<td >Alta</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RNF_00_02</td>
<td >El sistema requerirá de conexión a Internet o red .</td>
<td >Alta</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RNF_00_03</td>
<td >El sistema requerirá ser alojado en un servidor que
cumpla con los requerimientos mínimos para su
ejecución estable: Memoria RAM 2GB, Memoria
Cache 128kb de nivel 1, Procesador Intel Core i3.
.</td>
<td >Alta</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th>Identificador</th>
<th align="center">Requerimiento</th>
<th align="center">Prioridad</th>
</tr>
</thead>
<tbody>
<tr>
<td>SP_RNF_00_04</td>
<td >El sistema utilizará una base de datos MySQL. .</td>
<td >Alta</td>
</tr>
</tbody>
</table>

