# Hiru Fisioterapia · rediseño web

## Notas del proyecto (traídas de la memoria de Claude el 2026-10-12)


Rediseño de fisiohiru.com (Hiru Fisioterapia Zentrua, Legazpi, desde 2016). Web actual: Joomla 3.10 + PHP 5.5 (obsoleto). Usuario solo tiene acceso al panel Joomla, no al hosting. Plan: web nueva moderna, bilingüe EU/ES, alojada en el Hostinger del usuario; dominio/DNS y correo (hiru@fisiohiru.com) pendientes de aclarar con el cliente antes de migrar.

Material extraído (2026-09-29) en ~/Proyectos/fisiohiru/_original/ (contenido.md con 47 páginas EU/ES, img/ con logo y foto real del equipo A12C64F9...JPG). Marca: negro + amarillo mostaza, logo manuscrito "Hiru" con columna vertebral.

**Why:** usuario diseñador (borrostudio) haciendo rediseños para clientes.
**How to apply:** empezar por el diseño; no tocar el Joomla en producción.

Estado 2026-09-29: home v1 hecha en ~/Proyectos/fisiohiru/web/index.html (HTML estático, dirección "cálido y cercano": gris piedra + negro + amarillo #FFCC23, Bricolage Grotesque + Hanken Grotesk, EU/ES con spans lang). Preview: el servidor no puede leer Downloads (permiso macOS), así que se sirve una copia rsync en el scratchpad (config "fisiohiru" en Downloads/.claude/launch.json, puerto 4310). ?static desactiva animaciones, ?theme=light|dark fuerza tema.

v2 (2026-09-29): 9 fotos generadas en Magnific (Seedream 5 Pro, 2k) sustituyen el stock; originales en ~/Proyectos/fisiohiru/_gen, versiones web en web/assets. Logo agrandado a 62px (nav 80px). Pendiente: la foto de instalaciones es IA; debería sustituirse por una real del centro.

v3 (2026-09-30): sección Servicios cambiada de bento a índice interactivo (acordeón de 4 categorías + imagen sticky que cambia; en móvil la imagen va dentro del acordeón). Nueva foto emakumea.jpg (Magnific).

v4 (2026-09-30): 4 páginas de servicio (teknika-aurreratuak, emakumearen-osasuna, osteopatia, medikuntza-txinatarra-nutrizioa .html) generadas con ~/Proyectos/fisiohiru/build/build.py desde build/content.py (textos EU/ES). CSS/JS compartidos en web/assets/styles.css y main.js. Chips de la home enlazan a anclas. Texto de Nutrizionista inventado genérico (la página original daba error 500): validar con cliente.

Repo (2026-09-30): github.com/borro-studio/fisiohiru (público). Vista previa: https://borro-studio.github.io/fisiohiru/ servida desde rama gh-pages. Actualizar: commit en main y luego 'git subtree push --prefix web origin gh-pages'. gh CLI instalado en ~/.local/bin/gh (sin scope 'workflow', por eso no se usa GitHub Actions). Páginas con noindex mientras sea borrador.

v5 (2026-09-30): páginas legales (lege-oharra, pribatutasun-politika, cookie-politika) generadas desde build/content_legal.py; titular y NIF pendientes (DATA). Web sin cookies ni peticiones externas: fuentes/iconos en local (icons subset), mapa Google solo al pulsar. Dirección a confirmar: la privacidad vieja decía Plazaola 5, 20320 (errata), el pie Plazaola 4, 20230. Web vieja fisiohiru.com dejó de responder (conexión rechazada) el 30-09.

v6 (2026-12-08): home sin la mención a ecografía en la intro ni el bloque de cifras (5/16/6); Servicios con título grande (clamp 3-6.5rem), línea separadora y acordeón más grande. Vista previa local: config 'fisiohiru' de Downloads/.claude/launch.json apunta ya a ~/Proyectos/fisiohiru/web.

Fotos (2026-12-08): mejoradas con Magnific (creative 4x, sparkle) las fotos reales del centro: instalaciones (home), T-Care y ecógrafo (página de técnicas). Originales mejorados en _mejoradas/ (no se sube). Regla del cliente: NO usar ninguna foto en la que salga la cara de un chico, aunque esté pixelada (por eso se descartó la de Mézières). Pendiente: sacar del panel de Joomla (Multimedia / JCE) el resto de imágenes y Taldea2, taldea3 y el horario, que dan error 500 en la web pública.

Fotos v2 (2026-12-08): descargadas las ~76 imágenes de la biblioteca Multimedia de Joomla (vía Claude in Chrome con la sesión del usuario) en _joomla/ (no se sube). Usadas: grupo de hipopresivos (tarjeta clases), sala de clases (tarjeta Pilates), galería de instalaciones en la home (pasillo, recepción, 2 cabinas, gimnasio, mejoradas 4x), cabina uroginecológica e hipopresivos (página mujer), Mézières-2 (osteopatía), estuche de ganchos (técnicas). Fachada mejorada en _mejoradas/ sin usar (texto del vinilo deformado). Descartadas por caras de chico: Mézières-1, foto antigua del equipo, ganchoterapia fd5, bebé de osteopatía pediátrica.
