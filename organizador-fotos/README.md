# 📷 Organizador de fotos y vídeos · ElHossenlive

Un programa sencillo y familiar para mirar tus fotos y vídeos, ver cuánto ocupan, encontrar copias repetidas y descargar un informe.

Funciona **solo en tu dispositivo**: es una única página (`index.html`) sin conexión, sin cuentas y sin recursos externos.

## 🔒 Lo más importante: tus archivos están a salvo

- **Nunca sube** tus fotos ni tus vídeos a ningún sitio.
- **Nunca borra** ningún archivo.
- **Nunca mueve, renombra ni cambia** ningún archivo.
- Solo lee los archivos que tú eliges, dentro de tu navegador, para mostrarte información.
- Quitar un archivo de la lista de la página **no lo borra** de tu móvil u ordenador.
- Si quieres borrar una copia repetida, hazlo tú en tu galería o en tu carpeta, con calma y revisando antes.

## Qué puedes hacer

1. **Elegir varias fotos y vídeos** a la vez, o arrastrarlos y soltarlos en la página.
2. **Ver cada archivo** con vista previa (si el navegador puede mostrar ese formato), nombre, tipo, tamaño fácil de leer y fecha si está disponible.
3. **Marcar archivos grandes** desde un tamaño que tú eliges: 1, 5, 10, 25, 50, 100 o 500 MB.
4. **Buscar duplicados exactos** con la huella digital SHA-256, calculada en tu dispositivo.
5. **Ordenar** por nombre, tamaño, fecha o tipo, y **filtrar** por duplicados exactos, posibles repetidos, grandes, fotos o vídeos.
6. **Ver un resumen**: total de archivos, tamaño total, fotos, vídeos, grandes, duplicados exactos y posibles repetidos.
7. **Descargar un informe** en texto (`.txt`) o en tabla (`.csv`) con los datos de todos los archivos de la lista.

## Duplicado exacto y posible repetido: no es lo mismo

- **Duplicado exacto:** dos archivos tienen la misma huella SHA-256. Son copias exactas, aunque tengan nombres distintos.
- **Posible repetido:** dos archivos tienen el mismo nombre y el mismo tamaño. Pueden ser repetidos, pero **no es seguro**. Por eso la página nunca los llama exactos.

Para ahorrar tiempo y memoria, la huella solo se calcula en archivos que comparten tamaño con otro, porque dos copias exactas siempre pesan lo mismo. La búsqueda va de uno en uno, muestra el progreso y se puede detener.

### Si la huella no se puede calcular

Algunos navegadores solo permiten SHA-256 en contextos seguros. Si tu navegador o la forma de abrir la página no lo permite, la página te avisa con claridad y solo marca posibles repetidos por nombre y tamaño. En ese caso, ningún duplicado queda confirmado como exacto.

Para cuidar la memoria, tampoco se calcula la huella de archivos de más de **512 MB**. Quedan marcados como no comprobados.

## Cómo abrirlo

- Abre `index.html` en tu navegador. No necesita internet ni instalación.
- Si tu navegador no permite la huella SHA-256 al abrir el archivo directamente, sirve la carpeta con un servidor local en tu propio ordenador y abre la página desde ahí. Tus archivos siguen sin salir de tu dispositivo.

## Archivos de este programa

- `index.html` — todo el programa en una sola página: diseño, textos y código. Sin librerías ni recursos externos.
- `README.md` — esta explicación.

## Limitaciones honestas

- La vista previa depende del navegador: algunos formatos de foto o vídeo pueden no mostrarse, aunque el nombre, el tipo, el tamaño y la fecha sí aparecen.
- La fecha que se muestra es la que entrega tu dispositivo para cada archivo; puede no ser la fecha en que se hizo la foto.
- Archivos de más de 512 MB no se comprueban por huella, para no llenar la memoria.
- Este programa informa, pero no organiza tu galería por ti: no borra, no mueve y no crea carpetas.

---

Hecho para **ElHossenlive** · Español sencillo · Sin cuentas · Sin conexión · Tus archivos se quedan contigo
