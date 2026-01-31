ESCENARIOS DE CALIDAD

A continuación se presentan los escenarios de calidad del Sistema de Seguimiento de Construcción (App móvil en Flutter + Firebase). Cada escenario define un estímulo y una métrica verificable.

<h3>1 Escenario de Usabilidad (RNF01)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-001</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Registro de avance y evidencia en campo (flujo intuitivo)</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF01 – Usabilidad</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Un usuario <b>CONTRATISTA</b> abre un proyecto asignado y realiza el flujo completo:<br>
        1) Seleccionar <b>sección</b><br>
        2) Registrar <b>avance (%)</b><br>
        3) Escribir <b>observación</b><br>
        4) Subir <b>evidencia fotográfica</b> del día.
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>El flujo debe completarse sin ayuda en <b>≤ 2 minutos</b>, con <b>≤ 6 acciones</b> y sin errores de interfaz.</td></tr>
</table>

<h3>2 Escenario de Rendimiento (RNF02)— Carga de imágenes (RF03)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-002</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Subida y visualización de evidencias fotográficas</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF02 – Rendimiento (operación crítica: carga de imágenes)</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Un usuario <b>CONTRATISTA</b> Un usuario CONTRATISTA sube una evidencia de 3–5 MB asociada a una sección (RF03). Luego un SUPERVISOR abre la galería de evidencias filtrada por fecha y sección.<br>
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>La subida debe confirmarse en < 3 segundos en condiciones normales (Wi-Fi/4G estable). La galería debe listar y mostrar miniaturas en < 3 segundos.</td></tr>
</table>

<h3>3 Escenario de Rendimiento (RNF02) — Generación de informes (RF06)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-003</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Generación de reporte PDF/Excel del proyecto</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF02 – Rendimiento (operación crítica: generación de informes)</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Un usuario <b>SUPERVISOR</b> genera un informe (RF06) que incluye:<br>
        - avance general <br>
        - avance por sección<br>
        - evidencias adjuntas (referencias o links)<br>
        - contratista responsable.
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>El reporte debe generarse y estar disponible para descarga/visualización en < 3 segundos (para un proyecto con 10 secciones y registros del último mes).</td></tr>
</table>

<h3>4 Escenario de Escalabilidad (RNF03) — 100 proyectos (RF01)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-004</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Consulta y carga de listado con alta cantidad de proyectos</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF03 – Escalabilidad</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        En el sistema existen <b>100 proyectos</b> registrados (RF01), cada uno con secciones y registros de avance. Un usuario <b>ADMIN</b> abre el listado y filtra por estado: “en progreso / completado / retrasado”.<br>
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>El listado filtrado debe mostrarse en ≤ 3 segundos sin bloqueos de la app y sin caídas.</td></tr>
</table>

<h3>5 Escenario de Seguridad (RNF04) — Acceso restringido por roles (RF05)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-005</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Bloqueo de acceso a proyectos no asignados</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF04 – Seguridad (roles y cifrado)</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Un usuario <b>CONTRATISTA</b> intenta consultar un proyecto o evidencias que pertenecen a otro contratista (RF05). También intenta acceder a rutas internas de evidencias usando IDs no autorizados.<br>
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>El sistema debe denegar el acceso (sin datos visibles), registrar el intento y mostrar “Acceso denegado”. No debe haber exposición de fotos, avance ni detalles del proyecto.</td></tr>
</table>

<h3>6 Escenario de Disponibilidad (RNF06)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-006</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Disponibilidad del sistema y continuidad del servicio</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF06 – Disponibilidad</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Durante un periodo mensual, los usuarios (ADMIN/SUPERVISOR/CONTRATISTA) acceden diariamente para registrar avances y consultar evidencias. Se contemplan mantenimientos programados.<br>
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>El sistema debe mantener 99% de disponibilidad mensual, excluyendo mantenimientos programados.</td></tr>
</table>

<h3>7 Escenario de Almacenamiento (RNF07)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-007</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Capacidad de almacenamiento de evidencias</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF07 – Almacenamiento</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Un proyecto activo almacena evidencias diarias por sección hasta llegar a 10.000 imágenes (RNF07), organizadas por fecha y sección (RF03).<br>
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>El sistema debe permitir almacenar y consultar las evidencias sin errores. La consulta por fecha/sección debe seguir respondiendo en ≤ 3 segundos (listado).</td></tr>
</table>

<h3>8 Escenario de Mantenibilidad (RNF08)</h3>
<table>
  <tr><th>Campo</th><th>Detalle</th></tr>
  <tr><td><b>Identificador</b></td><td><b>EC-008</b></td></tr>
  <tr><td><b>Nombre</b></td><td>Modificación de módulo sin afectar el resto del sistema</td></tr>
  <tr><td><b>Requerimiento Asociado</b></td><td><b>RNF08 – Mantenibilidad</b></td></tr>
  <tr><td><b>Escenario (Estímulo)</b></td>
      <td>
        Un desarrollador añade un nuevo campo “observación obligatoria” al registro de avances (RF02) y actualiza solo el módulo correspondiente, sin romper evidencias, materiales ni reportes.<br>
      </td></tr>
  <tr><td><b>Métrica de Calidad</b></td>
      <td>La actualización debe realizarse con cambios localizados (módulo específico), sin errores en módulos no relacionados y con documentación actualizada.</td></tr>
</table>
