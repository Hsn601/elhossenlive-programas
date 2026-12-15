# Fútbol Marruecos · ElHossenlive

Página sencilla con los próximos partidos conocidos de Marruecos, cuenta
atrás por días y recordatorio para el calendario.

Partidos incluidos:

- Gabón - Marruecos, 24 de marzo de 2027. Hora por confirmar.
- Marruecos - Lesoto, 28 de marzo de 2027. Hora por confirmar.

## Cómo abrirlo

Abre `index.html` en el navegador del móvil o del ordenador. No necesita
internet, cuentas ni instalación: todo está en ese único archivo.

## Qué puedes hacer

- Ver cuántos días faltan para cada partido. La cuenta es solo por fecha,
  porque no conocemos una hora exacta y no queremos inventarla.
- Descargar un recordatorio `.ics` para un partido o para los dos, y abrirlo
  con tu aplicación de calendario.

El recordatorio es un evento de **día completo** (`VALUE=DATE` en
iCalendar), con la nota «Hora por confirmar» y un aviso para un día antes si
tu aplicación de calendario lo acepta. Revisa la hora cuando se anuncie.

Esta página no muestra resultados ni canales de televisión.

## Cómo actualizar los partidos

Edita la lista `PARTIDOS`, al principio del script de `index.html`. Está
comentada en español paso a paso. En resumen:

1. Copia un bloque de partido completo.
2. Cambia `id`, `local` y `visitante`.
3. Escribe `fecha` como `"AAAA-MM-DD"`.
4. Deja `hora` en `null` si no se conoce. No inventes horas ni resultados.

## Diseño

Rojo y verde, original, sin escudos oficiales copiados y sin marcas de
terceros.
