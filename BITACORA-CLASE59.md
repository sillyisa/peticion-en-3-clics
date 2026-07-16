# Bitácora Clase 59
```

## Datos

Nombre:Isabela Castilla Berrío.
Fecha:16/07/2026
Clase: 59
Repositorio:peticion-en-3-clics
Rama:clase-59-n8n-telegram-readme

## Comunicaciones

¿Qué es una notificación no sensible?
Una notificación que no contenga información comprometedora del usuario, como: cédula, nombre completo, dirección, clave.
¿Por qué un README ayuda a transferir el proyecto?
Ayuda porque reune toda la información esencial de un proyecto para que el usuario pueda entender el funcionamiento sin depender del desarrollador principal.
¿Qué debe entender otra persona al leer el README?
Puede entender de qué trata un proyecto, el objetivo, las tecnologías utilizadas, los comandos usados, las variables de entorno, rutas, flujo, privacidad y la advertencia. 
## Jurídico

¿Por qué Telegram no debe recibir datos personales?
Porque al ser datos que deben permanecer muy cuidados y privados, estar en una plataforma como telegram facilitaria que cualquier persona tenga acceso a ellos.
¿Por qué no se debe enviar el PDF por Telegram?
Porque contiene nombres, descripciones, fechas. Información que debe permanecer entre las personas adecuadas.
¿Qué límites tiene la automatización?
La automatización es una gran herramienta, pero tiene un limite que debe ser tratado por manos humanas. Dejar todas las tareas a la automatización nos pone en riesgo de automatizar mensajes inseguros que expongan información privada. Por eso, depende de instrucciones y datos, asi como de supervición y mantenimiento.
## Tecnología

¿Qué variable guarda el webhook de n8n?
el id del chat.
¿Qué archivo se creó para notificar?
notificacion.service.js
¿Qué datos se envían a n8n?
evento, causaid, mensaje.
¿Qué pasa si n8n falla?
La notificación no es enviada.
## Debate en clase

Respuesta personal:Debe enviar solo una alerta general debido para preservar la privacidad del usuario. Compartir demás información sensible expone y pone en riesgo la seguridad del usuario, permitiendo que sea más facil el robo de identidad o de información. Enviar la alerta general es un acto de responsabilidad por parte de los desarrolladores para crear un espacio seguro y controlable.

## Evidencia

Webhook n8n configurado o documentado:SÍ.

Mensaje Telegram definido:SÍ.

Commit realizado:git commit -m "Clase 59 agrega automatizacion n8n y telegram no sensible"

Observaciones: