# Portal Rural El Progreso

Este proyecto es una pagina estatica (HTML y CSS embebido) que presenta a la "Comunidad Rural El Progreso" y guia a usuarios interesados en agricultura, ganaderia y la inscripcion a la comunidad.

## Estructura principal

1. **Cabecera (`<header>`)**
   - Imagen de fondo con gradiente oscuro, titulo grande en fuente serif y subtitulo que comunica el compromiso con practicas sostenibles.
   - Usa fuentes de Google Fonts (`Playfair Display` para titulares y `Roboto` para el resto).

2. **Navegacion fija (`<nav>`)**
   - Barra horizontal pegajosa con enlaces internos a las secciones de Agricultura, Ganaderia e Inscripcion.
   - Estilo consistente: fondo verde primario y texto blanco.

3. **Contenido principal (`<main>`)**
   - Contiene tres secciones con tarjetas (`.card`):
     * **Agricultura:** muestra produccion de maiz con leyenda de produccion semanal.
     * **Ganaderia:** presenta la produccion lechera semanal y describe el tipo de ganado y el proceso.
     * **Inscripcion:** incluye un formulario de ingreso con campos para nombre, edad y contacto, ademas de mensajes de error y exito.
   - Cada tarjeta tiene fondo blanco, sombra y bordes redondeados.

4. **Pie de pagina (`<footer>`)**
   - Repite la paleta verde con texto blanco que menciona la ubicacion (Antioquia, Colombia) y la filosofia sostenible.

## Estilos y diseno

- Variables CSS para colores primario, secundario, texto, acentos y mensajes de estado.
- Diseno movil sensible con ajustes en titulos y navegacion cuando la pantalla es estrecha (<680px).
- Formulario en grid con campos bien espaciados, enfoque resaltado y mensajes de error/success inline.

## Interactividad (JavaScript inline)

- Captura el evento `submit` del formulario para evitar reenio real.
- Valida:
  * Nombre minimo de 2 caracteres.
  * Edad numerica mayor a 12 anos.
  * Numero de contacto con exactamente 10 digitos.
- Muestra mensajes de error especificos debajo de cada campo y revela un mensaje de exito al enviar correctamente.
- Limpia errores previos al volver a escribir en cada campo.

## Notas adicionales

- Todo el CSS y el JavaScript estan incluidos dentro del mismo archivo `index.html`.
- Las imagenes externas y las fuentes remotas requieren conexion para cargar correctamente, pero el resto funciona offline.


