ESCENARIOS DE CALIDAD

A continuación se presentan los escenarios de calidad del Sistema de Seguimiento de Construcción (App móvil en Flutter + Firebase). Cada escenario define un estímulo y una métrica verificable.

<html>
<body>
<!--StartFragment--><html><head></head><body>
Campo | Detalle
-- | --
Identificador | EC-001
Nombre | Prueba de carga del Dashboard del Proyecto
Requerimiento Asociado | RNF-001: Carga rápida del dashboard
Escenario (Estímulo) | Un usuario con rol SUPERVISOR inicia sesión y abre el dashboard de un proyecto asignado. El proyecto tiene 10 secciones, existen 30 registros de avance (últimos 30 días) y 50 evidencias asociadas.
Métrica de Calidad | El dashboard (métricas generales, avance por secciones y actividad reciente) debe cargarse y ser visible en la interfaz en menos de 3 segundos.

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Campo | Detalle
-- | --
Identificador | EC-002
Nombre | Prueba de acceso no autorizado a proyectos/evidencias
Requerimiento Asociado | RNF-002: Control de acceso basado en roles (RBAC)
Escenario (Estímulo) | Un usuario con rol CONTRATISTA autenticado intenta acceder a un proyecto en el que no está asignado (por ejemplo, intentando abrir un projectId que no le corresponde o consultando evidencias de otro proyecto).
Métrica de Calidad | El sistema debe denegar el acceso, no cargar información y mostrar un mensaje de “Acceso denegado”. No debe existir exposición de datos. La denegación debe ocurrir en ≤ 1 segundo tras la solicitud.

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Campo | Detalle
-- | --
Identificador | EC-003
Nombre | Prueba de subida de evidencia fotográfica
Requerimiento Asociado | RNF-003: Subida eficiente de archivos
Escenario (Estímulo) | Un usuario CONTRATISTA sube una evidencia fotográfica de 3–5 MB asociada a una sección, usando red móvil (4G promedio) o Wi-Fi estándar.
Métrica de Calidad | La evidencia debe subirse a Firebase Storage y confirmarse en la app en ≤ 10 segundos. Si ocurre un fallo de red, el sistema debe mostrar error claro y permitir reintentar sin perder el registro.

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Campo | Detalle
-- | --
Identificador | EC-004
Nombre | Prueba de integridad de datos al eliminar sección con registros
Requerimiento Asociado | RNF-004: Integridad de datos
Escenario (Estímulo) | Un usuario ADMIN intenta eliminar una sección que ya tiene registros de avance y/o evidencias asociadas.
Métrica de Calidad | El sistema debe impedir la eliminación y mostrar un mensaje claro (ej. “No se puede eliminar una sección con avances/evidencias registradas”). No debe existir pérdida parcial de información ni inconsistencias.

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Campo | Detalle
-- | --
Identificador | EC-005
Nombre | Prueba de usabilidad: registrar avance por sección
Requerimiento Asociado | RNF-005: Usabilidad en dispositivos móviles
Escenario (Estímulo) | Un usuario CONTRATISTA registra un avance: selecciona proyecto → sección → porcentaje → observación → guardar, en un dispositivo móvil (pantalla estándar).
Métrica de Calidad | El flujo debe completarse sin errores en ≤ 6 acciones principales, sin scroll horizontal y con confirmación visible de guardado (mensaje o estado actualizado).

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3 data-start="3994" data-end="4057">6 Escenario de Disponibilidad (Conectividad Intermitente)</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Campo | Detalle
-- | --
Identificador | EC-006
Nombre | Prueba de registro de avance con internet intermitente
Requerimiento Asociado | RNF-006: Tolerancia a fallos de red
Escenario (Estímulo) | Un usuario CONTRATISTA intenta guardar un registro de avance cuando la conexión se pierde durante el proceso (conectividad intermitente).
Métrica de Calidad | La app no debe cerrarse ni perder los datos ingresados. Debe mostrar un aviso de falla y permitir reintentar el guardado cuando regrese la conexión.

</div></div><!--EndFragment-->
</body>
</html>