# 🔄 Convertidor ElHossenlive

Convierte imágenes a **PNG, JPG o WebP** y cambia su tamaño.
Es un solo archivo (`index.html`), funciona sin conexión y **no sube nada a
ningún servidor**: todo pasa en tu móvil u ordenador.

## Cómo se usa

1. Abre `index.html` en tu navegador. No hace falta instalar nada.
2. Elige **una o varias imágenes**. Verás el nombre, el tamaño en píxeles y
   cuánto pesa cada una.
3. Elige el formato nuevo:
   - **PNG** — calidad total, guarda transparencias, pesa más.
   - **JPG** — pesa poco, ideal para fotos; no guarda transparencias
     (puedes elegir el color de fondo que las sustituye).
   - **WebP** — moderno y ligero. Solo funciona si tu navegador sabe crearlo:
     la página lo comprueba y, si no puede, apaga el botón y te avisa.
4. Elige el tamaño nuevo: igual que la original, por **porcentaje** o por
   **ancho/alto** en píxeles, con opción de **mantener la proporción**
   para que la imagen no se deforme.
5. Para JPG/WebP puedes ajustar la **calidad** (85 % va muy bien casi siempre).
6. Pulsa **✨ Convertir imágenes** y descarga cada resultado con su botón,
   **una a una**. Verás el tamaño y el peso nuevos comparados con los de antes.

## Solo imágenes (sin vídeo ni audio), ¿por qué?

Convertir vídeo o audio de verdad necesita programas muy pesados que no caben
en una sola página sencilla sin usar librerías de fuera, y aquí no queremos
cargar nada de internet ni subir tus archivos a ningún servidor. Por eso esta
versión hace bien una cosa —imágenes— y lo dice claro en la propia página.

## Qué tiene dentro

- Sin librerías, sin CDN y sin recursos externos: todo está en el mismo archivo.
- Detección real de soporte WebP (algunos navegadores devuelven PNG en
  silencio; la página lo detecta y avisa en vez de entregar un archivo falso).
- Responsive: se adapta a móvil y ordenador.
- Accesible: etiquetas en todos los controles, foco visible al navegar con
  teclado y avisos leíbles por lector de pantalla.

## Limitaciones conocidas

- Solo convierte formatos que tu navegador sepa abrir (JPG, PNG, WebP, GIF,
  BMP… según el navegador). Por ejemplo, HEIC de algunos móviles puede no abrirse.
- Un GIF con movimiento se convierte guardando solo la primera imagen.
- Las descargas son de una en una (no hay archivo ZIP).
- Imágenes enormes pueden tardar o fallar en aparatos con poca memoria.
- Al agrandar mucho una imagen puede verse un poco borrosa: es normal,
  no se pueden inventar detalles que no existían.

## Privacidad

Nada sale de tu aparato: no hay servidores, cuentas ni seguimiento.
Puedes usarlo sin conexión una vez abierta la página.

---
Hecho con ❤️ para ElHossenlive · Fútbol de Marruecos y gaming
