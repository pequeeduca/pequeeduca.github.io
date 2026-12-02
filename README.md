# PequeEduca Digital — Prototipo web

Trabajo académico de **Camila Andrea Santana Ortega**.
Empresa ficticia dedicada a la educación infantil con herramientas digitales.
Lema: **"Aprender jugando"**.

> Este sitio es (1) un prototipo visual para decidir el diseño y (2) una fuente
> de fragmentos de código y textos listos para copiar y pegar en **Google Sites**
> (que no permite importar HTML). Fecha de entrega: **3 de diciembre**.

---

## Paleta de colores (para repetir en Google Sites)

| Uso | Color | HEX |
| --- | --- | --- |
| Amarillo alegre (logo, acentos, íconos) | 🟡 | `#FFC93C` |
| Coral / naranja (botones principales) | 🟠 | `#FF6B4A` |
| Verde (iconos, tarjetas) | 🟢 | `#2FBF87` |
| Azul (banner, enlaces, botón secundario) | 🔵 | `#2E86DE` |
| Morado (banner, acentos) | 🟣 | `#A66CFF` |

Colores de apoyo:

- Texto principal (tinta): `#2B2B4C`
- Texto secundario: `#55557A`
- Fondo de página: `#FFF9EF`
- Blanco: `#FFFFFF`

**Tipografías:** Fredoka (títulos) y Nunito (textos), con esquinas
redondeadas, botones grandes y bordes de 3 px para que destaquen.

**Uso accesible del color (contraste AA):**

| Elemento | Color de fondo | Color de texto | Contraste |
| --- | --- | --- | --- |
| Texto sobre fondo claro | `#FFF9EF` | `#2B2B4C` | ~15:1 ✅ |
| Texto secundario | `#FFF9EF` | `#55557A` | ~6.8:1 ✅ |
| Enlaces en el cuerpo | `#FFF9EF` | `#1C63C9` | ~5.7:1 ✅ |
| Botones y menú activo | `#FFC93C` / `#FF6B4A` | `#2B2B4C` | ~4.8:1 ✅ |
| Texto del banner | degradado azul-morado + oscurecido al 42% | `#FFFFFF` | ~6.5:1 ✅ |
| Pie de página | `#2B2B4C` | `#FFC93C` / `#FFD9A0` | ~8.8:1 ✅ |

Se usan las versiones oscuras `--azul-oscuro: #1C63C9` y
`--coral-hondo: #C0391B` cuando el texto debe leerse sobre fondos claros.

---

## Estructura de archivos

```
pequeeduca/
├── index.html          Inicio (banner, bienvenida, 3 tarjetas, QR)
├── mision.html         Misión
├── vision.html         Visión
├── instalaciones.html  Diseño de instalaciones físicas (Floor Planner) + mapa
├── juegos.html         Juegos con Educaplay
├── css/
│   └── styles.css      Todos los estilos (prototipo)
├── img/
│   ├── hero.svg        Ilustración del banner de Inicio
│   ├── mision.svg      Ilustración de la Misión
│   ├── vision.svg      Ilustración de la Visión
│   ├── juegos.svg      Ilustración de los juegos
│   ├── logo.png        Logo (oso azul, fondo blanco 512×512)
│   ├── plano-90m2.jpg  Plano real de las instalaciones (654×715)
│   └── cc-by.svg       Distintivo de la licencia CC BY 4.0
├── favicon/
│   └── favicon.png     Ícono de la URL (512×512 px)
├── snippets/           Fragmentos de código para Google Sites
│   ├── textos-*.txt        Textos finales de cada página
│   ├── licencia-cc.txt     Bloque CC BY 4.0
│   ├── pie-pagina.txt      Contacto + redes sociales
│   ├── mapa.txt            Iframe de Google Maps satelital
│   ├── qr-video.txt        QR del video + frase
│   ├── educaplay.txt       3 juegos embebidos
│   └── floorplanner.txt    Plano de Floor Planner
└── README.md           Este archivo
```

---

## Accesibilidad

- Textos alternativos (`alt`) descriptivos en todas las imágenes.
- Enlace "Saltar al contenido principal" en las cinco páginas.
- Navegación por teclado con foco visible (contorno coral de 4 px).
- Menú con `aria-current="page"` en la página activa.
- Contraste de texto revisado (tabla de la sección de paleta).
- Etiquetas `aria-labelledby` en las secciones y el pie de página.
- HTML con `lang="es"` y metadescripciones en cada página.

---

## Cómo abrir la página en el navegador

1. Abre la carpeta `pequeeduca`.
2. Haz doble clic en **`index.html`**.
3. Se abrirá en el navegador predeterminado (Chrome, Edge, Firefox).
4. Navega con el menú superior: Inicio → Misión → Visión → Instalaciones → Juegos.
5. Para revisar en pantalla de celular, presiona `F12` y luego `Ctrl + Shift + M`.

También puedes arrastrar `index.html` con el mouse hasta el ícono del navegador.

---

## Fases del proyecto

- [x] **Fase 1:** prototipo estructurado (sin funcionalidad).
- [x] **Fase 2:** contenido y materiales (imágenes, favicon, licencia CC, snippets, accesibilidad).
- [x] **Fase 3:** piezas funcionales (mapa satelital, QR del video, Educaplay, Floor Planner).
- [x] **Fase 4:** guía de armado en Google Sites y lista de verificación de los 10 elementos obligatorios.

---

## Guía de armado en Google Sites (paso a paso)

**Paso 1 — Crear el sitio**
1. Ve a [sites.google.com](https://sites.google.com) con la cuenta de Google.
2. Pulsa **+** (Crear nuevo sitio) en blanco.
3. En **Configuración (engranaje) → Imágenes de marca**, sube
   `favicon/favicon.png` como logotipo (48×48 o más) y como imagen de portada.
4. En **Configuración → Temas**, elige un tema claro y cambia el color de
   énfasis por el amarillo `#FFC93C`.

**Paso 2 — Crear las páginas**
1. En el panel derecho (**Páginas**), pulsa **+** y crea:
   `Inicio`, `Misión`, `Visión`, `Diseño de instalaciones`, `Juegos`.
2. En **Configuración → Navegación**, ordena: Inicio · Misión · Visión ·
   Instalaciones · Juegos.
3. En la portada, escribe el título **PequeEduca Digital** y el lema
   **Aprender jugando**.

**Paso 3 — Pegar los textos**
1. Abre cada archivo `snippets/textos-*.txt`.
2. Copia el contenido y pégalo en Google Sites con
   **Insertar → Texto** (usa los estilos Título / Subtítulo / Normal).
3. Copia también `snippets/pie-pagina.txt` al final de **cada página**
   (Insertar → Código de inserción para conservar los colores).

**Paso 4 — Subir imágenes**
1. **Insertar → Imágenes → Subir** y elige:
   `img/hero.svg`, `img/mision.svg`, `img/vision.svg`,
   `img/plano-90m2.jpg`, `img/juegos.svg`.
2. En cada imagen escribe el texto alternativo (clic en la imagen →
   **Editar → Texto alternativo**) usando el que está en `snippets/`.

**Paso 5 — Pegar los fragmentos (Código de inserción)**
1. **Insertar → Código de inserción** y pega el contenido de:
   - `mapa.txt` → página Instalaciones (vista satelital).
   - `qr-video.txt` → página Inicio (video de bienvenida).
   - `educaplay.txt` → página Juegos (3 juegos).
   - `floorplanner.txt` → página Instalaciones (plano).
   - `licencia-cc.txt` → pie de todas las páginas.
2. Pulsa **Insertar** y arrastra el bloque al lugar deseado.
3. Verifica que los iframes tengan `width="100%"`.

**Paso 6 — Favicon**
En **Configuración → Imágenes de marca** sube `favicon/favicon.png`.
(Es lo que aparece en la pestaña del navegador.)

**Paso 7 — Publicar**
1. Pulsa **Publicar** (esquina superior derecha).
2. Elige la dirección (ej: `sites.google.com/view/pequeeduca-digital`).
3. Confirma **Publicar**.
4. Copia el enlace y compártelo.
5. Para editar después: **Publicar → Editar publicación**.

---

## Lista de verificación: los 10 elementos obligatorios

| # | Elemento | Estado | Dónde queda cubierto |
| --- | --- | --- | --- |
| 1 | Encabezado o título de la página | ✅ | Título "PequeEduca Digital" en el banner de las 5 páginas + `<title>` |
| 2 | Imágenes destacadas alusivas | ✅ | `img/hero.svg`, `mision.svg`, `vision.svg`, `plano-90m2.jpg`, `juegos.svg` |
| 3 | Menú con Inicio, Misión, Visión y Diseño de instalaciones | ✅ | Menú superior en las 5 páginas (incluye además Juegos) |
| 4 | Redes sociales | ✅ | Pie de página: Facebook, Instagram, YouTube, TikTok |
| 5 | Licenciamiento con Creative Commons | ✅ | `img/cc-by.svg` + enlace CC BY 4.0 en el pie; `snippets/licencia-cc.txt` |
| 6 | Ubicación satelital de la empresa | ✅ | `snippets/mapa.txt` (iframe `t=k` vista satelital) |
| 7 | Video de bienvenida con código QR | ✅ | `img/qr-video.png` + `snippets/qr-video.txt` con la frase |
| 8 | Ícono de URL (favicon) | ✅ | `favicon/favicon.png` (512×512) + etiqueta `<link rel="icon">` en las 5 páginas |
| 9 | Información de contacto | ✅ | Pie de página: correo, teléfono, dirección y horario |
| 10 | Herramienta web vista en el curso (Google Sites) | ✅ | El sitio se publica en Google Sites con esta guía |

### Pendientes de datos tuyos (antes del 3 de diciembre)

- [x] ~~Dirección exacta~~ → **lista**: Centro Comercial Gran Manzana, Diagonal 38A #82-12, Piso 2, local 10.
- [x] ~~Vista satelital~~ → **lista**: iframe con coordenadas 10.3994761, -75.4596886.
- [x] ~~Enlaces de Educaplay~~ → **los 3 listos** (crucigrama, sopa de letras, memoria).
- [x] ~~Plano de Floor Planner~~ → **listo**: preview `img/plano-90m2.jpg` en el banner + enlace de Floor Planner debajo.
- [x] ~~Logo~~ → **listo**: `img/logo.png` (oso azul sobre fondo blanco) + favicon nuevo.
- [x] ~~Contacto y redes~~ → **listos**: pequeeduca@gmail.com, WhatsApp 315 858 0552, Facebook Peque Educa, Instagram @PequeEduca.
- [x] ~~Enlace del video~~ → **listo**: https://www.youtube.com/watch?v=ZdyZ0i2SCHQ — QR de `img/qr-video.png` regenerado **y verificado** (descodificado, apunta al enlace exacto).
- [ ] **Sitio publicado en Google Sites** → el QR que ya está dentro del video apunta a la página; hay que publicar en Sites y comprobar que esa sea la URL codificada.
- [ ] Enlaces reales de las redes sociales → reemplazar los `#` (Facebook, Instagram, YouTube, TikTok).
