# Aprende darija · ElHossenlive

Programa sencillo y familiar para empezar con frases útiles en:

- español
- darija marroquí, con transliteración clara y escritura árabe
- árabe
- francés

## Cómo abrirlo

Abre `index.html` en el navegador del móvil o del ordenador. No necesita
internet, cuentas ni instalación: todo está en ese único archivo.

## Qué puedes hacer

- Estudiar 30 frases en tarjetas, por categorías: saludos, familia, comida,
  fútbol, gaming y ayuda.
- Buscar una frase y mostrar u ocultar su traducción.
- Escuchar la frase en darija, árabe o francés con la voz del navegador
  (`speechSynthesis`), si el navegador la ofrece. Si no la ofrece, la página
  muestra un aviso.
- Marcar frases como aprendidas y ver tu progreso.
- Jugar a un cuestionario de 10 preguntas de opción múltiple, con puntos y
  récord.

El progreso y el récord se guardan solo en tu navegador, con `localStorage`.
No se envía nada a ningún servidor.

## Nota sobre el darija

El darija se habla de formas un poco distintas según la ciudad y la persona.
La pronunciación y la escritura pueden variar, así que esto es una ayuda
sencilla para empezar, no un curso perfecto.

En la transliteración, `kh` suena como una «j» fuerte y el número `3` marca
un sonido de garganta propio del árabe.

## Para quien edita el código

Las frases están en la lista `FRASES`, al principio del script de
`index.html`. Cada frase tiene `categoria`, `es`, `darija`, `darijaAr`,
`arabe`, `arabeAr` y `fr`. Añade frases comunes y revisadas; no inventes
formas raras.

Todo el contenido es original y familiar. Sin marcas de terceros.
