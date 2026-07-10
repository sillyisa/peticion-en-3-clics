# Bitácora Clase 56
```

## Datos

Nombre:Isabela Castilla Berrío
Fecha:9/07/2026
Clase: 56
Repositorio:peticio-en-3-clics
Rama: clase-56-backend-modelo-datos

## Comunicaciones

¿Qué significa Petición en 3 Clics?
Es el reto final que consite en simplificar un proceso comunitario en tres pasos: 1. Crear una causa comunitaria. 2. Registar apoyos comunitarios. 3. Generar un documento colectivo como evidencia organizada.
¿Qué problema comunitario puede ayudar a organizar?
Petición para alumbrado público.
¿Qué evidencia se creó hoy?
 la participación ciudadana también debe cuidar los datos personales.
## Jurídico

¿Por qué no se debe pedir cédula?
Porque no es reelevante pedirlo. 
¿Qué datos son suficientes para un apoyo de práctica?
Un nombre de práctica, comentario opcional y fecha automática.
¿Qué límites tiene la plataforma?

## Tecnología

¿Qué dependencias se instalaron?
npm init -y, npm install express sqlite3 dotenv.
¿Qué tablas se crearon?
config routes controllers public views docs
mkdir public/css public/js
 app.js
.env.example
.gitignore
README.md
docs/flujo-funcional.md
docs/modelo-datos.md
¿Qué rutas se probaron?
/estado, /api/causas, /api/apoyos
¿Qué resultado dio la prueba de crear causa?
{"ok":true,"total":0,"causas":[]}
¿Qué resultado dio la prueba de registrar apoyo?
 -H "Content-Type: application/json" \
  -d '{
    "causa_id": 1,
    "nombre": "Ciudadano de práctica",
    "comentario": "Apoyo esta solicitud porque beneficia a la comunidad."
  }'
## Debate en clase

Respuesta personal:La organización es fundamental en una comunidad debido a la participación organizada, las solicitudes y peticiones deben contar del apoyo comunitario para que sean respondidas y claras. Siendo una manera de usar una tecnologia para todos los miembros debe contar con herramientas que permitan organizar las solicitudes, dejar evidencia, pedir información necesaria.

## Evidencia

Commit realizado:Clase 56 crea backend inicial y modelo de datos

Observaciones: