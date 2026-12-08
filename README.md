# Catálogo de Minecraft

Proyecto de Lenguajes de Marcas: una web en español sobre los Mobs (criaturas) de Minecraft, usando datos reales de una API pública gratuita. 

🌐 **El sitio publicado:** <https://nsangar1606-crypto.github.io/catalogo-minecraft/>

## La API que he elegido

- **Nombre:** Astroworld API 
- **Qué ofrece:** Esta API nos ofrece datos de Minecraft (criaturas, biomas, objetos, versiones...) en formato JSON
- **De dónde sale:** Esta la encontramos en un repositorio donde hay lista de Publics APIs, en la categoría *Games & Comics*
- **Quién la mantiene:** Astroworld MC [Git de Astroworld](https://github.com/astroworld-mc)
- **Documentación:** [Enlace API](https://api.astroworldmc.com)
- **Auth:** no necesita clave y tiene **HTTPS:**

## Condiciones de uso

- Es gratis y no requiere registro.
- Límite de 100 peticiones por minuto por IP.
- Exige un enlace visible en las páginas que usan sus datos: [Powered by Astroworld API](https://api.astroworldmc.com) — lo llevará el pie de todas las páginas.
- El **código** de la API está publicado como software libre con **licencia MIT**, basicamente la podemos leer y reutilizar en su GitHub. Los **datos** que uso se amoldan a las condiciones de arriba. 

## Peticiones que he hecho

- `GET /api/v1/mobs`  La lista completa: 76 criaturas
- `GET /api/v1/mobs/creeper`  Los datos de la ficha del Creeper
- `GET /api/v1/mobs/axolotl`  Los datos de la ficha del Axolotl
- `GET /api/v1/mobs/ender-dragon`  Los datos de la ficha del Ender Dragon
- `GET /api/v1/versions`  Las fechas de lanzamiento de cada versión

Todas las respuestas están guardadas tal cual llegaron de la API en la carpeta `datos/`, y es de ahí de donde sale todo el contenido del sitio web.

## Tabla de campos de una criatura

| Campo del JSON | Tipo | Qué es para el lector |
|---|---|---|
| `name` | texto | El título de la ficha y el texto del enlace del catálogo |
| `id` | texto | Identifica la criatura; decide el nombre de su ficha |
| `type` | texto cerrado | Agrupa el catálogo: pacíficos, neutrales, hostiles, jefes |
| `hp` | número | La salud; se lee «Salud: 20» y es columna de la comparativa |
| `damage.easy` / `normal` / `hard` | números | El daño que causa según la dificultad del juego |
| `xpDrop.min` / `max` | números | La experiencia que da al matarlo |
| `drops[]` | lista de objetos | Tabla de botín: objeto, cantidad y % de probabilidad |
| `spawnBiomes[]` | lista de textos | Los biomas donde aparece |
| `spawnConditions` | texto largo | En qué condiciones aparece |
| `behavior` | texto largo | Cómo se comporta; será el párrafo principal de su ficha |
| `weaknesses[]` | lista de textos | Contra qué es débil |
| `tameable` + `tamingMethod` | booleano + texto | Si se puede domar, y con qué se consigue |
| `breedable` + `breedingItem` | booleano + texto | Si se puede criar, y con qué comida |
| `versionAdded` | texto | La versión del juego en la que apareció |
| `notes` | texto largo | Curiosidades y datos extra |

Cabe recalcar que esta tabla es para poder ver de forma más ordenada todos los datos que nos ofrece la API cuando solicitamos información de una criatura, pero no hemos usado todos los campos, solamente los que resaltaban como información más valiosa. 

## Contenido del proyecto

- [x] README con la API y la tabla de campos
- [x] carpeta `datos/` con los JSON descargados de la API
- [x] `index.html` (portada)
- [x] `catalogo.html` (catálogo)
- [x] `fichas/` (3 fichas con la misma estructura)
- [x] `comparativa.html` (tabla comparando 8 criaturas)
- [x] `sobre-los-datos.html` (explicación de la API)
- [x] `propuesta.html` (formulario)
- [x] `assets/img/` (las imágenes de las criaturas)
- [x] validación de las 8 páginas con el W3C

## Contenido de cada página (8)

- **index.html**: La portada donde se habla de qué es el sitio, de dónde salen los datos (con enlace a la API y su atribución), 3 criaturas destacadas (una hostil, una pacífica y un jefe) con su imagen y datos, y el tráiler oficial del juego insertado desde YouTube.
- **catalogo.html**: Catálogo donde vemos las 15 criaturas, agrupadas según su campo `type` en cuatro secciones (pacíficos, neutrales, hostiles y jefes), cada una con su imagen, su nombre y tres datos clave (salud, daño y experiencia). Las tres que tienen ficha llevan el enlace a ellas.
- **fichas/axolotl.html, fichas/creeper.html, fichas/ender-dragon.html**:Son las plantillas completas de cada criatura: datos clave como lista de definición (salud, daño por dificultad, experiencia, si se puede domar o criar), tabla de botines cuando los hay, biomas y condiciones de aparición, comportamiento, debilidades y curiosidades con la versión en que apareció. Las tres fichas tienen exactamente la misma estructura.
- **comparativa.html**: Una tabla con `caption` que compara 8 criaturas en 4 datos (tipo, salud, daño normal y XP máximo), con cabeceras de fila y de columna identificadas con `scope` y una fila de resumen (`tfoot`) con las medias y el máximo.
- **sobre-los-datos.html**: La ficha de la API: qué es, quién la mantiene, su licencia y condiciones, las atribuciones, las peticiones que hice y la transformación real: un fragmento del JSON junto al HTML en el que se convirtió, con su tabla-puente donde se ve de forma más ordenada.
- **propuesta.html**: El formulario para proponer una criatura nueva: 16 campos agrupados en 4 bloques (`fieldset` con su `legend`) según la tabla de campos, con cada control adaptado al tipo de su dato (lista cerrada para el tipo, números con rango, URL, áreas de texto…) y la validación del navegador (obligatorios marcados con asterisco, longitudes y rangos).
- **datos/**: Las respuestas reales de la API: `mobs.json`, `mob-creeper.json`, `mob-axolotl.json`, `mob-ender-dragon.json` y `versions.json`. De aquí sale todo el texto del sitio.
- **assets/img/**: Las imágenes de las criaturas, guardadas en minúsculas y sin espacios, con su `alt`.

## Decisiones de marcado

1. **Los datos «nombre: valor» van en listas de definición, no en tablas.** Dudé entre presentarlos como `dl` o como tabla. Me quedé con la lista (`dl`/`dt`/`dd`) porque cada dato es un par único; las tablas las reservé para cuando hay varios objetos con los mismos campos: la tabla de botines de las fichas y la comparativa.
2. **Botines vacíos: párrafo en vez de tabla.** El axolotl y el Ender Dragon no sueltan botines (el campo `drops` llega vacío del JSON). En su ficha puse un párrafo en lugar de una tabla vacía, y pasa exactamente lo mismo con el Ender Dragon.
3. **En las fichas la navegación no lleva `aria-current`.** En las páginas de la raíz, el enlace de la página actual va marcado, pero las fichas no están en el menú y he decidido no utilizar `aria-current` porque en el caso de haberlo utilizado, marcaría en cualquiera de las fichas como "página actual" o "catálogo" cuando realmente no es así. 
4. **Los nombres: traducidos con criterio.** Traducí al español los nombres de las criaturas (vaca, oveja, camello...), excepto los que la comunidad usa en inglés (Creeper, Enderman, Warden, Wither, Ender Dragon...).

## La paleta de colores

Todo el color del sitio vive en **variables CSS** en el `:root`: una sola vez para el modo claro, reescritas en el `@media (prefers-color-scheme: dark)` para el oscuro, que se activa solo según el sistema.

| Variable | Modo claro | Modo oscuro | Para qué |
|---|---|---|---|
| `--color-fondo` | `#f3eede` | `#1f1f1f` | El fondo de todas las páginas |
| `--color-texto` | `#1f1f1f` | `#f0e9d6` | El texto |
| `--color-primario` | `#7a3e06` | `#7ccf7c` | El color de la casa: enlaces, botones, bordes, cabeceras de tabla, foco... |
| `--color-pacifico` | `#3e7d3e` | `#7ccf7c` | Borde y tinte de las tarjetas pacíficas |
| `--color-neutral` | `#b8860b` | `#e3c25a` | Borde y tinte de las neutrales |
| `--color-hostil` | `#b03a2e` | `#e88b7d` | Borde y tinte de las hostiles, y campo inválido |
| `--color-jefe` | `#7b4fa2` | `#b892e6` | Borde y tinte de los jefes |
| `--color-codigo-fondo` | `#24211c` | `#141311` | Los bloques de código, con look de terminal |

Los tintes de tipo salen de `color-mix` (mezclar el color del tipo con el fondo de la página), así se adaptan solos a cada modo.

## Tipografías

- **Títulos (h1, h2, h3):** *Pixelify Sans*, de Google Fonts;  fuente pixel con ese aire de juego, con acentos españoles y licencia libre (OFL).
- **Cuerpo:** *Nunito* (400 y 700), redondeada y cómoda para leer.

## Decisiones de diseño

1. **Mobile-first de verdad.** La base del CSS es el móvil de 360 px, con dos puntos de ruptura: **640 px** (el catálogo se hace cuadrícula, el contenido y la cabecera recogen su padding ancho) y **768 px** (la ficha a dos columnas, títulos más grandes). Todos los `@media` juntos en una sección al final del CSS, como recomienda la teoría.
2. **El catálogo cambia de columnas solo.** Con `repeat(auto-fill, minmax(260px, 1fr))` es el navegador quien calcula: 1 en móvil, 2 en tablet, 3 en escritorio. Los títulos ocupan el ancho completo y el espaciado lo pone el `gap`.
3. **La ficha, distinta en escritorio.** Apilada en móvil; desde 768 px la imagen cruza a la izquierda la cabecera, los datos a la derecha y las secciones a ancho completo.
4. **La tabla comparativa en el móvil: filas como tarjetas.** A 360 px cinco columnas no caben, así que cada fila se convierte en una tarjeta: los `td` llevan `data-etiqueta` con el texto de su cabecera, el `thead` se oculta y cada dato se etiqueta con `content: attr(data-etiqueta)`. Desde 640 px todo vuelve a ser tabla con `revert`. El `caption` se mantiene siempre.
5. **La cabecera es un bloque de tierra.** La imagen del bloque de fondo, oscurecida sin editarla con `background-blend-mode: multiply` para que el texto claro cumpla contraste. Apilada en móvil, en fila desde 640 px.
6. **Cero desplazamiento horizontal a 360 px**, revisado página por página: campos con `box-sizing`, imágenes con `max-width`, menú con `flex-wrap`, cabecera apilada y tabla en tarjetas.

## Capturas

![La portada en un móvil de 360 px, modo claro](capturas/captura_index_movil_claro.png)

![El catálogo en escritorio y modo oscuro: la cuadrícula reparte las criaturas en columnas y cada tipo lleva su color](capturas/captura_catalogo_escritorio_oscuro.png)

![La ficha del Creeper en móvil y modo oscuro, con los datos en su caja y la tabla de botines](capturas/captura_ficha_creeper_movil_oscuro.png)

![La comparativa en móvil y modo oscuro: cada fila se convierte en una tarjeta con sus datos etiquetados](capturas/captura_comparativa_movil_oscuro.png)

![La comparativa en escritorio y modo claro: la tabla de verdad con su cabecera de color](capturas/captura_comparativa_escritorio_claro.png)


## Validación

He pasado las 8 páginas del sitio por el validador HTML del W3C ([validator.w3.org](https://validator.w3.org)), subiendo cada fichero desde el disco local: al cerrar la fase 1 y de nuevo al final de la fase 2, tras todos los cambios de clases y estructura.

| Página | Resultado |
|---|---|
| index.html | sin errores |
| catalogo.html | sin errores |
| comparativa.html | sin errores |
| propuesta.html | sin errores |
| sobre-los-datos.html | sin errores |
| fichas/creeper.html | sin errores |
| fichas/axolotl.html | sin errores |
| fichas/ender-dragon.html | sin errores |

La hoja de estilos pasó por el [validador de CSS del W3C](https://jigsaw.w3.org/css-validator/) (subiendo el fichero, porque el sitio aún no estaba publicado): **0 errores**, con 3 avisos por usar `var()`, el validador no comprueba estáticamente las variables CSS, justamente lo que se busca al definirlas. En este caso los avisos están justificados.

Ya publicado, revalidé por URI — estos enlaces revalidan el resultado en vivo:

- Validación CSS: [resultados para `css/styles.css`](https://jigsaw.w3.org/css-validator/validator?uri=https%3A%2F%2Fnsangar1606-crypto.github.io%2Fcatalogo-minecraft%2Fcss%2Fstyles.css&profile=css3svg&usermedium=all&warning=1&lang=es)
- Validación HTML: [resultados para `index.html`](https://validator.w3.org/nu/?doc=https%3A%2F%2Fnsangar1606-crypto.github.io%2Fcatalogo-minecraft%2Findex.html) (en las demás páginas, igual cambiando el nombre del fichero en el enlace)

## Accesibilidad

Analicé 4 páginas con **Lighthouse** (index, ficha del Creeper, propuesta y comparativa): **100 en Accesibilidad, Buenas prácticas y SEO en todas**, sin una sola auditoría de accesibilidad fallida. No hubo nada que corregir a raíz del análisis, ya que los fallos que sí hubo aparecieron durante la fase y se cazaron en caliente: los tres enlaces de salto rotos, un `</time>` sin cerrar y el foco del menú que no se veía sobre la banda de tierra.

## Lo que me ha aportado separar el contenido de la presentación

El color primario me dio la mejor prueba: lo cambié **dos veces** durante la fase (los commits «Indecision de colores» y «Cambiamos el color primario del modo claro, porque sino no se va a ver» lo cuentan) y cada cambio fue tocar **una línea** del `styles.css` el valor de `--color-primario` para que se aplicara solo en las 8 páginas: enlaces, botón, bordes de tarjetas, cabeceras de tabla, foco... sin abrir ni un solo HTML. Eso es exactamente lo que aporta separar el contenido de la presentación.


## Créditos y atribución

- **Datos de criaturas:** [Powered by Astroworld API](https://api.astroworldmc.com) — enlace visible en el pie de todas las páginas.
- **Imágenes del juego:** Mojang, vía [minecraft.wiki](https://minecraft.wiki).
- **Tráiler de la portada:** el oficial del canal *Minecraft* de Mojang en YouTube.
- Minecraft y sus contenidos son de Mojang Synergies / Microsoft.

## Cierre

**Lenguajes y estándares.** En el repositorio conviven cuatro lenguajes: el **HTML5** del contenido (estándar vivo mantenido por el **WHATWG**), el **CSS** de la presentación (nivel 3 y siguientes, estandarizado por el **W3C**), el **JSON** de los datos de la API (especificado en la RFC 8259 por el **IETF**) y el **XML 1.0** del canal de sindicación (W3C), que en este proyecto sigue **RSS 2.0**, la versión congelada del formato cuya especificación mantiene el **RSS Advisory Board**.

**HTML de antes y de ahora.** Una decisión de marcado que lo resume es la fecha del tráiler en la portada: va en un `<time datetime="2025-12-09">9 de diciembre de 2025</time>`. En HTML 4.01 o XHTML 1.0 ese elemento no existía: la fecha habría sido texto suelto o un `<span class="fecha">`, indistinguible para las máquinas de cualquier otro texto. Con `<time>`, la máquina lee `datetime` (una fecha exacta y comparable) mientras el lector ve el texto amable, sin perder nada de presentación ni de semántica.

**Sindicación.** Elegí **RSS 2.0** por ser el formato clásico, simple y compatible con cualquier lector: un `<channel>` y una `<item>` por criatura con su nombre, su enlace, un resumen y su fecha en formato RFC 822. El validador del W3C dio el canal por válido ([resultado](http://validator.w3.org/feed/check.cgi?url=https%3A//nsangar1606-crypto.github.io/catalogo-minecraft/canal.rss)) y la portada lo anuncia con `<link rel="alternate">` para que los lectores lo descubran solos. Tiene sentido suscribirse para cualquiera interesado en el catálogo — compañeros, profesora o aficionados —: el lector avisa solo cada vez que se añade un mob nuevo, sin cuentas ni correos. En la captura se ve el canal funcionando en **Inoreader**, con sus 15 entradas a la espera:

![El canal del catálogo funcionando en el lector Inoreader, con sus 15 entradas](capturas/captura_lector_rss.png)

