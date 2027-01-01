<p align="center">
  <img src="docs/logo.png" alt="Logo de QuickLeader" width="128">
</p>

<h1 align="center">QuickLeader</h1>

<p align="center">
  <b>Señala y explica lo importante de una imagen, y pégala donde quieras.</b>
</p>

<p align="center">
  <a href="https://github.com/semilla-in/QuickLeader/releases/latest"><b>Versión 0.9.0</b></a> · 31 de diciembre de 2026
</p>

<p align="center">
  <a href="https://github.com/topics/annotation"><code>annotation</code></a>
  <a href="https://github.com/topics/screenshot"><code>screenshot</code></a>
  <a href="https://github.com/topics/speech-to-text"><code>speech-to-text</code></a>
  <a href="https://github.com/topics/windows"><code>windows</code></a>
  <a href="https://github.com/topics/ia-feedback"><code>ia-feedback</code></a>
</p>

QuickLeader es un programa para Windows que agrega etiquetas, notas, textos y marcas a una imagen copiada. Sirve para explicar una captura, revisar un diseño o dar indicaciones sobre una foto.

<p align="center">
  <img src="docs/captura_principal.png" alt="Ventana de QuickLeader con un tablero de ventas anotado: tres etiquetas, un rectángulo, una flecha y un círculo, con las notas a la derecha" width="800">
</p>

## Descarga

<p align="center">
  <a href="https://github.com/semilla-in/QuickLeader/releases/latest/download/QuickLeader.zip"><img src="docs/descargar_windows.png" alt="Descargar QuickLeader para Windows" width="320"></a>
</p>

<p align="center">
  <a href="NOVEDADES.md"><img src="docs/enlace_novedades.png" alt="Novedades de cada versión" width="320"></a>
  <a href="https://github.com/semilla-in/QuickLeader/releases"><img src="docs/enlace_versiones.png" alt="Versiones anteriores" width="320"></a>
</p>

## Características

- **Etiquetas en orden:** cada clic crea la letra que sigue. Si borras una, las demás se reordenan.
- **Notas dictadas o escritas:** el micrófono de cada nota, también el de la general, convierte tu voz en texto, sin internet. La nota general comenta toda la imagen, sin señalar un punto.
- **Directo del portapapeles:** al abrir, carga la imagen que tengas copiada. Al copiar el resultado, la lista de notas queda debajo; un interruptor permite dejarla por fuera.
- **Marcas a tu gusto:** círculo, rectángulo y flecha, con el color, la opacidad y el grosor que elijas. El fondo se aplica al círculo y al rectángulo.
- **Texto sobre la imagen:** escribe donde quieras y ajusta el color, el fondo, el tamaño y el ancho.
- **Zonas que se mueven:** copia o corta un rectángulo o un óvalo de la imagen, y llévalo a otro lugar o cámbiale el tamaño.
- **Capas:** mira todos los elementos en orden y arrástralos para pasarlos delante o detrás.
- **Colores señalados:** el gotero muestra el color bajo el cursor y la zona ampliada, para acertar en el píxel. Con un clic crea una etiqueta con ese color, su código hexadecimal y su nota.
- **Recorte:** ajusta las esquinas y los lados para dejar solo la parte que necesitas, o amplía la imagen con el color de relleno que elijas.
- **Zoom:** acerca la imagen hasta 800 % para señalar con precisión. Las etiquetas conservan su tamaño en pantalla, y el damero del fondo se ajusta para distinguir la imagen.
- **Proyectos guardados:** conserva la imagen con sus etiquetas, notas, textos y marcas para seguir editándola después. Cada imagen se abre en su propia pestaña.
- **Nada se pierde sin aviso:** si cierras con cambios sin copiar o sin guardar, te ofrece guardar el proyecto.

## Instalación

1. [Descarga `QuickLeader.zip`](#descarga).
2. Extrae la carpeta donde quieras conservarla.
3. Abre `QuickLeader.exe`.

Para actualizar, reemplaza la carpeta por la nueva. Tus preferencias y proyectos se conservan.

Requiere Windows de 64 bits con .NET Framework 4.8, que Windows 11 ya incluye. Se ha probado en Windows 11.

El programa no está firmado: Windows puede mostrar un aviso la primera vez que lo abras.

## Primeros pasos

1. Copia una imagen o haz una captura.
2. Abre QuickLeader y haz clic en el punto que quieres señalar.
3. Escribe la nota, o pulsa el micrófono y díctala.
4. Pulsa **Ctrl + C** y pega el resultado en otro programa.

| Para… | Haz esto |
|---|---|
| Cambiar de herramienta | Pulsa **L**, **C**, **R**, **F**, **T** (texto), **G** (gotero), **S** (zona) o **X** (recorte) |
| Separar la etiqueta del punto que señala | Arrastra desde el punto al crearla, tan lejos como quieras |
| Mover una etiqueta | Arrástrala. Si está separada, arrastra su punto de origen |
| Comentar la imagen completa | Escribe o dicta en **Nota general**, abajo a la derecha |
| Recortar la imagen | Pulsa **X**, arrastra las esquinas o los lados y pulsa **Recortar** o **Enter**. Las etiquetas y marcas que queden fuera se quitan; **Ctrl + Z** las recupera |
| Ampliar la imagen | Con el recorte activo, arrastra las esquinas o los lados hacia fuera y elige el color en **Relleno** |
| Señalar un color | Elige el gotero y haz clic en la imagen. Al mover el punto, toma el color del nuevo lugar |
| Escribir sobre la imagen | Pulsa **T**, haz clic y escribe. Con doble clic lo vuelves a editar |
| Cambiar el tamaño de un texto | Usa el control **Tamaño** o arrastra una esquina. Los lados cambian el ancho |
| Copiar o cortar una zona | Pulsa **S**, arrastra sobre la imagen y pulsa **Copiar** o **Cortar**. El hueco queda con el color de **Relleno** |
| Pasar un elemento delante o detrás | Entra en **Capas**, en el panel derecho, y arrástralo en la lista |
| Cambiar una marca | Elígela y arrastra sus puntos, o cambia su color, **Fondo** y **Borde** |
| Dejar solo el borde o solo el fondo | Lleva a 0 % el control del otro |
| Hacer un círculo o un cuadrado perfecto | Mantén **Mayús** mientras arrastras |
| Elegir un color | Pulsa el círculo de color, abajo a la izquierda |
| Acercar o alejar | Usa el control de arriba, o la rueda del ratón |
| Recorrer la imagen ampliada | Arrastra con el botón central o usa las barras. **Mayús** y la rueda se mueven de lado |
| Volver al tamaño real | Pulsa el porcentaje del zoom, o **Ctrl + 1** |
| Ver la imagen completa | Pulsa **Ctrl + 0** |
| Guardar el proyecto | Pulsa el botón junto al logo, o **Ctrl + S** |
| Abrir o eliminar un proyecto | Entra en **Proyectos**, en el panel derecho |
| Abrir una pestaña nueva | Pulsa **+**, o **Ctrl + T** |
| Cerrar la pestaña o pasar a la siguiente | Pulsa **Ctrl + W** o **Ctrl + Tab** |
| Cambiar el fondo del editor | Pulsa el botón de cuadros, junto al porcentaje del zoom |
| Borrar lo elegido | Pulsa **Supr** |
| Deshacer o rehacer | Pulsa **Ctrl + Z** o **Ctrl + Y** |

## Privacidad

Las imágenes, las notas y la voz se procesan en tu equipo. No se envía nada por internet.

En `%LOCALAPPDATA%\QuickLeader` se guardan tus preferencias y, solo cuando pulsas guardar, tus proyectos. Cada uno es un archivo `.qlp` con la imagen, las etiquetas, las notas, los textos y las marcas. Al eliminarlo de la lista se borra del equipo.

El dictado no agrega signos de puntuación.

## Créditos y licencia

QuickLeader se distribuye con [licencia MIT](LICENSE), © 2026 semilla.in.

El reconocimiento de voz es de [Vosk](https://alphacephei.com/vosk/), de Alpha Cephei, con licencia Apache 2.0. El detalle está en [TERCEROS.md](TERCEROS.md).

---
<p align="center">
  <a href="https://semilla.in">
    <img src="docs/semilla_logo.png" height="32" alt="Semilla">
  </a>
<br>
  <sub>Una iniciativa en pro de la educación desde un enfoque humanista,<br>
  apoyada en la tecnología, el arte y el diseño.</sub>
<br>
  <a href="https://semilla.in"><b>semilla.in</b></a>
</p>
