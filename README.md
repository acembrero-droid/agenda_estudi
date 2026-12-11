# Agenda Ferretería

**Abrir la app:** <https://acembrero-droid.github.io/agenda_estudi/>

Una app web para la tienda:

- **Seguimiento de cada visita:** líneas de acción con fecha, hora y texto libre (por ejemplo "Pedido a Ibermadrid", "Llamé al cliente"), ordenadas en una línea de tiempo.
- **Registro de visitas a la tienda.** Apuntas quién vino, su teléfono y qué necesita, con **etiquetas** (Encargo, Fontanería, Urgente… y las que añadas). Luego puedes buscar por texto, etiquetas, estado (Pendiente/Resuelto) y fechas, y ver el **historial de cada cliente**.
- **Agenda** en Google Calendar, con vista de **mes** o de lista, para tres tipos de cita:
  - **Visitas a clientes** (a domicilio).
  - **Citas en tienda.**
  - **Reparaciones**, con su estado (Recibido → En reparación → Esperando pieza → Listo para recoger → Entregado).

  Todas pueden llevar la **dirección** del cliente (con enlace a Google Maps) y el **operador asignado**.
- **WhatsApp:** botón en cada visita, cita o reparación que abre WhatsApp con el mensaje ya escrito a partir de una plantilla editable. Al marcar una reparación como "Listo para recoger", la app ofrece avisar al cliente.
- **Operadores:** das de alta a las personas que atienden, cada una con su color. Al elegir quién está usando la app, cambia el color de la cabecera y del fondo, y su nombre queda guardado en cada visita y cita.
- **Fotos y documentos:** cada visita, cita o reparación puede tener fotos y documentos (PDF, Word, Excel…) con una descripción. Se hacen con el móvil (también escaneando un código QR desde el ordenador) y se guardan en tu Google Drive.
- **Llaves en bruto:** escribes la referencia y la buscas de una vez en todos tus proveedores (Ibermadrid, Marcabel, Illanes…). Puedes añadir, editar, desactivar o eliminar proveedores.

### Dónde se guarda cada cosa

| Qué | Dónde |
|---|---|
| Citas, visitas a clientes y reparaciones | Tu **Google Calendar** |
| Registro de visitas, acciones de seguimiento, etiquetas, plantillas de WhatsApp, proveedores y operadores | Una hoja de cálculo de tu **Google Drive** llamada **"Agenda Ferretería – Datos"**, que crea la app sola |
| Fotos y documentos | La carpeta **"Agenda Ferretería – Fotos"** de tu Google Drive |
| ID de Google, operador elegido, nombre del negocio y búsquedas recientes de llaves | Solo en el navegador de cada dispositivo |

Como todo está en tu cuenta de Google, lo ves igual en el ordenador, el móvil y la tablet. La hoja de cálculo también se puede abrir directamente en Google Sheets para filtrar, imprimir o exportar a Excel.

---

## 1. Configurar Google (una sola vez, unos 10 minutos)

1. Entra en <https://console.cloud.google.com/> con la cuenta de Google de la tienda.
2. Crea un proyecto (por ejemplo, "Agenda Ferretería").
3. **APIs y servicios → Biblioteca**: busca y **habilita** estas tres APIs:
   - **Google Calendar API**
   - **Google Sheets API**
   - **Google Drive API**
4. **APIs y servicios → Pantalla de consentimiento de OAuth** (o "Google Auth Platform"):
   - Tipo de usuario: **Externo**.
   - Rellena el nombre de la app y tu correo.
   - En **Usuarios de prueba** (o "Público") añade tu correo y el de quien vaya a usarla.
5. **APIs y servicios → Credenciales → Crear credenciales → ID de cliente de OAuth**:
   - Tipo: **Aplicación web**.
   - **Orígenes de JavaScript autorizados**: añade `https://acembrero-droid.github.io`
     (solo eso, sin `/agenda_estudi` ni barra al final). Si además la abres en local, añade también `http://localhost:8000`.
   - Guarda y copia el **ID de cliente** (termina en `.apps.googleusercontent.com`).
6. En la app: pestaña **Ajustes** → pega el ID → **Guardar** → **Conectar con Google**.
7. En la ventana de Google, **marca todas las casillas de permisos** (calendario y archivos de Drive).

La primera vez Google mostrará el aviso "Google no ha verificado esta aplicación". Es normal porque la app es tuya y no está publicada: pulsa **Configuración avanzada → Ir a Agenda Ferretería**.

**Qué ve la app de tu Drive:** solo los archivos que ha creado ella (la hoja "Agenda Ferretería – Datos" y la carpeta de fotos). No puede ver el resto de tu Drive.

**Si ya la tenías conectada con la versión anterior:** activa Google Sheets API y Google Drive API (paso 3) y pulsa **Reconectar con Google** para dar el permiso nuevo.

## 2. Dónde abrir la app

Está publicada en GitHub Pages: <https://acembrero-droid.github.io/agenda_estudi/>. Para tenerla a mano en el móvil, ábrela y usa **"Añadir a pantalla de inicio"**.

Abrir el `index.html` con doble clic **no sirve**, porque Google no admite direcciones `file://`. Para probarla en local, ejecuta en la carpeta de la app:

```bash
python3 -m http.server 8000
```

y abre <http://localhost:8000>.

> El repositorio es **público**: cualquiera puede ver el código, pero no tus datos. El ID de cliente se escribe en la propia app y se queda en tu navegador; los datos están en tu cuenta de Google.

### Usar la app en el móvil o la tablet

En el ordenador, ve a **Ajustes → Usar la app en el móvil** y escanea el código QR con la cámara del móvil. Se abre la app con el ID de Google ya puesto. Después pulsa **Conectar con Google** con la **misma cuenta de Google** que en el ordenador.

## 3. Operadores (quién atiende)

En **Ajustes → Operadores** das de alta a cada persona con su nombre y un color. Arriba, en **Operador**, cada uno elige quién es al empezar a usar la app en ese dispositivo:

- La cabecera y el fondo de la app se ponen del color de esa persona, para que se vea claramente quién está atendiendo.
- Su nombre se pone solo en **Atendido por** (registro) y en **Operador asignado** (citas). Se puede cambiar en cada ficha; por ejemplo, para asignar una visita a domicilio a otra persona.
- En el registro y en la agenda puedes filtrar por operador.
- Si das de baja a un operador, las visitas y citas que ya tienen su nombre lo conservan.

> **Importante: los operadores no son cuentas con contraseña.** Sirven para saber quién hizo cada cosa, no para impedir el acceso. Cualquiera que use la app puede elegir cualquier nombre. La app está pensada para que la tienda use **una sola cuenta de Google** en todos los dispositivos. Si cada persona entrara con su propia cuenta de Google, no vería la hoja de datos ni la carpeta de fotos, que son de la cuenta que las creó.

## 4. Fotos y documentos

Cada visita del registro, cita y reparación tiene un botón **📎 Archivos** (entre paréntesis, cuántos tiene):

- **📷 Hacer foto:** en el móvil abre la cámara.
- **🖼️ Fotos de la galería:** elige una o varias fotos ya hechas.
- **📄 Documento:** cualquier otro archivo: PDF, Word, Excel, presupuestos, facturas, manuales… También se pueden elegir varios a la vez.
- **Descripción (opcional):** se aplica a lo que subas a continuación (por ejemplo, "Factura del proveedor").
- **Desde el ordenador con el móvil:** en la ventana de archivos, abre **Hacerlo desde el móvil (código QR)** y escanéalo. El móvil abre directamente esa ficha: pulsas **Conectar con Google**, haces la foto o eliges el archivo, y en el ordenador aparece solo en unos segundos.

Detalles:

- Las **fotos** se reducen antes de subirlas (1600 píxeles como mucho) para que suban rápido. Los **documentos** se suben tal cual, sin modificarlos.
- **Tamaño máximo: 50 MB por archivo.** Los archivos de más de 5 MB tardan más en subir, sobre todo con datos móviles.
- **Abrir** muestra el archivo con el visor de Google Drive (PDF, Word, Excel e imágenes se ven sin descargarlos).

### Enviar un archivo por WhatsApp

Cada foto o documento tiene dos formas de enviarlo:

- **💬 Enviar enlace** (en todos los dispositivos): la app hace que el archivo se pueda ver con su enlace y abre la ventana de WhatsApp con el teléfono del cliente y un mensaje con el enlace (plantilla **"Enviar documento"**). Si eliges otra plantilla, el enlace se añade al final igualmente. Si el archivo es de una visita del registro, el mensaje queda en su **seguimiento**.
  - **Privacidad:** cualquiera que tenga el enlace puede ver el archivo (no aparece en buscadores, pero si el cliente lo reenvía, otros podrán abrirlo). La primera vez la app pide confirmación. Mientras está compartido aparece **🔗 Enlace público activo**, y con **🔒 Dejar de compartir** el enlace deja de funcionar. No lo uses para documentos con datos delicados (DNI, cuentas bancarias…).
- **📤 Compartir** (solo en los dispositivos que lo permiten, sobre todo móviles): abre el menú **Compartir** del sistema con el archivo en sí; eliges WhatsApp y el contacto, y el cliente lo recibe como adjunto normal. En los documentos, el primer toque lo prepara (lo descarga) y hay que tocar otra vez **Compartir ahora**: el móvil solo abre el menú justo después de un toque. Este envío no queda en el seguimiento, porque la app no puede saber a quién se mandó.
- El **buscador del registro** también encuentra las visitas por el nombre o la descripción de sus archivos.
- Si borras una visita o una cita, la app borra también sus fotos y documentos.
- Todo se guarda en la carpeta **"Agenda Ferretería – Fotos"** de tu Google Drive y **ocupa espacio de tu cuenta de Google** (15 GB gratis, compartidos con Gmail y Google Fotos).

## 5. Calendarios

En **Ajustes → Calendarios** eliges dónde se guarda cada tipo de cita. Recomiendo crear en Google Calendar un calendario **"Visitas a clientes"** aparte: así puedes mostrarlo u ocultarlo en el móvil y compartirlo con quien hace las visitas. También puedes usar el principal para todo, porque las citas ya se distinguen por color:

- **Verde:** visita a cliente
- **Azul:** cita en tienda
- **Naranja:** reparación

## 6. Registro de visitas y etiquetas

- **Ficha de la visita:** **+ Nueva visita** abre una ventana con el formulario. Tocando cualquier visita (en la lista, la tabla o el kanban) se abre su ficha para editarla. Al editar, la ficha incluye también el seguimiento y los botones de WhatsApp, fotos, historial del cliente, crear cita y borrar. Si cierras la ventana con cambios sin guardar, la app pregunta antes.
- **Tres formas de ver el listado** (se recuerda la última elegida en cada dispositivo):
  - **Lista:** tarjetas con todos los datos, botones y el seguimiento desplegable.
  - **Tabla:** una fila por visita. Pulsa el título de una columna para ordenar por ella; vuelve a pulsarlo para invertir el orden.
  - **Kanban:** columnas por **estado** (en el orden de Ajustes) o por **operador**. En el ordenador, arrastra una tarjeta a otra columna para cambiarle el estado o el operador; en el móvil, usa el desplegable de cada tarjeta. Si el kanban tiene más columnas de las que caben, se desplaza de lado.
- Los filtros de búsqueda (texto, estado, operador, fechas y etiquetas) se aplican a las tres vistas. En **Estado**, la opción **Sin terminar** muestra todas las visitas que no están en un estado final.
- **Cambiar el estado:** en la ficha, con el desplegable de cada tarjeta de la lista o arrastrando en el kanban.

### Estados de las visitas

En **Ajustes → Estados de las visitas** defines los pasos por los que pasa una visita. Vienen estos, que puedes cambiar: *Pendiente → Pedido al proveedor → Avisado al cliente → Resuelto*.

- **Orden:** el de la lista (botón ↑ para subir). Es el orden de las columnas del kanban, y una visita nueva empieza en el primer estado.
- **Color:** se usa en las etiquetas de estado y en la cabecera de cada columna del kanban.
- **Estado final:** marca los estados en los que la visita está terminada (por ejemplo, Resuelto). Esas visitas se ven atenuadas y el filtro **Sin terminar** las oculta.
- **Renombrar** un estado: la app pregunta si quieres cambiar también las visitas que lo tienen.
- **Eliminar** un estado: las visitas que lo tienen lo conservan y se ven en gris, con una columna "(fuera de la lista)" en el kanban, hasta que les cambies el estado.
- Los estados se guardan en la pestaña **Estados** de la hoja de datos, así que son los mismos en todos los dispositivos.
- Los estados de las **reparaciones** de la agenda (Recibido, En reparación…) son otros y no se configuran aquí.
- **Fecha y hora** se rellenan solas con el momento actual.
- Si escribes el nombre de un cliente que ya vino, el teléfono se completa solo.
- **Etiquetas:** pulsa las que quieras para marcarlas, o escribe una nueva y pulsa **Añadir**. Para quitar una de la lista, ve a **Gestionar etiquetas**; las visitas que ya la tienen la conservan.
- **Búsqueda:** escribe palabras (sin preocuparte de tildes ni mayúsculas). Si marcas varias etiquetas, salen las visitas que tienen **todas** ellas.
- **Seguimiento:** debajo de cada visita, despliega **Seguimiento** para ver sus acciones en orden de fecha y añadir otra (fecha, hora y texto libre). Si no tocas la fecha y la hora, se guarda el momento exacto; para apuntar algo de otro día, cámbialas. Cada acción muestra **quién la hizo** ("por Ana"): por defecto el operador elegido arriba, que se puede cambiar en **Hecha por**. Se puede editar o borrar. El texto de las acciones también se busca desde el buscador del registro. Las acciones están en la pestaña **Acciones** de la hoja de datos; la columna "Cliente (referencia)" es solo para leerla cómodamente en Google Sheets.
- Cada visita tiene botones para editar, marcar como resuelta, enviar WhatsApp, ver el historial del cliente y crear una cita a partir de ella.

## 7. WhatsApp

El botón **WhatsApp** abre una ventana con el teléfono y el mensaje ya escrito a partir de una plantilla, que puedes retocar. Al pulsar **Abrir WhatsApp** se abre WhatsApp (la app del móvil, WhatsApp Desktop o WhatsApp Web) con ese chat y el mensaje listo: **tú pulsas enviar**.

- Los números de 9 cifras se tratan como españoles (se añade el +34). Para otros países, escribe el número con `+` y el prefijo.
- Las plantillas se editan en **Ajustes → Plantillas de WhatsApp**. Datos que se rellenan solos: `{cliente}`, `{fecha}`, `{hora}`, `{articulo}`, `{presupuesto}`, `{direccion}`, `{necesidad}`, `{tienda}` y `{operador}`. Si un dato está vacío, por ejemplo el presupuesto, la línea que lo contiene no se incluye en el mensaje.
- **Mensajes guardados en el seguimiento:** si envías un WhatsApp desde una visita del registro, al pulsar **Abrir WhatsApp** se crea una acción "💬 Mensaje WhatsApp" en el seguimiento de esa visita, con el texto del mensaje, la hora y quién lo envía (se elige en la propia ventana). Ten en cuenta que la app no puede saber si luego pulsaste "enviar" en WhatsApp: lo que queda registrado es que el mensaje se preparó y se abrió WhatsApp. Si al final no lo envías, borra esa acción. Los mensajes enviados desde la agenda o con el botón **WhatsApp…** suelto no se guardan, porque no van ligados a una visita.
- Pon el nombre de tu negocio en **Ajustes → Datos del negocio** para que salga en los mensajes.

> **Por qué no se envía solo:** el envío automático requiere la API oficial de WhatsApp Business (Meta). Eso supone verificar la empresa, tener un servidor, usar plantillas aprobadas por Meta y pagar por conversación. Para el volumen de una tienda, abrir el chat con el mensaje escrito es lo práctico y no cuesta nada.

## 8. Proveedores de llaves

Por defecto, Ibermadrid, Marcabel e Illanes **buscan en Google** (por ejemplo, "Ibermadrid llave TE8"). Para que la búsqueda vaya directa a la web de cada proveedor:

1. Entra en su web (con tu usuario si es zona profesional) y busca una referencia, por ejemplo `TE8`.
2. Copia la dirección de la página de resultados, por ejemplo `https://web.es/buscar?q=TE8`.
3. Cambia `TE8` por `{q}` y pégala en **Editar** de ese proveedor: `https://web.es/buscar?q={q}`.

Si al buscar la dirección no cambia, esa web no permite enlazar búsquedas directamente: deja la búsqueda en Google.

## Limitaciones

- **Llaves:** la app abre la búsqueda en cada proveedor (una pestaña por proveedor), no junta los resultados en una pantalla. Para juntarlos haría falta un servidor que lea sus webs, y las zonas de profesionales piden tu usuario.
- **WhatsApp:** no envía mensajes automáticamente (ver arriba).
- **Volumen del registro:** la búsqueda carga todo el registro en el navegador. Va bien con varios miles de visitas; muestra como mucho las 200 más recientes de cada búsqueda.
- **Permiso de Google (1 hora):** Google no da a las apps que funcionan solo en el navegador permisos de más de una hora. La app lo guarda en el dispositivo (sobrevive a recargar la página) y lo renueva sola con el primer toque cuando va a caducar: la ventana de Google se abre y se cierra sola, sin elegir cuenta ni aceptar nada. Solo volverá a pedir la cuenta si se cierra la sesión de Google en ese navegador, si se borran los datos del navegador o si pulsas **Desconectar**.
- **Fotos y operadores:** requieren que todos los dispositivos usen la misma cuenta de Google (ver el apartado 3).
- **Ediciones simultáneas:** si dos personas editan la misma visita a la vez, se guarda la última.
