# Escriptor — Manual de usuario

Versión del manual: 1 · diciembre de 2026 · Idioma: español

Escriptor es un editor de texto en Markdown minimalista para escribir sin distracciones. Funciona en Linux y macOS. Este manual describe todo lo que hace la aplicación.

En Mac, el símbolo **⌘** es la tecla Command.

---

## Índice

1. [Qué es Escriptor](#1-qué-es-escriptor)
2. [Primeros pasos](#2-primeros-pasos)
3. [La ventana](#3-la-ventana)
4. [Documentos y pestañas](#4-documentos-y-pestañas)
5. [Guardado y seguridad de tus textos](#5-guardado-y-seguridad-de-tus-textos)
6. [Escribir en Markdown](#6-escribir-en-markdown)
7. [La barra lateral](#7-la-barra-lateral)
8. [Colecciones](#8-colecciones)
9. [Etiquetas](#9-etiquetas)
10. [iTags: etiquetas inteligentes](#10-itags-etiquetas-inteligentes)
11. [Buscar en tus documentos](#11-buscar-en-tus-documentos)
12. [Renombrar archivos](#12-renombrar-archivos)
13. [Corrector ortográfico](#13-corrector-ortográfico)
14. [Modo Revisión](#14-modo-revisión)
15. [Modo lectura](#15-modo-lectura)
16. [Aspecto: temas, zoom y pantalla completa](#16-aspecto-temas-zoom-y-pantalla-completa)
17. [Atajos de teclado](#17-atajos-de-teclado)
18. [Límites y cosas que conviene saber](#18-límites-y-cosas-que-conviene-saber)
19. [Solución de problemas](#19-solución-de-problemas)

---

## 1. Qué es Escriptor

Escriptor guarda tus textos como archivos normales de Markdown (`.md`) en tu disco. No hay base de datos ni formato propio: puedes abrirlos con cualquier otro editor, copiarlos, sincronizarlos con tu nube o guardarlos en un control de versiones.

Lo que lo distingue:

- **Colecciones**: agrupan carpetas y archivos sin moverlos ni copiarlos. Un mismo archivo puede estar en varias colecciones.
- **Etiquetas dentro del texto**: escribes `#novela` y ya está. No hay un panel aparte que mantener.
- **iTags**: etiquetas con superpoderes. Marcan prioridades y llevan la cuenta de palabras, con objetivos y una barra de progreso.
- **Modo Revisión**: te enseña una sola oración cada vez para que corrijas con calma.
- **Modo lectura**: el mismo documento renderizado, para leerlo cómodamente.
- **Guardado fiable**: autoguardado con protección frente a conflictos y recuperación tras un cierre inesperado.

## 2. Primeros pasos

### Instalar y abrir (Linux, AppImage)

1. Descarga el archivo `Escriptor-….AppImage`.
2. Dale permiso de ejecución: clic derecho › Propiedades › Permisos › «Permitir ejecutar», o en un terminal `chmod +x Escriptor-*.AppImage`.
3. Haz doble clic para abrirlo.

Si no abre, mira la sección [Solución de problemas](#19-solución-de-problemas).

### Instalar y abrir (macOS)

1. Descarga el archivo de tu Mac: `…-mac-arm64.dmg` (chip Apple, M1 o posterior) o `…-mac-x64.dmg` (Intel).
2. Haz doble clic en el `.dmg` y arrastra **Escriptor** a la carpeta **Applications** (Aplicaciones). Después expulsa el disco «Escriptor» y abre la aplicación desde Aplicaciones.
3. La primera vez macOS la bloquea porque no está certificada por Apple: ábrela, cierra el aviso y en **Ajustes del Sistema › Privacidad y seguridad** pulsa **Abrir igualmente**.

### El manual dentro de la aplicación

La primera vez que abres Escriptor se abre este manual en una pestaña, en el idioma de la interfaz. Es una **copia sin guardar**: puedes escribir en ella para probar y no se guarda en ningún sitio. Aparece en «Sin colección» como cualquier documento abierto sin colección; al cerrar la pestaña desaparece y no vuelve a abrirse sola.

Para abrirlo otra vez, **Ayuda › Manual de usuario** (**F1**). Siempre se abre la versión original. En **Ayuda › Manual de Markdown** hay una guía breve de la sintaxis de Markdown, en **Ayuda › Licencia de uso** el texto de las condiciones de uso y en **Ayuda › Licencias de terceros** los avisos del software libre y los diccionarios que lleva Escriptor (en inglés).

### Licencia y prueba gratuita

Escriptor se paga una sola vez. Durante los **14 primeros días** funciona exactamente igual que con licencia: no hay avisos, marcas ni límites. Pasado ese tiempo, sin licencia puedes seguir **abriendo, leyendo y buscando** en tus documentos, pero no escribir, pegar ni crear documentos nuevos, y la barra de estado muestra «Solo lectura». Tus archivos nunca se tocan.

Para activar tu licencia: **Ayuda › Introducir licencia…**, pega la clave que te enviamos (empieza por `ESCR1-`) y pulsa **Activar**. No hace falta conexión a internet, ni ahora ni después. En **Ayuda › Acerca de Escriptor** ves tu nombre, la versión y hasta qué fecha incluye actualizaciones.

La licencia incluye **12 meses de actualizaciones** desde la compra. Cualquier versión publicada en ese tiempo, y la que ya tengas instalada, funcionará **siempre**; las versiones posteriores necesitan renovar la licencia. Si instalas una versión que tu licencia no cubre, Escriptor te lo dice y se queda en solo lectura hasta que renueves o uses una versión anterior.

### Tu primer documento

1. Al abrir la aplicación sin documentos verás «Ningún documento abierto». Pulsa **Nuevo** (Ctrl/⌘+N).
2. Escribe. El documento se llama «Sin título» y aparece con la marca «Sin guardar».
3. Guárdalo con **Ctrl/⌘+S**: se abre el diálogo para elegir carpeta y nombre (propone «Sin título.md»).
4. A partir de ese momento el documento se guarda solo mientras escribes.

## 3. La ventana

De arriba abajo:

- **Barra de menús**: Archivo, Edición, Ver.
- **Pestañas**: una por documento abierto.
- **Barra lateral** (izquierda): buscador, «Sin colección», «Colecciones» y «Etiquetas». En su pie, siempre a la vista: la **rueda dentada** de los [ajustes](#ajustes) y los tres iconos del **tema** (sistema, claro, oscuro).
- **Editor** (centro): tu texto, en una columna de lectura cómoda.
- **Barra de estado** (abajo), de izquierda a derecha:
  - **Icono de la barra lateral**: oculta o muestra la barra lateral (al pasar el ratón dice cuál de las dos cosas hace).
  - **Guardado / Sin guardar**: estado del documento.
  - **Ojo**: activa el Modo Revisión.
  - **Interruptor con un libro**: activa el [Modo lectura](#15-modo-lectura).
  - **Icono del telón**: [baja el telón](#bajar-el-telón).
  - **Barra de progreso** (solo si el documento lleva un objetivo `@words`): ver [iTags](#10-itags-etiquetas-inteligentes).
  - **Recuento**: palabras, caracteres y minutos de lectura; **Ln/Col**: posición del cursor.
  - **Idioma del corrector** (clic para cambiarlo).

## 4. Documentos y pestañas

### Crear, abrir y cerrar

| Acción | Cómo |
|---|---|
| Documento nuevo | Archivo › Nuevo, o **Ctrl/⌘+N** |
| Abrir archivos | Archivo › Abrir…, o **Ctrl/⌘+O**. Puedes elegir varios a la vez |
| Guardar | **Ctrl/⌘+S** |
| Guardar como… | **Ctrl/⌘+Mayús+S** |
| Cerrar la pestaña | **Ctrl/⌘+W**, la «×» de la pestaña o clic con la rueda del ratón |
| Pestaña siguiente / anterior | **Ctrl+AvPág (Mac: Ctrl+Fn+↓)** / **Ctrl+RePág (Mac: Ctrl+Fn+↑)** |

Se pueden abrir archivos con extensión `.md`, `.markdown`, `.mdown` y `.txt`.

Al cerrar una pestaña:

- Si es un archivo ya guardado, los cambios pendientes se **guardan solos** y la pestaña se cierra.
- Si es un documento **nuevo sin guardar** (o hay un conflicto, un error de guardado, el archivo ya no está en su sitio o es de solo lectura), Escriptor pregunta si quieres **guardar**, **no guardar** o cancelar.

Al cerrar la aplicación pasa lo mismo con cada documento. Si eliges «No guardar», el borrador también se descarta.

Escriptor abre **una sola ventana**: si abres un archivo desde el gestor de archivos (o con `Escriptor archivo.md` en un terminal) mientras ya está abierto, el archivo se añade a la ventana existente.

### Las pestañas

- Una pestaña con un **punto** en lugar de la «×» tiene cambios sin guardar.
- Pasa el ratón por encima de una pestaña para ver la ruta completa del archivo.
- Al volver a abrir Escriptor, **vuelven las pestañas** que tenías y la que estaba activa. Los archivos que ya no existen se omiten sin avisar.
- Con la barra lateral cerrada, las pestañas **se desvanecen al escribir** (a partir de unas ocho letras) y el texto ocupa toda la hoja. **Vuelven al mover el ratón por la parte de arriba** (la quinta parte superior) o al abrir la barra lateral, y se ven un momento al cambiar de documento con el teclado. Si hay un aviso sobre el texto, no se ocultan. Se puede desactivar en los [ajustes](#ajustes).

## 5. Guardado y seguridad de tus textos

### Autoguardado

- Un documento que ya está guardado en un archivo se **autoguarda 2 segundos después de que dejes de escribir** (y, como máximo, cada 10 segundos si escribes sin parar). También se guarda al cambiar de pestaña y al salir de la ventana.
- Un documento nuevo, sin archivo, **no se autoguarda**: hasta que lo guardes con Ctrl/⌘+S se conserva solo como borrador.
- Las escrituras son **atómicas**: se escribe un archivo temporal y se sustituye al final, para que un corte de luz no deje un archivo a medias.

### Borradores y recuperación

Mientras escribes, Escriptor guarda borradores de seguridad de los documentos abiertos. Si la aplicación se cierra de forma inesperada (fallo, corte de luz…), al volver a abrirla recupera los documentos y avisa: «Se han recuperado N documentos de la sesión anterior».

### Si el archivo cambia fuera de Escriptor

Cada vez que vuelves a la ventana, Escriptor comprueba si los archivos abiertos han cambiado en el disco. Si no tienes cambios sin guardar, **se recargan solos** con la versión nueva.

Si tenías cambios sin guardar —o el archivo cambia justo mientras estás escribiendo—, aparece un aviso sobre el texto:

> Este archivo ha cambiado en el disco mientras lo editabas. El autoguardado está en pausa.

Tienes dos botones:

- **Recargar desde disco**: descarta tus cambios no guardados y carga la versión del disco (te pide confirmación).
- **Conservar mis cambios**: mantiene lo que has escrito y, al guardar, te pregunta si quieres sobrescribir lo que cambió fuera.

Nunca se sobrescribe un cambio externo sin que lo confirmes.

### Si el archivo desaparece mientras lo tienes abierto

Si borras, mueves o cambias de nombre un archivo abierto desde **fuera de Escriptor** (o desconectas el disco donde está), al volver a la ventana aparece un aviso:

> Este archivo ya no está en su sitio (borrado, movido o renombrado). El texto sigue aquí.

El autoguardado se detiene: Escriptor **no vuelve a crear el archivo por su cuenta**. Tu texto sigue en la pestaña y en un borrador. Tú decides:

- **Volver a crearlo** (o Ctrl/⌘+S): lo guarda otra vez donde estaba. Útil si se borró por error.
- **Guardar como…**: lo guarda donde elijas.
- **Si lo has movido y no has escrito nada después**: cierra la pestaña, elige «No guardar» y abre el archivo desde su carpeta nueva.
- **Si lo has movido y has escrito algo después**: usa «Guardar como…», elige el archivo en su carpeta nueva y acepta reemplazarlo.

Si el archivo vuelve a su sitio, el aviso desaparece solo. Escriptor no sabe adónde se ha movido un archivo ni intenta adivinarlo; si lo renombras **desde Escriptor**, la pestaña lo sigue.

### Archivos de solo lectura

Escriptor **nunca modifica un archivo de solo lectura**. Puedes abrirlo y leerlo como cualquier otro; si escribes en él, aparece un aviso y tus cambios se conservan en un borrador. Con **Guardar como…** (o Ctrl/⌘+S) los guardas en otro archivo. Si le das permiso de escritura, al volver a Escriptor se guarda con normalidad.

### Si no se puede guardar

Si el guardado falla (disco lleno, permisos…), aparece un aviso con el motivo y el botón **Reintentar**. Tus cambios siguen en pantalla y en el borrador.

### Cómo se guardan los archivos

- Al guardar un documento nuevo o con **Guardar como…**, se añade `.md` si no escribes la extensión, también si el nombre lleva un punto (`Capítulo 1. El mar` se guarda como `Capítulo 1. El mar.md`).
- Si con **Guardar como…** eliges un archivo que está **abierto en otra pestaña**, esa pestaña se cierra y queda solo la que has guardado. Si tenía cambios sin guardar, no se guarda nada y Escriptor te avisa para que decidas primero qué hacer con ellos.
- Siempre en **UTF-8**. Si abres un archivo que no está en UTF-8, Escriptor se niega a abrirlo (para no estropearlo) y te lo dice.
- Se **respeta el formato del archivo**: si tenía marca BOM o saltos de línea de Windows (CRLF), se mantienen al guardar.
- Límite de tamaño: **20 MB** por archivo.

## 6. Escribir en Markdown

Escriptor resalta la sintaxis mientras escribes, sin ocultarla. Los símbolos (`#`, `*`, `>`, `-`, los corchetes de los enlaces…) se ven en un tono muy apagado, para que destaque el texto:

| Escribes | Resultado |
|---|---|
| `# Título`, `## Subtítulo`, … | Encabezados de tamaño decreciente |
| `**negrita**` | Negrita |
| `*cursiva*` o `_cursiva_` | Cursiva |
| `~~tachado~~` | Texto tachado |
| `` `código` `` | Código en línea |
| ```` ``` ```` en su propia línea | Bloque de código (con colores según el lenguaje) |
| `> cita` | Cita |
| `- elemento` o `1. elemento` | Listas |
| `[texto](dirección)` | Enlace |
| `---` | Línea separadora |

### Dar formato sin saberse la sintaxis

Escriptor **inserta** el marcado en el texto (nunca lo esconde), de dos maneras:

- **Atajos**: **Ctrl/⌘+B** negrita, **Ctrl/⌘+I** cursiva, **Ctrl/⌘+K** enlace. Sin texto seleccionado ponen el par de marcas con el cursor en medio. Con el enlace, el destino queda seleccionado para que lo escribas.
- **Barra de formato**: aparece sobre el texto seleccionado.
  - Con el **teclado**: selecciona con **Mayús+flechas**; la barra aparece tras una pequeña pausa.
  - Con el **ratón**: selecciona manteniendo pulsada **Ctrl/⌘**. Una selección normal con el ratón no la muestra; así no molesta al copiar o borrar. (Mayús+clic sirve para ampliar la selección.)
  - Botones: **H1 H2 H3**, **negrita**, *cursiva*, enlace, cita, lista y lista numerada. El botón «…» añade títulos 4 a 6, tachado, código y lista de tareas.
  - Cada botón **alterna**: si el formato ya está aplicado, lo quita. Con una selección de varias líneas, las listas, citas y títulos se aplican a todas (se saltan las líneas en blanco).
  - La barra se queda mientras encadenas formatos; se va al escribir, al hacer clic fuera, con **Escape** o al desplazar el texto. No aparece en el Modo Revisión. En el tema oscuro es oscura.

- La tecla **Tab** sangra; **Mayús+Tab** quita la sangría.
- Las líneas largas se ajustan visualmente al ancho de la ventana; no se insertan saltos de línea.
- **Deshacer**: Ctrl/⌘+Z · **Rehacer**: Ctrl+Y o Ctrl+Mayús+Z (Mac: ⌘+Mayús+Z). Cada documento tiene su propio historial, que se conserva al cambiar de pestaña.

## 7. La barra lateral

Tiene cuatro zonas:

1. **Buscador** (arriba): ver [Buscar en tus documentos](#11-buscar-en-tus-documentos).
2. **Sin colección**: los documentos abiertos que no pertenecen a ninguna colección, incluidos los nuevos sin guardar (en cursiva y de color) y los guardados fuera de las colecciones. Siempre está visible.
3. **Colecciones**: tus colecciones, con sus carpetas y archivos.
4. **Etiquetas**: las etiquetas de todos tus documentos.

Cada zona se pliega y despliega pulsando su título.

- **Mostrar u ocultar la barra lateral**: **Ctrl/⌘+\\** o **Ctrl/⌘+Mayús+B** (o el icono de la barra lateral, abajo a la izquierda de la barra de estado). Ctrl/⌘+Mayús+B funciona igual en cualquier distribución de teclado.
- **Lengüeta**: cuando la barra lateral está oculta queda en el borde izquierdo una pequeña lengüeta con puntos, centrada en vertical. Un clic abre la barra y la lengüeta desaparece.
- **Ventanas estrechas**: si la ventana se hace tan pequeña que al texto le quedarían menos de unos 560 px (con el ancho por defecto, unos 820 px de ventana), la barra lateral **se oculta sola** para dejar sitio a la escritura y **vuelve sola** al ensanchar la ventana. Si la cerraste tú a mano, se queda cerrada: ábrela con la lengüeta, el icono de la barra de estado o el atajo.
- En una ventana estrecha la barra se abre **encima del texto**, con sombra, sin moverlo. Se cierra al abrir otro documento, al hacer clic en el texto o con **Escape** (no se cierra mientras usas el buscador, un campo de renombrar o un menú). Si ensanchas la ventana con ella abierta, queda como barra normal.
- **Cambiar su ancho**: arrastra el borde derecho (entre 200 y 480 píxeles). Con el borde enfocado, también con las flechas izquierda y derecha. El ancho se recuerda.
- En la barra lateral, los archivos que ya están abiertos en una pestaña se muestran en **negrita**.

## 8. Colecciones

Una **colección** es una lista de carpetas y archivos de tu disco. **No mueve ni copia nada**: es solo una forma de agruparlos. Un mismo archivo puede estar en varias colecciones. Las colecciones se guardan en tu ordenador (no se sincronizan entre equipos).

### Crear una colección

Pulsa el **«+»** junto a «Colecciones», escribe el nombre y pulsa Intro.

### Añadir contenido

Clic derecho sobre la colección:

- **Añadir archivos…**: elige uno o varios archivos.
- **Añadir carpeta…**: añade una carpeta entera. Se muestran sus subcarpetas como un árbol y todos los archivos de texto que contienen. Si luego aparecen archivos nuevos en la carpeta, se ven en la colección.
- **Añadir el documento actual**: añade el archivo de la pestaña activa (solo si está guardado).
- **Renombrar**: cambia el nombre de la colección (solo de la colección, no de ninguna carpeta).
- **Eliminar colección**: borra **solo la lista**; tus archivos y carpetas no se tocan. Pide confirmación.

### Trabajar con los archivos de una colección

- **Clic** en un archivo: lo abre (o lo activa si ya estaba abierto).
- **Clic derecho** sobre un archivo: **Abrir**, **Renombrar** y **Quitar de la colección** (para un archivo que llega a través de una carpeta, la opción es **Quitar carpeta «X» de la colección**).
- Si un archivo o carpeta de la colección ya no existe en el disco, se muestra con la marca **«no encontrado»**; puedes quitarlo de la colección.
- Con las carpetas plegadas, el **icono de una carpeta se pinta en verde tenue** si tiene un documento abierto en una pestaña; en un verde aún más suave si ese documento está en una subcarpeta plegada. Así sabes dónde está cada documento aunque cierres las carpetas.
- Una colección muestra como máximo los **2000 primeros archivos**; si hay más, lo indica.

## 9. Etiquetas

Una **etiqueta** es una palabra precedida de `#` dentro de tu texto: `#novela`, `#ideas`, `#Café`. Se ven en color violeta y aparecen en el panel **Etiquetas** de la barra lateral. No hay que crearlas en ningún sitio.

### Qué se considera una etiqueta

- Empieza con `#` al principio de línea o tras un espacio, y le sigue una **letra**: `#novela` sí; `# Título` (encabezado), `#123` y `a#b` no.
- Puede contener letras (con acentos y ñ), números, `_`, `-` y el punto medio del catalán (`#novel·la`); no puede acabar en `-` ni en `·`.
- **No distingue mayúsculas**: `#Novela` y `#novela` son la misma.
- **No cuentan** las que están dentro de bloques de código, de código en línea o del bloque de metadatos del principio del archivo (entre líneas `---`).
- Una etiqueta puede llevar un sufijo con `@` (ver [iTags](#10-itags-etiquetas-inteligentes)): `#novela@1` es la etiqueta «novela».

### El panel de etiquetas

- Cada etiqueta lleva al lado el **número de documentos** que la usan. Se muestran en gris para no distraer; al pasar el ratón se resaltan en violeta. Las que tienen prioridad van enmarcadas con su color.
- Orden: primero las que tienen prioridad (1, 2, 3); después las más usadas; a igualdad, alfabético.
- **Clic** en una etiqueta: lista debajo los documentos que la llevan (abiertos y de las colecciones). Clic en uno para abrirlo. Clic otra vez en la etiqueta para cerrar la lista.
- Por defecto las etiquetas son **globales**: se ven todas, estés en la colección que estés. Bajo el título del panel, una línea dice qué se está mostrando. Con el **interruptor** de la cabecera «Etiquetas» (a la derecha del título) puedes alternar entre ver todas las etiquetas y ver solo las de las colecciones activas y las prioridades; el estado se recuerda entre sesiones. Desactivado, solo se ven las etiquetas de las **colecciones activas** (las que tienen algún documento abierto) y las que llevan prioridad (`@1` a `@3`), que se ven siempre. Los números siguen contando todos los documentos, y al pulsar una etiqueta salen **siempre todos** los documentos que la llevan, de cualquier colección.
- Las etiquetas de un documento abierto se actualizan medio segundo después de dejar de escribir, sin necesidad de guardar.

## 10. iTags: etiquetas inteligentes

Una **iTag** es una etiqueta con un sufijo: `#etiqueta@función`. El `@` va pegado a la etiqueta, sin espacios. El archivo sigue siendo texto plano: en otro editor se ve como texto normal. Regla general: **un sufijo por aparición** de la etiqueta. El sufijo no distingue mayúsculas.

### 10.1 Prioridades: `@1`, `@2`, `@3`

Marcan la importancia de un documento dentro de una etiqueta: **1** alta, **2** media, **3** baja.

```
Capítulo urgente #novela@1
Capítulo para más adelante #novela@3
```

- La prioridad es **del documento** (de esa aparición). Un capítulo puede ser `#novela@1` y otro `#novela`.
- En el panel de etiquetas aparece una **insignia redonda con el número**, de color coral (1), ámbar (2) o azul grisáceo (3). El número hace que no dependa solo del color.
- Las etiquetas con prioridad se colocan **primero**. La prioridad de una etiqueta es la mejor de sus apariciones.
- Al abrir una etiqueta, sus documentos se ordenan por prioridad (1, 2, 3) y los que no la declaran van al final.
- Si una etiqueta aparece varias veces en un documento con distintas prioridades, vale la más alta.

### 10.2 Objetivos de palabras: `@words`

Sirve para fijar cuántas palabras debe tener un documento y ver el avance en una **barra de progreso** en la barra de estado.

| Escribes | Significa | Se considera cumplido |
|---|---|---|
| `#articulo@words/600` | **Objetivo**: llegar a 600 palabras | De 600 a 630 (margen del 5 % por encima) |
| `#articulo@words/2000+` | **Mínimo**: al menos 2000, sin techo | Desde 2000 |
| `#resumen@words/300-` | **Tope**: como máximo 300 | Desde el principio hasta 300 |
| `#nota@words/550-650` | **Rango**: entre 550 y 650 | De 550 a 650 |

El número es libre (100, 600, 5000…). Se escribe sin puntos de miles.

**La barra de progreso**

- Aparece en la barra de estado, **justo donde termina la barra lateral**, con el nombre de la etiqueta en su extremo izquierdo y el **porcentaje completado** dentro.
- **Gris** mientras no llegas al objetivo (aunque estés en el 99 %); **verde** al cumplirlo.
- Si te pasas, la barra verde se queda en el 100 % y el **exceso** crece a su derecha, en gris, con el texto «**N palabras de más**».
- Con un **tope** (`/300-`), la barra es verde desde el principio (estar por debajo del límite es lo correcto) y solo el exceso es gris.
- Pasa el ratón por encima para ver el detalle (etiqueta, palabras, objetivo). **Clic** en la barra abre esa etiqueta en el panel lateral.
- Si la ventana es estrecha, la barra se encoge y se ocultan antes el tiempo de lectura y los caracteres.
- El documento activo se cuenta al instante, sin guardar.

**Reglas**

- En cada documento **solo cuenta la primera** iTag `@words`, leyendo de arriba abajo. Las demás se ignoran y en el editor se ven **en gris apagado**; al pasar el ratón por encima, un aviso lo explica.
- Un objetivo que no se entiende (`@words/0`, `@words/abc`, `@words/650-550`…) no da barra y no produce ningún error.
- Las palabras se cuentan igual que en la barra de estado.

### 10.3 Sumar varios archivos: el total de la etiqueta

Si escribes una novela por capítulos, puedes fijar **un solo objetivo para todos**. La regla es **apuntarse**: solo suman los archivos que llevan `@words` con la etiqueta.

Ejemplo (los tres archivos están en la misma colección):

- Capítulo 1: `#novela@words/80000` — declara el objetivo y suma.
- Capítulo 2: `#novela@words` — se une a la suma y usa el objetivo del capítulo 1.
- Capítulo 3: `#novela` — **no** suma, porque no lleva `@words`.

Resultado: en los capítulos 1 y 2, la barra muestra el porcentaje de **la suma de ambos** respecto a 80 000 palabras. El capítulo 3 no cuenta, por mucho que escribas.

Reglas del total:

- Se suman los archivos de **la misma colección**. Un documento que no pertenece a ninguna colección cuenta solo consigo mismo.
- Si un archivo está en varias colecciones, se usa la primera que lo contiene.
- Si dos archivos declaran cifras distintas para la misma etiqueta, gana la del documento que tienes abierto; si ese no lleva cifra, la del primero por orden de nombre.
- Un archivo participa solo en la etiqueta de su primera `@words`.

**El desglose en el panel de etiquetas.** Al pulsar una etiqueta, los documentos que suman muestran a la derecha **sus palabras**, y debajo aparece el **Total** (o **Total en «colección»**, si la etiqueta suma en varias colecciones, con una línea por colección). Los documentos de la etiqueta que no llevan `@words` aparecen en la lista sin cifra y no entran en el total.

## 11. Buscar en tus documentos

Pulsa **Ctrl/⌘+Mayús+F** (o Edición › Buscar en los documentos) para llevar el cursor al campo de búsqueda de la barra lateral. Si la barra estaba oculta, se muestra.

- Mientras hay texto en el campo, los **resultados sustituyen** a las secciones de la barra lateral; al borrarlo o pulsar **Escape** vuelven.
- Dos grupos: **Por nombre** y **En el contenido**, cada uno con su número de resultados. Cada resultado muestra el nombre del archivo, la colección a la que pertenece y, si coincide el contenido, un fragmento con la coincidencia resaltada.
- Debajo del campo se indica cuántos archivos coinciden.
- **Intro** abre el resultado seleccionado; **↑ ↓** mueven la selección; también se puede hacer clic. Al abrir un resultado de contenido, el editor **salta a la primera coincidencia y la resalta** hasta que muevas el cursor o edites.
- **No distingue acentos ni mayúsculas** (`capitulo` encuentra «Capítulo»), pero **la ñ y la ç son letras distintas** (`ano` no encuentra «año»).
- Hacen falta **al menos 2 letras**.
- Una búsqueda de varias palabras se toma como **frase literal** (las palabras deben aparecer seguidas).
- Busca en los archivos de las colecciones y en los **documentos abiertos con su texto actual**, aunque no estén guardados (estos salen como «Sin colección»).
- Se muestran como máximo **300 resultados**.

### Buscar y reemplazar dentro del documento

Con **Ctrl/⌘+F** (Edición › Buscar en el documento…) aparece un panel flotante arriba a la derecha del texto; con **Ctrl+H (Mac: Opción+⌘+F)** (Edición › Reemplazar en el documento…) aparece con el campo de reemplazar. Si tenías texto seleccionado, ya viene escrito en el campo.

- Todas las coincidencias se resaltan y el contador muestra «2 de 3». **Intro** va a la siguiente y **Mayús+Intro** a la anterior; **Esc** cierra el panel y deja el cursor en el texto.
- Tres interruptores: **Aa** distingue mayúsculas y minúsculas (desactivado por defecto), **ab** palabra completa y **.\*** expresión regular. Los acentos siempre cuentan: «solo» no encuentra «sólo».
- **Reemplazar** cambia la coincidencia seleccionada y pasa a la siguiente; **Todo** las cambia todas de una vez, y un solo **Ctrl/⌘+Z** lo deshace. Al terminar, el panel indica cuántas se reemplazaron («Se reemplazaron 3 coincidencias»). Con una expresión regular puedes usar `$1`, `$2`… en el texto de reemplazo.
- Solo actúa en el documento abierto. Para buscar en todos tus documentos usa el buscador de la barra lateral (**Ctrl/⌘+Mayús+F**); no hay reemplazo masivo entre archivos.

## 12. Renombrar archivos

Puedes renombrar un archivo guardado de varias formas:

- **Doble clic** en su pestaña.
- **F2** o Archivo › Renombrar… (sobre el documento activo).
- Clic derecho › **Renombrar** en un archivo de una colección o de «Sin colección».

Al renombrar:

- Solo se edita el **nombre**; la **extensión** se conserva.
- **Nunca sobrescribe** otro archivo: si ya existe uno con ese nombre, te avisa.
- Un nombre no puede estar vacío, ni contener `/ \ : * ? " < > |`, ni terminar en punto; tampoco son válidos los nombres reservados de Windows (`CON`, `NUL`…) ni los de más de 255 bytes.
- Si tienes cambios pendientes, se guardan antes de renombrar. Si hay un conflicto con el archivo en disco (ver sección 5), te pide resolverlo primero.
- Las **colecciones, la sesión y los borradores** se actualizan solos para que sigan apuntando al archivo.
- Un documento **sin guardar** no se puede renombrar: se nombra al guardarlo.
- **Escape** cancela.

## 13. Corrector ortográfico

- Subraya las palabras mal escritas mientras escribes.
- Idiomas disponibles: **Español**, **inglés**, **catalán** y **francés**. Por defecto, el corrector usa el idioma de la interfaz. Se elige en la barra de estado (clic en el nombre del idioma), por documento, y Escriptor lo recuerda para cada archivo. «Sin corrector» lo desactiva.
- **Otros idiomas (alemán, italiano, portugués…): instalar un diccionario.** En el selector de idioma del corrector, elige **Instalar diccionario…** y selecciona un archivo `.dic` (el `.aff` con el mismo nombre debe estar en la misma carpeta; también puedes elegir los dos a la vez). Escriptor lo valida, lo copia a su carpeta de datos y lo deja disponible en el selector con el nombre del idioma. Para quitarlo, elige **Quitar «…»** en el mismo menú (el archivo original no se toca).
  - Sirven los diccionarios **Hunspell** de LibreOffice y proyectos similares (por ejemplo, los del repositorio `wooorm/dictionaries` o los de las extensiones de LibreOffice, descomprimiendo el `.oxt`). El `.aff` debe declarar `SET UTF-8`.
  - Cada diccionario tiene su propia **licencia**, que es responsabilidad de quien lo instala; Escriptor no incluye ninguno aparte de los de español, inglés, catalán y francés.
  - Por ahora hay que descomprimir los `.zip` y `.oxt` a mano y elegir el `.dic` y el `.aff`.
- **Clic derecho** sobre una palabra subrayada: sugerencias de corrección, **Añadir al diccionario** (para que no se vuelva a marcar) e **Ignorar**.

## 14. Modo Revisión

Pensado para **corregir** un texto, no para escribir. Atenúa todo salvo **la oración** donde está el cursor, y el cursor se vuelve **rojo** para recordarte que estás revisando. El texto no cambia.

**Activarlo**: el icono del **ojo** en la barra de estado, **Ctrl/⌘+Mayús+E** o Ver › Modo Revisión. No se recuerda al reabrir la aplicación.

- Todo el texto va atenuado salvo la oración que toca el cursor; si el cursor no está en ninguna, todo queda atenuado. El texto **seleccionado** no se atenúa.
- El corrector ortográfico sigue activo.

**Qué es una oración** (para el Modo Revisión)

- Un **salto de línea real** (Intro) termina siempre una oración; el ajuste visual de línea no cuenta.
- Un **punto** termina la oración, salvo si lo que sigue es un carácter que no es espacio (como en `3.5`).
- Una **coma nunca** termina la oración: así, una coma puesta por error en lugar de un punto salta a la vista.
- Después de `…`, `...`, `?`, `!` y de un punto dentro de comillas, se mira lo que sigue (saltando espacios y signos de apertura como `¿ ¡ « " “ ( —`): si es **minúscula**, la oración continúa; si es **mayúscula**, número o fin de texto, termina.
- Las **abreviaturas** más comunes en español, catalán e inglés (`Sr.`, `Sra.`, `Dr.`, `Dra.`, `Prof.`, `Mr.`, `Mrs.`, `Ms.`, `Ph.D.`, `e.g.`, `i.e.`, `p. ej.`, `pág.`, `núm.`, `Fig.`…) no terminan la oración cuando lo que sigue empieza por mayúscula (`Sr. Pérez`). Con minúscula después, el punto sí la termina.
- No se tratan como abreviaturas `etc.`, `a. m.`, `Inc.`, `Ltd.`, `no.` ni `est.`, porque suelen cerrar frase o son palabras normales. Tampoco se reconocen aún las iniciales sueltas (`J. R. R. Tolkien`).

## 15. Modo lectura

Para **leer** un documento (el manual, un capítulo ya terminado, tus notas) con el Markdown ya renderizado: títulos, negritas, listas, tablas, citas y enlaces tal como quedarán, sin los signos `#`, `**`, etc.

**Activarlo y desactivarlo**: el **interruptor con el libro** de la barra de estado (justo después del ojo), **Ctrl/⌘+Mayús+L** o Ver › Modo lectura. Es la misma ventana: el texto se transforma con un fundido suave y, al volver a pulsarlo, regresas al editor. **Escape** también sale.

- Funciona en pantalla completa con el atajo (si la barra de estado no se ve, no hay interruptor, pero **Ctrl/⌘+Mayús+L** sigue valiendo).
- **Cada documento guarda su estado** mientras está abierto. Al cerrar la aplicación o el documento no se recuerda: siempre arrancan en modo edición.
- Al entrar, la lectura te lleva a donde estaba tu cursor; al salir, el editor vuelve a donde ibas leyendo (sin mover el cursor).
- El **ojo** (Modo Revisión) queda atenuado y sin efecto mientras lees; al volver a editar, todo sigue como estaba.
- Una búsqueda de contenido que salta a una coincidencia te saca de la lectura de ese documento, para llevarte al texto.

**Qué se ve**
- Títulos, énfasis, tachado, listas, casillas de tareas (`- [ ]`, `- [x]`, solo de lectura), citas, tablas, líneas horizontales y código (en gris, sin colores de sintaxis).
- Las **etiquetas** (`#novela`, `#novela@words/600`) se ven en violeta, como en el editor. El bloque de metadatos del principio (`---` … `---`) no se muestra.
- **¿Cabecera de datos o separador de escena?** Si el archivo empieza por `---`, lo que hay hasta el siguiente `---` se trata como metadatos solo si **todas** sus líneas lo parecen (`título: La casa`, listas, comentarios o líneas con sangría), como en las cabeceras de Obsidian, Hugo, Jekyll o Astro. Si hay una sola línea de texto normal, es un separador y se muestra todo. Si alguna vez una escena se tomara por datos (por ejemplo, un diálogo de teatro en el que cada línea es `Juan: Hola`), deja una línea en blanco después del primer `---`. En el editor se ve siempre todo, y tu archivo no cambia en ningún caso.
- Los **enlaces** `http`, `https` y `mailto` se abren en tu navegador o programa de correo; los enlaces a un título (`#seccion`, como en el índice de este manual) te desplazan hasta él. Cualquier otro enlace se ignora.
- Las **imágenes no se cargan**: en su lugar aparece el texto alternativo.
- Los **saltos de línea** salen tal como los escribes: un Intro es un salto de línea y las líneas en blanco de más se conservan (la distancia que dejas es la que ves). Con el ajuste «Respetar los saltos de línea» desactivado, se sigue el Markdown estándar: un solo Intro une las líneas y solo una línea en blanco separa párrafos.
- El HTML escrito dentro del texto no se interpreta: se muestra como texto.
- La lectura usa la misma tipografía y el mismo ancho de columna que el editor.

### Marcar texto

Como subrayar en papel: selecciona una frase, haz clic derecho y elige **Marcar ›**; aparecen cinco círculos de colores (amarillo, verde, azul, rosa y violeta). Sirve para tener a la vista lo que dejas pendiente mientras trabajas.

- Para **quitar** una marca o cambiarla de color, haz clic derecho sobre el texto marcado: aparece **Quitar marca**, y **Marcar ›** sirve para elegir otro color. También puedes seleccionar un tramo y marcarlo o quitarle la marca.
- Las marcas son **solo visuales**: no se escriben en tu archivo, no lo dan por modificado y no salen al imprimir, exportar ni en el modo lectura. Cualquier programa abre tu `.md` exactamente igual que siempre.
- Se guardan dentro de Escriptor, **en este ordenador**, ligadas al documento. Siguen ahí al cerrar y volver a abrir (también en un documento nuevo sin guardar, y si lo guardas o lo renombras desde Escriptor). Con **Guardar como…**, la copia lleva las mismas marcas y el original conserva las suyas. **No viajan con el archivo**: si copias el `.md` a otro ordenador, allí no estarán.
- Se mueven con el texto mientras escribes. Si escribes dentro de una marca, se ensancha; si escribes justo en su principio o su final, no. Si borras todo el texto marcado, la marca desaparece con él. Con Ctrl/⌘+Z puedes deshacer una marca o recuperarla.
- Si editas el archivo con **otro programa**, al abrirlo una marca solo se muestra si su frase sigue exactamente igual; si ha cambiado, esa marca se descarta.
- Quitar una marca la borra del todo: no queda ningún historial. Si la necesitas otra vez, vuelve a ponerla.

### Exportar e imprimir

Desde **Archivo › Exportar › Como PDF…**, **Como HTML…** o **Como Word (.docx)…** (y **Archivo › Imprimir…**, Ctrl/⌘+P) puedes sacar tu texto de Escriptor para enviarlo, imprimirlo o publicarlo. Funciona igual desde el editor que desde el modo lectura, con documentos guardados o nuevos, y no modifica tu archivo.

- El resultado se genera a partir del texto, no de lo que ves en pantalla: siempre sale **claro, sobre fondo blanco**, con tipografía de lectura, márgenes cómodos y tamaño A4 en el PDF. El HTML es un único archivo que se abre en cualquier navegador.
- El nombre propuesto es el del documento (`Informe.pdf`) y la carpeta, la del documento (o Documentos, si aún no lo has guardado). No hace falta que escribas la extensión: se añade sola. Si ya existe un archivo con ese nombre, se te pregunta antes de reemplazarlo.
- El bloque de metadatos del principio (`---` … `---`) no se incluye.
- El **Word (.docx)** usa los estilos de Word de verdad (Título 1…6, Normal, Cita, Código), listas con viñetas y numeración propias, tablas y las imágenes incluidas, de modo que puedes seguir editándolo y cambiando su aspecto desde Word o LibreOffice. Va en A4, con tipografía Calibri. Las imágenes que Word no admite (SVG, WebP) salen con su texto alternativo.
- Las **imágenes** que están en tu ordenador (`![Faro](img/faro.png)`, ruta relativa a la carpeta del documento) se incluyen dentro del archivo. Las imágenes de internet no se descargan: aparece su texto alternativo.
- **Etiquetas**: las líneas formadas solo por etiquetas (`#novela #ideas`) no salen, y de las iTags se quita la parte `@…` (`#novela@words/600` sale como `#novela`). Una etiqueta escrita dentro de una frase se queda como texto normal, y el código (en línea o en bloques) no se toca nunca.
- Los **saltos de línea** se tratan igual que en el modo lectura (ver el ajuste «Respetar los saltos de línea»). En el Word, cada Intro es un párrafo y cada línea en blanco de más, un párrafo vacío.

## 16. Aspecto: temas, zoom y pantalla completa

- **Tema**: claro, oscuro o el del **sistema** (por defecto). Se elige con los tres iconos del pie de la barra lateral, junto a la rueda dentada (o Ver › Cambiar tema, que funciona también con la barra oculta). Se recuerda.
- **Zoom**: Ver › Acercar / Alejar / Tamaño real (Ctrl/⌘++, Ctrl/⌘+−, Ctrl/⌘+0). Acercar funciona con la tecla «+» tal como la produce tu teclado: en un teclado español basta Ctrl/⌘++ (sin Mayús); en uno americano, Ctrl/⌘+= o Ctrl/⌘+Mayús+=. También sirve el «+» del teclado numérico.
- **Pantalla completa**: **F11** o Ver › Pantalla completa (Mac: **Ctrl+⌘+F** o Ver › Pantalla completa).
- **Idioma de la interfaz**: español, inglés, catalán o francés. Por defecto sigue el del sistema operativo; se cambia en **Ver › Idioma de la interfaz** y se aplica la próxima vez que abras Escriptor (no se recarga al momento para no arriesgar lo que estés escribiendo).

### Ajustes

Abre los ajustes con la **rueda dentada** al pie de la barra lateral (solo visible con la barra abierta), con **Ver › Ajustes…** o con **Ctrl/⌘+,**. Se cierran con **Esc** o con la ✕. Los cambios se aplican al instante y no hay botón de guardar.

- **Autoguardado**: activado por defecto. Si lo desactivas, los documentos solo se guardan cuando tú lo ordenas (Ctrl/⌘+S); al cerrar una pestaña con cambios, Escriptor te pregunta. Los borradores siguen protegiendo tu texto ante un cierre inesperado. Al volver a activarlo se guardan los cambios pendientes.
- **Restaurar pestañas al abrir**: activado por defecto. Desactivado, Escriptor arranca sin pestañas (la recuperación tras un cierre inesperado funciona siempre).
- **Ocultado automático de barras laterales**: desactivado por defecto. Al activarlo, la barra lateral y este panel de ajustes se esconden solos para que nunca te quiten sitio al escribir. La barra lateral flota **encima** del texto cuando la abres (sin moverlo). Todo lo abierto se esconde: al **teclear** o **hacer clic** en el texto (aunque lo hayas abierto a propósito), o a los 3, 5 o 10 segundos (a tu elección) con el puntero fuera de las barras. Mientras el puntero esté sobre una barra, se queda abierta; tampoco se esconde mientras usas el buscador, un campo de nombre o un menú. La barra lateral se abre acercando el puntero al **borde izquierdo**, con la lengüeta, el icono o Ctrl/⌘+Mayús+B (el panel, con la rueda dentada o Ctrl/⌘+,). Si cierras la barra a mano, el borde no la reabre hasta que la abras otra vez.
- **Ocultar las pestañas al escribir**: activado por defecto. Con la barra lateral cerrada, las pestañas se desvanecen mientras escribes ([más detalles](#las-pestañas)). Desactivado, están siempre a la vista.
- **Interlineado**: cuatro opciones, la normal y tres con +0,25, +0,5 y +0,75 de separación.
- **Tipo de letra**: «Roboto Mono» (por defecto) o «Source Sans 3». Las dos van incluidas en la aplicación, así que todos ven exactamente lo mismo en cualquier equipo. Cambia solo la letra del editor y del modo lectura; las exportaciones no cambian.
- **Grosor de la letra**: «Normal» (por defecto) o «Fino». Con «Fino» el texto se ve más ligero; los títulos y la negrita siguen marcados. Cambia solo el editor y el modo lectura; las exportaciones no cambian.
- **Tamaño del texto**: A− y A+ cambian solo la letra del editor y de la lectura; el icono central vuelve al tamaño original.
- **Desplazamiento de máquina de escribir**: activado por defecto. Al escribir (o al avanzar con la flecha abajo), cuando la línea llega aproximadamente al 60 % de la altura del editor contando desde arriba, el texto empieza a subir para que la línea siga ahí en lugar de bajar hasta el borde. Si subes con el cursor, llega arriba con normalidad; la rueda del ratón, el clic, la búsqueda y el modo lectura no se ven afectados. Desactívalo si prefieres que el texto solo se mueva cuando el cursor llega al borde.
- **Respetar los saltos de línea**: activado por defecto. En el modo lectura y al exportar (PDF, HTML, Word e impresión), cada Intro es un salto de línea y las líneas en blanco de más se conservan (hasta 10 seguidas): una línea en blanco es la separación normal entre párrafos y cada línea en blanco más añade una línea vacía. No cambia tu archivo. Desactivado, se sigue el Markdown estándar: un solo Intro une las líneas y las líneas en blanco seguidas cuentan como una. El código, las listas, las citas y los títulos no cambian.
- **Ancho del texto** (columna del editor): **Reducido** (620 px), **Normal** (780 px, por defecto), **Extendido** (960 px) o **Completo** (el 90 % del espacio junto a la barra lateral, centrado). La barra lateral se oculta sola en ventanas estrechas según el ancho elegido.
- **Restablecer valores por defecto**: deja todos los ajustes como vienen de fábrica.

**Zoom y tamaño del texto no son lo mismo**: el zoom (Ctrl/⌘++, Ctrl/⌘+−) amplía toda la aplicación, como acercarse a la pantalla; el tamaño del texto cambia solo la letra del editor.

### Bajar el telón

Para cuando te levantas un momento (a por un café, al mostrador de una cafetería) y no quieres que nadie eche un vistazo a tu texto. **Bajar el telón** cubre toda la ventana, con la barra lateral, las pestañas y la barra de estado, y deja solo el logo de Escriptor.

- **Bajar**: Ver › Bajar el telón, **Ctrl/⌘+Mayús+T** o el icono del telón en la barra de estado. La primera vez te pide elegir **cuatro números**, que escribes dos veces para evitar errores.
- **Subir**: haz clic en el logo y escribe los cuatro números. Si te equivocas, los círculos tiemblan y se vacían; tras tres fallos seguidos hay una pausa de unos segundos. **Esc** vuelve a la pantalla anterior.
- **Cambiar los números**: Ajustes › Telón › Cambiar… (no hace falta recordar los anteriores, así que sirve también si los has olvidado).
- **Tu texto está a salvo**: bajar el telón no cierra nada ni detiene el guardado. Los documentos guardados siguen autoguardándose y los borradores, protegiéndose. Al subirlo, todo está como lo dejaste, con el cursor en su sitio. Mientras está bajado, el título de la ventana tampoco muestra el nombre del documento.
- **Si olvidas los números**: cierra Escriptor y vuelve a abrirlo. El telón no se mantiene al reiniciar, así que arranca sin él y tu texto está intacto. Después, en Ajustes › Telón › Cambiar… puedes elegir otros sin necesidad de los anteriores.
- **Qué es y qué no es**: un telón es un velo contra miradas curiosas (la mesa de al lado, quien pasa por detrás, los niños de la casa). Los números sirven para que un toque accidental no lo levante. **No es un bloqueo ni cifra tus archivos**: quien tenga acceso a tu ordenador puede abrir tus textos con otro programa o cerrar y reabrir Escriptor. Para protegerte de eso, usa la cuenta con clave y el bloqueo de pantalla de tu sistema operativo, o cifra tu disco.

## 17. Atajos de teclado

| Atajo | Acción |
|---|---|
| Ctrl/⌘+N | Documento nuevo |
| Ctrl/⌘+O | Abrir archivos |
| Ctrl/⌘+S | Guardar |
| Ctrl/⌘+Mayús+S | Guardar como… |
| F2 | Renombrar el archivo |
| Ctrl/⌘+W | Cerrar la pestaña |
| Ctrl+AvPág / Ctrl+RePág (Mac: Ctrl+Fn+↓ / Ctrl+Fn+↑) | Pestaña siguiente / anterior |
| Ctrl/⌘+Mayús+F | Buscar en los documentos |
| Ctrl/⌘+F | Buscar en el documento |
| Ctrl+H (Mac: Opción+⌘+F) | Buscar y reemplazar en el documento |
| Ctrl/⌘+\\ o Ctrl/⌘+Mayús+B | Mostrar u ocultar la barra lateral |
| Ctrl/⌘+, | Abrir los ajustes |
| Ctrl/⌘+B / Ctrl/⌘+I / Ctrl/⌘+K | Negrita / cursiva / enlace |
| Ctrl/⌘+Mayús+E | Modo Revisión |
| Ctrl/⌘+Mayús+L | Modo lectura |
| Ctrl/⌘+Mayús+T | Bajar el telón |
| Ctrl/⌘+P | Imprimir |
| F1 | Abrir el manual de usuario |
| F11 (Mac: Ctrl+⌘+F) | Pantalla completa |
| Ctrl/⌘++ / Ctrl/⌘+− / Ctrl/⌘+0 | Acercar / alejar / tamaño real |
| Ctrl/⌘+Z | Deshacer |
| Ctrl+Y o Ctrl+Mayús+Z (Mac: ⌘+Mayús+Z) | Rehacer |
| Tab / Mayús+Tab | Sangrar / quitar sangría |
| Escape | Cancelar un cuadro de texto, borrar la búsqueda, cerrar un menú |

## 18. Límites y cosas que conviene saber

| Tema | Límite |
|---|---|
| Tamaño de un archivo | 20 MB |
| Codificación | Solo UTF-8 |
| Archivos por colección que se muestran | 2000 |
| Resultados del buscador | 300 |
| Mínimo para buscar | 2 letras |
| Ancho de la barra lateral | 200–480 px |
| Etiquetas | Hasta 64 caracteres |
| Extensiones que se abren | `.md`, `.markdown`, `.mdown`, `.txt` |

Dónde guarda Escriptor sus datos de usuario (colecciones, sesión, borradores, preferencias):

- **Linux**: `~/.config/Escriptor/`
- **macOS**: `~/Library/Application Support/Escriptor/`

Tus textos **nunca** se guardan ahí: están donde tú los guardes.

## 19. Solución de problemas

**La AppImage no se abre.** Comprueba que tiene permiso de ejecución. Si el sistema pide «FUSE»: instala `fuse-libs` (Fedora) o `libfuse2` (Debian/Ubuntu); o ejecútala con `./Escriptor-….AppImage --appimage-extract-and-run`.

**macOS dice que la aplicación está dañada.** Si la has descargado de la web oficial, ejecuta en Terminal `xattr -cr /Applications/Escriptor.app` y vuelve a abrirla.

**«No está codificado en UTF-8, así que no se abre para no estropearlo».** El archivo usa otra codificación (por ejemplo, Latin-1). Conviértelo a UTF-8 con otro programa y vuelve a abrirlo.

**«Este archivo ha cambiado en el disco mientras lo editabas».** Otra aplicación lo ha modificado. Elige entre **Recargar desde disco** o **Conservar mis cambios** (sección 5).

**No se encuentra un archivo de la colección («no encontrado»).** Se movió o se borró. Quítalo de la colección o restáuralo en su sitio.

**No veo la barra de progreso.** Comprueba que: el documento lleva `#etiqueta@words/N` con una cifra válida (o `@words` sin cifra, y otro archivo de la colección declara la cifra); es la **primera** `@words` del documento; y la etiqueta no está dentro de un bloque de código.

**Un archivo no suma en el total de una etiqueta.** Debe llevar `#etiqueta@words`, pertenecer a la misma colección y estar guardado (los documentos sin guardar cuentan solo consigo mismos).

**El buscador no encuentra algo que sé que está.** Recuerda: mínimo 2 letras, `ñ` y `ç` son letras distintas, y varias palabras se buscan como frase seguida. Busca en las colecciones y en los documentos abiertos, no en carpetas que no estén en ninguna colección.

## Versión beta

La versión beta es gratuita y completa, sin clave. Cada versión funciona **seis meses** desde que se publica; las dos últimas semanas lo indica en la barra de estado. Al caducar puedes abrir y leer tus documentos, pero no escribir: descarga la versión más reciente. Para contar un fallo o una idea usa **Ayuda › Enviar comentarios…**, que prepara un correo en tu programa de correo.
