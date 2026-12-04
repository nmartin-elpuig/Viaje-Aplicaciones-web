#  Práctica: Organiza un viaje a Menorca con Google

## 1. Introducción

En este proyecto vamos a organizar un viaje de 7 días a Menorca utilizando diferentes herramientas de Google.

El objetivo es aprender a gestionar el correo electrónico, configurar filtros, comprobar los protocolos de seguridad, crear un presupuesto, organizar un calendario compartido y planificar una ruta turística mediante Google Maps.

El destino elegido es Menorca, una isla de las Islas Baleares conocida por sus playas, calas de aguas cristalinas, pueblos y paisajes naturales.

El presupuesto máximo disponible para el viaje es de **1.500 €**.

# 2. Herramientas de Google utilizadas

| Herramienta | Propósito | Categoría |
|---|---|---|
| Gmail | Enviar y recibir correos electrónicos | Comunicación |
| Google Calendar | Organizar eventos y actividades | Productividad |
| Google Maps | Crear la ruta turística por Menorca | Navegación |
| Google Sheets | Crear el presupuesto del viaje | Productividad |
| Google Drive | Guardar y compartir archivos | Almacenamiento |
| Google Docs | Crear documentos | Productividad |


# 3. FASE 1: El correo electrónico

## 3.1. Crear dos cuentas de Google

Para realizar las pruebas se necesitan dos cuentas de Google: una cuenta principal y otra cuenta de un compañero o secundaria.

Estas cuentas permitirán comprobar el envío y la recepción de correos electrónicos relacionados con la organización del viaje.

**Cuenta principal:** nmartin@elpuig.xeill.net

**Segunda cuenta:** nachofcb99@gmail.com

## 3.2. Diferencias entre IMAP y POP3

IMAP y POP3 son dos protocolos utilizados para acceder al correo electrónico.

**IMAP:**

Permite consultar los correos desde diferentes dispositivos manteniendo los mensajes sincronizados con el servidor.

Por ejemplo, si leemos un correo desde el móvil, también aparecerá como leído en el ordenador.

**POP3:**

Permite descargar los correos electrónicos desde el servidor al dispositivo. Dependiendo de la configuración, los mensajes pueden permanecer en el servidor o eliminarse después de descargarlos.

| IMAP | POP3 |
|---|---|
| Sincroniza los mensajes entre dispositivos. | Descarga los mensajes al dispositivo. |
| Permite consultar el correo desde varios dispositivos. | Está más orientado a descargar los mensajes. |
| Los cambios se sincronizan con el servidor. | No mantiene la misma sincronización. |

## 3.3. Crear una etiqueta en Gmail

Se ha creado una etiqueta llamada IMPORTANTE y se le ha asignado el color verde para identificar fácilmente los mensajes relacionados con la organización del viaje a Menorca.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/68f79611-85c8-4b07-a544-feb783732d84" />


## 3.4. Crear cinco filtros en Gmail

Se han creado cinco filtros para organizar automáticamente los mensajes recibidos.

Los filtros utilizados son:

1. Correos relacionados con los vuelos o el ferry.
2. Correos de reservas de alojamiento.
3. Correos de actividades y excursiones.
4. Correos de un remitente específico.
5. Correos relacionados con el presupuesto del viaje.

Los filtros permiten clasificar los mensajes según el remitente, el asunto o determinadas palabras.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8eade28c-178d-42d9-87ae-e0e758c04894" />


## 3.5. Respuesta automática de vacaciones

Se ha configurado una respuesta automática en Gmail con el mensaje:

"Estoy de vacaciones en Menorca durante siete días. Responderé a tu correo cuando vuelva."

Esta respuesta sirve para informar automáticamente a las personas que envían un correo de que no estamos disponibles temporalmente.

<img width="1374" height="450" alt="image" src="https://github.com/user-attachments/assets/85591066-211f-4f93-94da-c53b59321d76" />


---

# 4. FASE 2: Comprobar el acceso

## 4.1. Comprobar la configuración IMAP

Se debe comprobar que el acceso IMAP está activado y revisar los parámetros de configuración de la cuenta.

Esto permite verificar que el correo puede sincronizarse correctamente con otros dispositivos o aplicaciones.

(CAPTURA: capturas/configuracion-imap.png)

## 4.2. Enviar correos entre las dos cuentas

Se han utilizado dos sesiones diferentes de Gmail para enviar un mensaje desde una cuenta a la otra.

El mensaje está relacionado con la organización del viaje a Menorca.

**Ejemplo de asunto:** Organización del viaje a Menorca.

Se debe comprobar que el mensaje llega correctamente y recibe la etiqueta correspondiente según los filtros configurados.

**Resultado esperado:** El correo llega a la segunda cuenta y se organiza automáticamente.

(CAPTURA: capturas/envio-correo.png)

(CAPTURA: capturas/correo-recibido-etiqueta.png)

## 4.3. Comprobar la respuesta automática

Se ha enviado un correo de prueba a la cuenta que tiene activada la respuesta automática.

Se debe comprobar que el destinatario recibe el mensaje automático de vacaciones.

(CAPTURA: capturas/prueba-respuesta-automatica.png)

## 4.4. Revisar las cabeceras del correo electrónico

Las cabeceras originales de un correo permiten comprobar información relacionada con su envío y autenticación.

Los tres mecanismos principales son:

- **SPF:** comprueba si el servidor que envía el correo está autorizado para utilizar el dominio.
- **DKIM:** utiliza una firma digital para comprobar que el mensaje está asociado al dominio que lo envía y que no ha sido modificado.
- **DMARC:** establece políticas para gestionar los mensajes que no superan las comprobaciones SPF o DKIM.

(CAPTURA: capturas/cabeceras-spf-dkim-dmarc.png)

## 4.5. Lista de pruebas del correo

Se ha preparado una lista de pruebas para comprobar que los filtros y la respuesta automática funcionan correctamente.

(CAPTURA: capturas/pruebas-correo.png)

---

# 5. FASE 3: El viaje a Menorca

## 5.1. Descripción del viaje

El destino elegido para este proyecto es Menorca, situada en las Islas Baleares.

El viaje tendrá una duración de siete días y permitirá conocer diferentes zonas de la isla, visitar playas, descubrir pueblos y disfrutar de sus paisajes.

El transporte hasta la isla se realizará en avión o ferry, según la opción elegida y el presupuesto disponible.

Para desplazarse por Menorca se plantea utilizar un coche de alquiler, ya que permite visitar diferentes calas y localidades con mayor libertad.

## 5.2. Itinerario de siete días

### Día 1: Llegada a Menorca y visita a Ciutadella

El primer día estará dedicado a llegar a Menorca, instalarse en el alojamiento y conocer Ciutadella.

Actividades:
- Llegada a la isla.
- Traslado al alojamiento.
- Visita al centro histórico de Ciutadella.
- Paseo por el puerto.
- Cena y descanso.

(CAPTURA: capturas/dia1-ciutadella.png)

### Día 2: Calas del sur

El segundo día estará dedicado a conocer algunas de las calas más conocidas de Menorca.

Actividades:
- Visitar Cala Turqueta.
- Disfrutar de sus aguas cristalinas.
- Visitar Cala Macarella.
- Pasear y disfrutar del paisaje.
- Regresar al alojamiento.

(CAPTURA: capturas/dia2-calas-sur.png)

### Día 3: Norte de Menorca

El tercer día se visitará la zona norte de la isla.

Actividades:
- Visitar Cala Pregonda.
- Disfrutar de sus paisajes naturales.
- Visitar el pueblo de Fornells.
- Subir al Monte Toro para contemplar las vistas de Menorca.

(CAPTURA: capturas/dia3-norte-menorca.png)

### Día 4: Parque Natural y Faro de Favàritx

El cuarto día estará dedicado a conocer la naturaleza de Menorca.

Actividades:
- Visitar el Parque Natural de s'Albufera des Grau.
- Disfrutar de sus paisajes y senderos.
- Visitar el Faro de Favàritx.
- Hacer fotografías y disfrutar del entorno natural.

(CAPTURA: capturas/dia4-albufera-favaritx.png)

### Día 5: Binibeca y el sureste

El quinto día se visitará la zona sureste de la isla.

Actividades:
- Pasear por Binibeca Vell.
- Visitar la playa de Binibèquer.
- Conocer Cales Coves.
- Visitar la fortaleza de La Mola.
- Pasear por el puerto de Cales Fonts, en Es Castell.

(CAPTURA: capturas/dia5-binibeca.png)

### Día 6: Cultura y Cala Mitjana

El sexto día estará dedicado a conocer el patrimonio histórico y disfrutar de otra playa.

Actividades:
- Visitar la Naveta des Tudons.
- Conocer la historia de la cultura talayótica.
- Visitar Cala Mitjana.
- Disfrutar de la playa y del paisaje.

(CAPTURA: capturas/dia6-cultura-mitjana.png)

### Día 7: Son Bou y regreso

El último día estará dedicado a disfrutar de las últimas horas en Menorca.

Actividades:
- Visitar la playa de Son Bou.
- Disfrutar de un último baño.
- Recoger el equipaje.
- Traslado al aeropuerto o puerto.
- Regreso al lugar de origen.

(CAPTURA: capturas/dia7-son-bou.png)

## 5.3. Crear la ruta en Google Maps

Se ha utilizado Google Maps para planificar el recorrido de los siete días por Menorca.

La ruta incluye diferentes localidades, playas, calas y lugares turísticos.

El objetivo es organizar los desplazamientos y facilitar la visita a los diferentes puntos de interés de la isla.

**Enlace a la ruta de Google Maps:**

(PEGA AQUÍ EL ENLACE REAL DE TU RUTA DE GOOGLE MAPS)

(CAPTURA: capturas/ruta-google-maps.png)

## 5.4. Crear el presupuesto en Google Sheets

Se ha creado una hoja de cálculo para organizar los gastos del viaje.

El presupuesto máximo disponible es de 1.500 €.

La distribución orientativa del presupuesto es:

| Concepto | Presupuesto |
|---|---:|
| Transporte de ida y vuelta | 350 € |
| Alojamiento | 600 € |
| Comidas | 350 € |
| Transporte por la isla | 120 € |
| Actividades y otros gastos | 80 € |
| **TOTAL** | **1.500 €** |

Estos importes son una distribución orientativa y deberán ajustarse a las fechas, el número de viajeros y los precios reales de las reservas.

Se utilizan fórmulas para calcular automáticamente el total de los gastos.

**Fórmula para sumar los gastos:**

`=SUM(B2:B6)`

También se utiliza la función IF para mostrar una alerta cuando se supera el presupuesto.

**Ejemplo de fórmula IF:**

`=IF(B7>1500,"PRESUPUESTO SUPERADO","PRESUPUESTO CORRECTO")`

De esta manera, podemos comprobar si el viaje se mantiene dentro del presupuesto establecido.

**Enlace a Google Sheets:**

(PEGA AQUÍ EL ENLACE REAL DE TU HOJA DE CÁLCULO)

(CAPTURA: capturas/presupuesto-google-sheets.png)

## 5.5. Compartir la hoja de cálculo

La hoja de cálculo se comparte con el profesor o con un compañero mediante permisos de visualización.

De esta forma, otras personas pueden consultar el presupuesto sin modificar los datos.

**Enlace para compartir la hoja:**

(PEGA AQUÍ EL ENLACE COMPARTIBLE DE GOOGLE SHEETS)

(CAPTURA: capturas/permisos-google-sheets.png)

## 5.6. Crear un calendario compartido

Se ha creado un calendario en Google Calendar llamado CALENDAR_MENORCA.

En este calendario se incluyen las fechas de inicio y finalización del viaje y las actividades programadas para cada uno de los siete días.

Se han organizado las actividades mediante eventos para facilitar la planificación.

**Enlace al calendario:**

(PEGA AQUÍ EL ENLACE COMPARTIBLE DE GOOGLE CALENDAR)

(CAPTURA: capturas/calendario-menorca.png)

## 5.7. Crear un evento repetido

Se ha creado un evento relacionado con la organización del viaje con una fecha de finalización determinada.

También se ha añadido un invitado para comprobar el funcionamiento de las invitaciones y las respuestas de los participantes.

Se ha configurado un recordatorio para evitar olvidar el evento.

(CAPTURA: capturas/evento-repetido.png)

(CAPTURA: capturas/invitacion-recordatorio.png)

## 5.8. Crear una lista de tareas y reservas

Se ha preparado una lista de tareas para organizar las reservas y las fechas importantes del viaje.

| Tarea | Estado |
|---|---|
| Reservar avión o ferry | Pendiente |
| Reservar alojamiento | Pendiente |
| Organizar el transporte por Menorca | Pendiente |
| Preparar las visitas turísticas | Pendiente |
| Organizar las comidas | Pendiente |
| Revisar el presupuesto | Pendiente |
| Preparar el equipaje | Pendiente |

(CAPTURA: capturas/lista-tareas-reservas.png)

## 5.9. Compartir el calendario

Se ha compartido el calendario con un compañero mediante permisos de visualización de los detalles de los eventos.

Esto permite que la otra persona pueda consultar las actividades y la planificación del viaje.

(CAPTURA: capturas/calendario-compartido.png)

---

# 6. FASE 4: Permisos y pruebas

## 6.1. Comprobar los permisos de acceso

Se han revisado los permisos de los archivos y del calendario para comprobar que cada persona tiene únicamente los permisos necesarios.

Se comprueba que:
- El archivo de Google Sheets tiene los permisos adecuados.
- El calendario está compartido correctamente.
- Los invitados pueden consultar los eventos según los permisos establecidos.

(CAPTURA: capturas/permisos-archivos-calendario.png)

## 6.2. Comprobar la verificación en dos pasos

Se debe comprobar que la verificación en dos pasos está activada en la cuenta de Google.

Esta función añade una capa adicional de seguridad porque, además de la contraseña, requiere una segunda forma de verificación para iniciar sesión.

(CAPTURA: capturas/verificacion-dos-pasos.png)

## 6.3. Lista final de pruebas

La siguiente tabla recoge las comprobaciones que se deben realizar durante el proyecto.

| Nº | Prueba | Resultado esperado |
|---|---|---|
| 1 | Enviar un correo entre dos cuentas | El correo llega correctamente |
| 2 | Crear una etiqueta | La etiqueta aparece en Gmail |
| 3 | Asignar el color verde | La etiqueta aparece en verde |
| 4 | Crear cinco filtros | Los filtros aparecen configurados |
| 5 | Activar la respuesta automática | Se envía el mensaje de vacaciones |
| 6 | Comprobar IMAP | El acceso está activado |
| 7 | Comprobar la recepción de un correo | El mensaje llega con la etiqueta correspondiente |
| 8 | Revisar la respuesta automática | Se recibe la respuesta de prueba |
| 9 | Revisar SPF, DKIM y DMARC | Se pueden consultar las cabeceras |
| 10 | Crear una ruta en Maps | Aparecen los destinos y las paradas |
| 11 | Crear el presupuesto | Los gastos se calculan correctamente |
| 12 | Utilizar la función IF | Aparece la alerta del presupuesto |
| 13 | Compartir Google Sheets | El compañero puede visualizarlo |
| 14 | Crear el calendario del viaje | Aparecen las fechas y actividades |
| 15 | Crear un evento repetido | El evento se repite hasta la fecha final |
| 16 | Enviar una invitación | El invitado recibe la invitación |
| 17 | Configurar un recordatorio | El evento tiene un aviso |
| 18 | Crear una lista de reservas | Las tareas aparecen organizadas |
| 19 | Compartir el calendario | El compañero puede consultar los detalles |
| 20 | Activar la verificación en dos pasos | La cuenta tiene protección adicional |

(CAPTURA: capturas/lista-final-pruebas.png)

---

# 7. Conclusión

La realización de este proyecto permite aprender a utilizar diferentes herramientas de Google para organizar un viaje de siete días a Menorca.

Durante la práctica se trabaja con Gmail para gestionar los correos electrónicos, crear filtros y configurar respuestas automáticas.

También se comprueba la configuración de IMAP y los mecanismos de autenticación SPF, DKIM y DMARC.

Con Google Maps se organiza la ruta turística por Menorca, mientras que Google Sheets permite controlar los gastos y comprobar que el presupuesto no supera los 1.500 €.

Por último, Google Calendar permite organizar las actividades, crear eventos, enviar invitaciones y compartir el calendario con otras personas.

En conclusión, este proyecto demuestra cómo las herramientas de Google facilitan la organización, la comunicación, la planificación y el trabajo colaborativo.

---

# 8. Fuentes de información

- [Menorca en 7 días: itinerario turístico](https://menorcanguide.com/es/menorca-en-7-dias/)
- [Qué ver en Menorca en 7 días](https://comeamaviaja.com/que-ver-en-menorca-en-7-dias/)
- [Google Maps](https://maps.google.com/)
- [Google Sheets](https://sheets.google.com/)
- [Google Calendar](https://calendar.google.com/)
- [Gmail](https://mail.google.com/)

---

**Proyecto realizado como práctica de organización de un viaje a Menorca utilizando herramientas de Google.**
