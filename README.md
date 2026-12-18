# Aplicacion-de-becas

BecasApp, aplicación para Android que busca convocatorias de becas y muestra otras relacionadas.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Sistema de recomendación y difusión de información sobre convocatorias de becas de estudios para colombianos orientadas a ciencias de la computación |
| Autores | Daniel Vargas Cano, Carlos Andres Jimenez Castrillon |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2022 |
| Repositorios del trabajo | [C18-Aplicacion-de-becas](https://github.com/cardel-trabajos-de-grado/C18-Aplicacion-de-becas): aplicación para Android |
| Repositorio original | [Charly991221/Aplicacion-de-becas](https://github.com/Charly991221/Aplicacion-de-becas) |

## De qué trata

El trabajo desarrolla un sistema que recomienda y difunde convocatorias de becas para colombianos en áreas de ciencias de la computación. Este repositorio contiene la aplicación móvil. El servidor, donde están las becas y el cálculo de las recomendaciones, no está incluido.

## Cómo funciona

1. La persona se registra con sus datos, una contraseña y cinco temas de interés.
2. La pantalla principal muestra una lista de becas. Otras dos permiten buscarlas por texto y ver las relacionadas.
3. El detalle de una beca presenta el nombre, la descripción, el lugar, la entidad, el tipo de estudio y el enlace de la convocatoria.
4. Desde el detalle se califica la beca.
5. El perfil permite cambiar los datos personales, los intereses y la contraseña, o eliminar la cuenta.

La aplicación envía cada acción en formato JSON, con peticiones `POST`, a un servidor alojado en Heroku:

| Ruta | Uso |
|---|---|
| `/` | Lista, búsqueda y becas relacionadas |
| `/registrar`, `/validar`, `/sesion` | Registro, validación e ingreso |
| `/addrating` | Calificación de una beca |
| `/modificarp`, `/modificari`, `/modificarc` | Cambio de datos personales, intereses y contraseña |
| `/eliminar` | Eliminación de la cuenta |

## Tecnologías

- Java 8 y Android, con versión mínima de SDK 23 y objetivo 30
- Volley para las peticiones al servidor
- Chaquopy 10.0.1, complemento de Gradle que integra Python en Android

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `BecasApp/app/src/main/java/com/example/becasapp/` | Pantallas y lógica de la aplicación |
| `BecasApp/app/src/main/res/` | Diseños e imágenes |
| `BecasApp/app/src/main/Trabajo-de-grado` | Referencia a otro repositorio, sin contenido |
| `BecasApp/app/build.gradle` | Dependencias y configuración de Python |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Abrir `BecasApp/` en Android Studio.
2. Cambiar `buildPython`, en `app/build.gradle`, por la ruta de un Python 3.8 local.
3. Sincronizar Gradle y ejecutar la aplicación en un emulador o un teléfono.

El registro, las búsquedas y las recomendaciones dependen del servidor. No se comprobó si la dirección de Heroku escrita en el código sigue activa.

## Limitaciones

- `Trabajo-de-grado` es un submódulo de git sin archivo `.gitmodules`, por lo que no se puede descargar al clonar.
- El algoritmo de recomendación no se puede revisar desde este repositorio.
- Las únicas pruebas son las de ejemplo que crea Android Studio.

## Licencia

El repositorio no declara licencia.
