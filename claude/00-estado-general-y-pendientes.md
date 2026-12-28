# Estado general y pendientes — Página web de IGI

> Archivo creado el 2026-09-02 por la rutina semanal del blog, porque el
> repo no lo tenía versionado. Reglas reconstruidas a partir de la
> consigna de la rutina y de las notas ya publicadas.

## Reglas permanentes

1. Nunca tocar ni borrar `CNAME` ni `google7c95af54c2fa6355.html`.
2. Estructura de nota: copiar `blog/cuanto-gana-cocinero-paraguay/index.html`
   (canonical, BlogPosting + BreadcrumbList, OG/Twitter, TOC escritorio y
   móvil, answer-box, FAQ, author-box, cta-final, sección Fuentes, related).
3. Analítica obligatoria en cada nota: GA4 `G-2H24GS3HKH` + Clarity
   `y1n5mo1dsk`, con el evento `blog_cta_click` sobre `.cta-final a`.
4. Enlaces internos solo a URLs reales del repo (`/{pais}/programas/x.html`,
   `/{pais}/ciudad.html`, `/filiales/`, `/blog/slug/`). Nunca hashes de raíz
   (`/#prog=`, `/#contacto`). El `lang`/`og:locale` debe coincidir con el
   país de los CTAs (es-AR ↔ `/ar/`, es-PY ↔ `/py/`).
5. Datos de sueldos, demanda o mercado: fuente enlazada con fecha. Sin
   fuente, no se afirma. Nunca inventar cifras.
6. Imágenes héroe: 16:9, 1200 y 800 px, jpg q82 + webp q80, dentro de la
   carpeta de la nota, sin repetir héroes de otras notas.
7. Al publicar: tarjetas nuevas arriba en `blog/index.html`, ítems nuevos
   arriba en `blog/feed.xml`, entradas en `sitemap.xml` con `lastmod`.
8. Verificación previa: JSON-LD válido, un solo h1, meta description de
   70 a 165 caracteres, enlaces e imágenes existentes, cero directivas
   internas filtradas al texto.
9. Publicar en `main`; si el push es rechazado, rama `claude/blog-<fecha>` + PR.
10. Fuentes y enlaces salientes (política editorial, 2026-12-01): las fuentes
    externas son organismos oficiales, sindicatos, cámaras empresariales,
    publicaciones científicas, estadísticas públicas y fuentes sectoriales
    independientes. No se mencionan, recomiendan ni enlazan otras
    instituciones de enseñanza gastronómica, ni se hacen comparaciones
    comerciales con ellas; se priorizan los enlaces internos a carreras,
    cursos, filiales y notas de IGI. Una referencia documental legítima e
    indispensable no se borra: se busca una fuente independiente que respalde
    lo mismo. Nunca inventar fuentes, datos ni atributos institucionales.
    Los enlaces a páginas propias (`igi-la.com`) no llevan `nofollow`.
11. `blog/cuanto-gana-pizzero-argentina/` tiene CTA editados a mano el
    2026-12-01 (bloque `.cta-inline` después del answer-box, `.cta-final
    .cta-cursos` al final, `<style>` propio y medición con `blog_cta_view` y
    `cta_position`). No regenerar esa nota desde plantilla ni pisar esos
    bloques; el enlazado interno puede seguir tocando los párrafos. No cambiar
    su fecha editorial por estos CTA. Es una prueba en una sola nota: no
    replicar en otras sin autorización.
12. `trabaja/index.html` lleva el píxel de Meta `1881684466482765` (IGI Web -
    Reclutamiento Paraguay) detrás de un aviso de consentimiento (2026-12-15).
    No regenerar esa página desde plantilla sin conservar ese bloque, el
    `Array.from(POS_SEL)` y los parámetros de campaña. El píxel se carga solo
    si la persona acepta; no agregar `fbevents.js`, `<noscript>` de Meta ni
    llamadas a `fbq` fuera de `igiAds`. A Meta no va ningún dato del
    postulante: no pasar datos en `fbq('init')`, no quitar
    `autoConfig=false`, no sumar parámetros de texto libre a `JobApplication`
    ni a `SubmitApplication` (evento estándar, sumado el 2026-12-15: sale en
    el mismo momento y con el mismo candado que `JobApplication`).
    No copiar el píxel a otras páginas sin autorización.

## Resumen de corridas

### 2026-12-28 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier, runReport sobre properties/392456474,
28/11 a 27/12/2026, limit 250; la acción exige `dateName`). Blog en el top
250: metodos-de-coccion 403, salsas-madre 376, cuanto-gana-mozo-AR 229,
cuanto-gana-panadero-AR 159, cuanto-gana-chef-AR 152, que-estudiar-chef 152,
/blog/ 136, cuanto-cuesta-AR 127, cortes 116, diferencias 115, calcular-costo
104, barista-AR 99, mise-en-place 92, pastelero-AR 85, cremas 83, fondos 79,
ayudante-AR 78, harinas 74, cuanto-cuesta-CO 72, bartender-AR 72,
cuanto-dura-chef 71, masas-basicas 70, laminadas 67, brigada 64, merengues 60,
alfajor 59, chef-CO 58. Evento blog_cta_click: 41 en 30 días (blog_cta_view
11, whatsapp_click 3.077, generate_lead 344, postulacion 1.076,
job_application 921, ads_consent 1.339). Fichas: /ar/ 10.154, /trabaja/ 4.066,
home 3.777, /py/ 1.182, chef-internacional AR 759, barista AR 526, abc-chef AR
425, pastelero-int AR 374, abc-pastelero AR 335, /co/ 307, bartender AR 278,
/cl/ 274, cocineritos AR 253, maestro-pastelero AR 241, /bo/ 237, /br/ 136,
/uy/ 124; barista BO 59 (la ficha más vista de Bolivia), chef BO 30,
tecnico-superior BO 19, bartender BO 14; abc-panadero PY 15, chef PY 51.
Filiales: mar-del-plata y quilmes 190, pilar y posadas 157, la-plata 154.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya
tiene ~3.060 palabras (127 vistas), así que se ampliaron dos notas cortas con
intención de búsqueda y ficha con tráfico: `abc-panadero-curso-panificacion-
inicial` (675 palabras, 9 vistas; es-PY, fichas ABC Panadero PY 15 y AR 156) y
`chef-internacional-es-para-vos` (461 palabras, 6 vistas; es-PY, ficha Chef
Internacional AR 759, la más vista del sitio, y PY 51). Ambas conservan lang
es-PY, autoría «Equipo Académico IGI», fecha de publicación 2026-08-24 y héroe;
CTA a /py/ con enlaces inline a las fichas AR y BO. País de la semana: Bolivia
(rotación tras CO+BO el 12-21). Brasil sigue en portugués con filiales «em
breve»: sin nota BR. Chile y Uruguay sin fichas: nada. La nota de intención es
`trabajar-en-cruceros-cocinero-pastelero` (salida laboral + sueldos; la de
chef-AR ya mencionaba cruceros 14 veces sin guía propia).

Investigación: los 4 agentes de búsqueda no pudieron abrir ninguna página
externa (hosts no permitidos por la red de la sesión); todos los datos se
tomaron de los extractos indexados de los buscadores, con doble fuente cuando
hubo, y se dijo en la nota de fuentes de cada una. Se descartaron: Paylab
«barista» Bolivia (no existe la página; se usó la categoría gastronomía y
hostelería), aviso CazVid de barista a US$ 2.500–3.500 (atípico), «30 %»
nocturno Bolivia (no aparece; se publicó 25–50 %), cifra de nitrito del CAA
art. 323 bis (no verificada; se citó la UE), art. 726 del CAA (no verificado;
se citó 725 tris), FEHGRA «600.000 trabajadores» (sin fuente), participación
latinoamericana en tripulaciones (sin fuente), confirmación del Consejo de
Administración OIT del mínimo US$ 690 (se publicó como acuerdo del subcomité).

Publicado (cuerpo real dentro de `<article class="prose">`; generador en el
scratchpad de la sesión, misma estructura que las notas del 2026-12-21):
- `blog/cuanto-gana-barista-bolivia/` — 5.417 palabras, es-BO (tz −04:00),
  CTA `/bo/programas/barista.html` + `bartender.html` + `/bo/#contacto`. Héroe
  recortado de `prog-barista.jpg` (raíz del repo, no usado como héroe por otra
  nota): el banco `_banco` no tenía fotos de café ni barista sin usar. Tablas
  de referencias por fuente, LGT, liquidación y región; 8 FAQ, 51 fuentes;
  enlazada desde 12 notas. Completa la serie barista en AR/PY/CO/BO.
- `blog/trabajar-en-cruceros-cocinero-pastelero/` — 5.966 palabras, es-AR,
  CTA `/ar/programas/chef-internacional.html` + `pastelero-internacional.html`
  + `/ar/#contacto`. Foto `chef-retrato-cocina-01`. Tablas de requisitos por
  naviera y de sueldos publicados; MLC 2006, STCW por país, visa C1/D,
  partners de reclutamiento y estafas; 8 FAQ, 55 fuentes; enlazada desde 17.
- `blog/metodos-de-conservacion-alimentos-guia/` — 5.635 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `pastelero-internacional.html` +
  `/ar/#contacto`. Foto `alumnos-emplatado-01`. Tabla de 13 métodos; frío,
  calor, botulismo, aw, sal, humo, ácido, azúcar, confit, vacío, sous-vide,
  historia, rotulado, desperdicio, errores; 8 FAQ, 50 fuentes; enlazada desde 21.

Ampliadas: `abc-panadero-curso-panificacion-inicial` 675 → 4.151 (tabla de 8
bloques, porcentaje panadero con hidrataciones, fermentación y horno, mercado
PY y AR con CCR/Infonegocios/FAIPA/CIPAN/BCBA, escalas Res. MTESS 670/2026 y
CCT 478/06 enero 2027, CAA art. 21/725 tris/155 tris, Ley 27.642; FAQPage y
Fuentes nuevas; 8 FAQ, 29 fuentes; CTA suma `/py/programas/pastelero.html`) y
`chef-internacional-es-para-vos` 461 → 3.442 (tabla del plan de 22 materias
por área, clases y horarios, costos, mercado PY con Sinafocal/IP/MarketData/
ABC/La Nación y AR con FEHGRA/EPH/EMAE/Ente de Turismo CABA, sueldos PY y CCT
389/04, tabla de alternativas, checklist; FAQPage y Fuentes nuevas; 8 FAQ, 17
fuentes; CTA suma `/py/programas/abc-chef.html`).

Enlazado: párrafo contextual nuevo antes de la FAQ en 53 notas existentes
(incluidas las 6 con tráfico histórico: metodos-de-coccion, diferencias ya
enlazaba, que-estudiar-chef, mise-en-place, brigada y cuanto-cuesta-AR, más
salsas-madre, cuanto-gana-chef-AR, cuanto-gana-mozo no tocada por falta de
cluster). Desde las notas con tráfico se enlazaron además notas sin tráfico
del mismo cluster: arroces-y-risotto, curso-mozo-camarera-maitre,
cocina-sostenible, estudiar-pasteleria-para-emprender. 8 notas ya enlazaban y
se omitieron (idempotente). `cuanto-gana-pizzero-argentina` no se tocó (regla
11). dateModified y modified_time actualizados en las 55 notas tocadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 314
URLs y `lastmod` 2026-12-28 en el índice y en las 58 notas nuevas o tocadas;
XML validado). Banco de fotos: quedan 10 sin usar (alumnos-pizza, 3 de
cocineritos, emplatado-flor, emplatado-gourmet, hamburguesa, panaderia-alumnos-
panes, pasteleria-manga-vasitos, pasteleria-naked-cake); no hay fotos de
barista, bartender, parrilla, mozo, chocolate ni café. Verificación: JSON-LD
válido en las 58 notas tocadas, un h1, descriptions 159–164 caracteres en las
5 nuevas o ampliadas, todos los enlaces e imágenes internos existen, sin hashes
de raíz, GA4+Clarity+blog_cta_click en las 5, render comprobado con Playwright
(0 imágenes rotas, 0 errores de consola salvo los hosts de analítica bloqueados
por la red de la sesión).

### 2026-12-21 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier, runReport sobre properties/392456474,
21/11 a 20/12/2026, limit 210 de 353 rutas; se ejecuta con
execute_zapier_write_action aunque sólo lee). Blog en el top 210:
metodos-de-coccion 540, salsas-madre 408, cuanto-gana-mozo-AR 250,
que-estudiar-chef 185, cuanto-gana-panadero-AR 169, cuanto-gana-chef-AR 157,
/blog/ 155, diferencias 151, cuanto-cuesta-AR 142, cortes 133, barista-AR 123,
calcular-costo 118, mise-en-place 107, pastelero-AR 89, fondos 89,
bartender-AR 86, cremas 83, cuanto-cuesta-CO 81, laminadas 79, brigada 77,
cuanto-dura-chef 76, alfajor 69, chef-CO 65, masas-basicas 61, merengues 60,
cuanto-cuesta-PY 58, que-estudiar-pastelero 56, ayudante-AR 54, bogota 52.
Evento blog_cta_click: 54 en 30 días (whatsapp_click 3.356, generate_lead
373, postulacion 950, job_application 771, ads_consent 1.141). Fichas: /ar/
11.116, home 4.289, /trabaja/ 3.554, /py/ 1.417, chef-internacional AR 839,
barista AR 508, abc-chef AR 451, pastelero-int AR 394, abc-pastelero AR 377,
/cl/ 290, bartender AR 285, cocineritos AR 279, /co/ 278, maestro-pastelero
AR 264, mozo-maitre AR 209, /bo/ 202, catering AR 186, abc-panadero AR 178,
/br/ 141, /uy/ 134; barista BO 54, abc-pastelero CO 17, mozo-maitre PY 18;
filiales: mar-del-plata 219, quilmes 217, la-plata 187, pilar 175,
bahia-blanca 173. Datos en el scratchpad de la sesión (ga4_2026-12-21.txt),
no en el repo.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya
tiene ~2.950 palabras (142 vistas), así que se ampliaron dos notas cortas con
intención de búsqueda: `certificacion-academica-universitaria-uflo-igi` (524
palabras, 19 vistas; la de más tráfico entre las cortas) y
`curso-mozo-camarera-maitre-servicio-profesional` (448; ficha Mozo/Maître AR
209 vistas). País de la semana: rotación Bolivia + Colombia (la consigna sigue
diciendo «Colombia cero notas»: ya tiene 9). Brasil sigue en portugués con
filiales «em breve»: sin nota BR. Chile y Uruguay sin fichas: nada. La nota de
intención es `cuanto-gana-pastelero-bolivia`, que completa la serie «cuánto
gana un pastelero» en los cuatro países con oferta.

Investigación: los 5 agentes de búsqueda no pudieron abrir ninguna página
externa (hosts no permitidos por la red de la sesión); todos los datos se
tomaron de los extractos indexados de los buscadores, con doble fuente cuando
hubo, y se dijo en la nota de fuentes de cada una. Se descartaron: SMN Bolivia
2023 (sin fuente en extracto), WorldSalaries, «capitán de mozos» y «adicional
por idioma» del CCT 389/04 (no aparecen), CAA art. 726 (texto no verificado),
precio gremial de tortas en Colombia, SMN Bolivia 2027 (sin decreto). El
salario mínimo colombiano 2027 ($1.927.746 + $294.254) se publicó como
acuerdo anunciado el 15/12 pendiente de decreto. El dólar oficial boliviano ya
no es 6,96: se usó ≈11,74 (BCB/Red Uno) y se aclaró en la nota.

Publicado (cuerpo real dentro de `<article class="prose">`; generador propio en
el scratchpad, misma estructura que las notas del 2026-12-14):
- `blog/cuanto-gana-pastelero-bolivia/` — 3.594 palabras, es-BO (tz −04:00),
  CTA `/bo/programas/pastelero.html` + `diseno-tortas.html` + `/bo/#contacto`.
  Foto `pasteleria-manga-detalle-01`. Tabla de 6 referencias por fuente,
  ejemplo de liquidación propio, LGT, dólares, mercado, fechas, altura,
  emprender, comparación AR/PY/CO; 8 FAQ, 46 fuentes; enlazada desde 15 notas.
- `blog/abc-pastelero-colombia-que-se-aprende/` — 3.329 palabras, es-CO (tz
  −05:00), CTA `/co/programas/abc-pastelero.html` + `tecnico-pastelero.html` +
  `/co/#contacto`. Foto `pasteleria-cupcakes-01`. Tablas de ficha, 8 bloques y
  ABC vs Técnico Laboral; marco legal, altura, vender desde casa, mercado,
  fechas, sueldos; 8 FAQ, 52 fuentes; enlazada desde 14 notas.
- `blog/temperaturas-del-horno-guia-horneado/` — 3.920 palabras, es-AR, CTA
  `/ar/programas/abc-panadero.html` + `pastelero-internacional.html` +
  `/ar/#contacto`. Foto `panaderia-horno-industrial-01`. Tablas de escala
  (°C/°F/gas mark), pan, pastelería, hornos profesionales y errores; 8 FAQ, 62
  fuentes; enlazada desde 22 notas.

Ampliadas: `certificacion-academica-universitaria-uflo-igi` 524 → 2.382 (tabla
de tres documentos, Ley 24.521, extensión universitaria, UFLO según CONEAU,
Leyes 26.206/26.058, Registro de Graduados, apostilla, Ley 24.240; autoría
Christian Martinez y fecha 2026-08-24 mantenidas; FAQPage y Fuentes nuevas; 7
FAQ, 20 fuentes; CTA a ficha + `/certificados/` + `/ar/#contacto`) y
`curso-mozo-camarera-maitre-servicio-profesional` 448 → 2.932 (dos niveles con
fichas PY y AR, 5 estilos de servicio, protocolo, vinos, comanda, normas AR y
PY, maître según RAE y CCT 389/04, mesas por mozo, tabla de sueldos PY/AR,
demanda Sinafocal/INE/Senatur/FEHGRA, carrera; lang es-PY y autoría mantenidas;
FAQPage y Fuentes nuevas; 8 FAQ, 43 fuentes; CTA suma `/py/asuncion.html`).

Enlazado: párrafo contextual nuevo antes de la FAQ en 53 notas existentes
(incluidas las 6 con tráfico histórico: metodos-de-coccion, diferencias,
que-estudiar-chef, mise-en-place, brigada y cuanto-cuesta-AR, más salsas-madre
y cuanto-gana-panadero-AR). Desde las notas con tráfico se enlazaron además
notas sin tráfico del mismo cluster: como-controlar-fuego-temperatura-parrilla,
primer-segundo-ano-chef-internacional, abc-pastelero-curso-inicial-pasteleria,
catering-eventos, que-hace-chef-privado. `cuanto-gana-pizzero-argentina` no se
tocó (regla 11). Entrantes: horno 22, pastelero-BO 15, ABC pastelero CO 14,
certificación UFLO 22, mozo/maître 19. dateModified y modified_time
actualizados en las 55 notas tocadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 311
URLs y `lastmod` 2026-12-21 en el índice y en las 58 notas nuevas o tocadas;
XML validado). Banco de fotos: 13 sin usar (sin fotos de barista, bartender,
parrilla, mozo, chocolate ni café). Verificación: JSON-LD válido en las 58
notas tocadas, un h1, descriptions 158–164 caracteres en las 5 nuevas o
ampliadas, todos los enlaces e imágenes internos existen, sin hashes de raíz,
GA4+Clarity+blog_cta_click en las 5, render comprobado con Playwright (sin
errores de consola salvo los hosts de analítica bloqueados por la red de la
sesión; las 3 imágenes «rotas» del primer pase eran tarjetas lazy que cargan al
hacer scroll). Las fotos del banco ya vienen en 1200/800 jpg+webp.

### 2026-12-15 — Píxel de Meta con consentimiento en /trabaja/ (sesión interactiva)

Un solo archivo: `trabaja/index.html`. El píxel se carga únicamente si la
persona acepta el aviso (elección guardada 12 meses en `localStorage`,
clave `igi_consent_ads`; enlace «Preferencias de publicidad» en el pie).
`JobApplication` se envía solo con la confirmación del servidor (`ok` +
`id`), una vez por postulación, con país, puesto (lista cerrada), zona y
cantidad de filiales. GA4 (`postulacion`, `job_application`) y los UTM no
cambiaron; evento nuevo de GA4: `ads_consent`. Probado con la librería real
de Meta en local y en vivo (56 pruebas, 0 fallidas).

### 2026-12-14 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier, runReport sobre properties/392456474,
14/11 a 13/12/2026, limit 210 de 330 rutas; se ejecuta con
execute_zapier_write_action aunque sólo lee). Blog en el top 210:
metodos-de-coccion 635, salsas-madre 383, cuanto-gana-mozo-AR 231,
que-estudiar-chef 194, diferencias 184, cuanto-gana-chef-AR 177, cuanto-gana-
panadero-AR 176, cuanto-cuesta-AR 162, /blog/ 157, cortes 150, barista-AR 134,
mise-en-place 125, calcular-costo 114, pastelero-AR 110, fondos 99, cremas 93,
bartender-AR 90, brigada 85, laminadas 80, cuanto-cuesta-CO 78, emulsiones 73,
cuanto-dura-carrera-chef 70, alfajor 69, que-estudiar-pastelero 65, merengues
62, chef-CO 61, cuanto-cuesta-PY 60, bogota 55. Evento blog_cta_click: 60 en 30
días (whatsapp_click 3.348, generate_lead 399, postulacion 108). Fichas: /ar/
11.347, home 4.288, /py/ 1.361, chef-internacional AR 831, barista AR 513,
abc-chef AR 422→452, abc-pastelero y pastelero-int AR 379, /cl/ 307,
cocineritos AR 283, /co/ 281, bartender AR 279, maestro-pastelero AR 256, /bo/
216, /br/ 150; barista BO 54, barista CO 17, restrepo-bogota 115. Datos en el
scratchpad de la sesión (ga4_2026-12-14.txt), no en el repo.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya tiene
2.950 palabras (162 vistas), así que se ampliaron dos notas cortas con intención
y ficha con tráfico: `que-hace-bartender-profesional` (655 palabras, 22 vistas;
ficha Bartender AR 279) y `materias-chef-internacional` (639, 10 vistas; ficha
Chef Internacional AR 831, la más vista del sitio). País de la semana: Colombia
(7 fichas, 7 notas → 8), para rotar después de cinco semanas de Bolivia; la
consigna sigue diciendo "Colombia cero notas" y está desactualizada. Brasil sigue
en portugués con filiales "em breve": no se escribió nota BR. Chile y Uruguay
sin fichas: nada. La nota de intención es la hermana de `cuanto-dura-carrera-
chef` (70 vistas/30 días), que no tenía par para pastelería.

Investigación: los 3 agentes de búsqueda no pudieron abrir ninguna página
externa (hosts no permitidos por la red de la sesión); todos los datos se
tomaron de los extractos indexados de los buscadores, con doble fuente cuando
hubo, y se dijo en la nota de fuentes de cada una. Se descartaron: Glassdoor
(5 reportes), el conteo privado de cafeterías de Delectatech, el programa Toma
Café (terminado), la cifra "57 °C × 75 min" de pasteurización (no verificada) y
la prohibición de venta de huevos cascados del CAA (artículo no localizado).

Publicado (cuerpo real dentro de `<article class="prose">`; generador propio en
el scratchpad, misma estructura que las notas del 2026-12-07):
- `blog/cuanto-gana-barista-colombia/` — 4.235 palabras, es-CO (tz −05:00),
  CTA `/co/programas/barista.html` + `/co/restrepo-bogota.html` +
  `/co/#contacto`. Foto `chef-retrato-cocina-02` (NO hay foto de barista en el
  banco: las dos únicas ya se usaron; se eligió un retrato profesional y se
  avisó). Tablas de sueldos (8 filas), liquidación, factores y mercado del café;
  SMMLV 2026 con el capítulo judicial y la negociación 2027 sin cifra; 8 FAQ, 34
  fuentes; enlazada desde 10 notas.
- `blog/cuanto-dura-carrera-pastelero/` — 3.994 palabras, es-AR, CTA
  `/ar/programas/pastelero-internacional.html` + `abc-pastelero.html` +
  `/ar/#contacto`. Foto `pasteleria-tarta-alumna-01`. Tabla de 11 formaciones
  de pastelería AR/PY/BO/CO con enlace a cada ficha, factores, plazos del CCT
  272/96 (10 y 24 meses), escalas oct. 2026, CAP Pâtissier y BLS, mercado AR,
  salarios mínimos PY/BO/CO, trámites para emprender; 8 FAQ, 29 fuentes;
  enlazada desde 12 notas.
- `blog/huevos-tecnicas-de-coccion-temperaturas/` — 5.063 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `abc-chef.html` + `/ar/#contacto`.
  Foto `chef-cucharon-01` (tiene un bowl de huevos en cuadro). Tablas de
  coagulación (9 filas), inocuidad (7) y errores (8); técnicas hervido, poché,
  63 °C, sartén, horno; altura; CAA arts. 491–500; espumas y emulsiones;
  consumo CAPIA/ILH/Fenavi/ANA; 8 FAQ, 37 fuentes; enlazada desde 13 notas.

Ampliadas: `que-hace-bartender-profesional` 655 → 3.677 (jornada hora por hora,
técnicas con datos de Difford's e IBA, costos de barra, Leyes 24.788/27.714 y
art. 21 CAA, tabla "qué hace y qué no", convenio nivel 6/3 con escala jul–sep y
8,03 % oct., FEHGRA/CABA/50 Best Bars, carrera de ayudante a bar manager, fichas
AR/PY/CO; FAQPage y Fuentes nuevas; 7 FAQ, 21 fuentes; autoría Equipo Académico
mantenida, publicación 2026-08-24 mantenida) y `materias-chef-internacional` 639
→ 2.836 (tabla de ficha AR/PY, tabla de las 22 materias con qué se aprende en
cada una, secciones por área con enlaces a 20 guías técnicas, título y Ley
4995/2013, mercado PY con Sinafocal/INE/Senatur/SMN; FAQPage y Fuentes nuevas;
7 FAQ, 10 fuentes; CTA suma `/py/programas/pastelero.html` y `/py/#contacto`).

Enlazado: párrafo contextual nuevo antes de la FAQ en 39 notas existentes
(incluidas 5 de las 6 con tráfico histórico: metodos-de-coccion, diferencias,
que-estudiar-chef, mise-en-place, brigada y cuanto-cuesta-AR; cortes-de-verduras
sin encaje). Desde las notas con tráfico se enlazaron además notas sin tráfico:
`estudiar-pasteleria-para-emprender` (desde cuanto-cuesta-AR) y
`materias-chef-internacional` (ya estaba enlazada desde que-estudiar-chef).
Entrantes: barista CO 10, pastelero 12, huevos 13, bartender 9, materias 17.
dateModified y modified_time actualizados en las 44 notas tocadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 308
URLs y `lastmod` 2026-12-14 en el índice y en las 44 notas nuevas o tocadas;
XML validado). Banco de fotos: 16 sin usar (ya no hay fotos de barista,
bartender, parrilla, mozo ni chocolate). Verificación: JSON-LD válido en las 44
notas tocadas, un h1, descriptions 146–161 caracteres, todos los enlaces e imágenes internos existen, sin hashes
de raíz en las notas, GA4+Clarity+blog_cta_click en las 5 nuevas/ampliadas,
render comprobado con Playwright (sin errores de consola salvo los hosts de
analítica bloqueados por la red de la sesión). PIL y convert disponibles esta
vez, pero no hicieron falta: las fotos del banco ya vienen en 1200/800 jpg+webp.

### 2026-12-07 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier, runReport sobre properties/392456474,
07/11 a 06/12/2026, limit 210 de 381 rutas; se ejecuta con
execute_zapier_write_action aunque sólo lee). Blog en el top 210:
metodos-de-coccion 791, salsas-madre 325, que-estudiar-chef 196, cuanto-gana-
panadero-AR 193, diferencias 193, cuanto-gana-mozo-AR 178, fondos 155,
mise-en-place 152, cuanto-cuesta-AR 151, barista-AR 150, chef-AR 150, cortes
149, calcular-costo 123, pastelero-AR 120, bartender-AR 105, cremas 101,
brigada 90, masas-laminadas 87, emulsiones 73, merengues 72. Evento
blog_cta_click: 56 en 30 días (whatsapp_click 3.438, generate_lead 412).
Fichas: /ar/ 11.721, home 4.402, /py/ 1.536, /cl/ 335, /co/ 268, /bo/ 200,
/br/ 168, /uy/ 121; chef-internacional AR 819, barista AR 498, abc-chef AR 422,
pastelero-int AR 388, abc-pastelero AR 352, bartender AR 273; filiales AR:
Quilmes 222, La Plata 208, Mar del Plata 190, Bahía Blanca 178;
/py/programas/tecnologia-alimentos 110; /bo/programas/barista 40. Datos en el
scratchpad de la sesión (ga4_2026-12-07.txt), no en el repo.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya tiene
2.647 palabras (151 vistas/30 días), por eso se ampliaron dos notas cortas con
intención "qué se aprende / salida laboral" y ficha con tráfico:
`que-se-aprende-curso-bartender` (443 palabras; ficha Bartender AR 273 vistas) y
`salida-laboral-tecnico-tecnologia-alimentos-paraguay` (251; la ficha PY tiene
110 vistas). Colombia ya tiene 7 fichas y 7 notas (la consigna dice cero: está
desactualizada). Brasil sigue en portugués con filiales "em breve": no se
escribió nota BR. País de la semana: Bolivia (14 fichas, ahora 13 notas). La
nota de intención de búsqueda fue una guía local ("dónde estudiar") porque la
ficha /ar/la-plata.html es la 2.ª filial del sitio y no tenía nota. Chile y
Uruguay sin fichas: nada.

Investigación: los 5 agentes de búsqueda no pudieron abrir ninguna página
externa (hosts no permitidos por la red de la sesión); todos los datos se
tomaron de los extractos indexados de los buscadores, con doble fuente cuando
hubo. Se dijo en la nota de levadura respecto del texto del CAA. Se descartó
publicar precios de tortas en Bolivia y la cifra de 17.000 panaderías de FAIPA
por no poder verificarlas.

Publicado (cuerpo real dentro de `<article class="prose">`; generador propio en
el scratchpad, misma estructura que las notas del 2026-11-30):
- `blog/levadura-fresca-seca-instantanea-fermentacion-pan/` — 3.379 palabras,
  es-AR, CTA `/ar/programas/abc-panadero.html` + `pastelero-internacional.html`
  + `/ar/#contacto`. Foto `panaderia-bollos-clase-01`. Tablas de formatos,
  conversión, temperaturas y errores; 8 FAQ, 32 fuentes; enlazada desde 11 notas
  (harinas, masa madre, masas básicas, laminadas, panadería profesional, ABC
  Panadero, pizzero, cuanto-gana-panadero, diferencias, métodos de cocción,
  ciencia).
- `blog/donde-estudiar-gastronomia-la-plata/` — 2.691 palabras, es-AR, CTA
  `/ar/la-plata.html` + `/ar/programas/chef-internacional.html` +
  `/ar/#contacto`. Foto `alumnos-verduras-01`. Tabla de 16 programas con
  enlace a cada ficha, tabla CCT 389/04 (nivel 3 y 6, jul–sep y estimación
  desde oct.), filiales cercanas Quilmes/Berazategui/Florencio Varela; 8 FAQ,
  29 fuentes; enlazada desde 9 notas.
- `blog/diseno-de-tortas-bolivia-que-se-aprende/` — 3.221 palabras, es-BO
  (tz −04:00), CTA `/bo/programas/diseno-tortas.html` + `pastelero.html` +
  `/bo/#contacto`. Foto `pasteleria-torta-artistica-01`. Tablas de ficha,
  temario, coberturas y programas BO; sección de altura y de permisos
  (Senasag, SEDES); sin precios de tortas (no hay relevamientos públicos,
  dicho en la nota); 8 FAQ, 32 fuentes; enlazada desde 12 notas.

Ampliadas: `que-se-aprende-curso-bartender` 443 → 2.567 (tabla AR/PY, 4
materias, Difford's, IBA 102, 50 Best Bars 2026, normativa, CCT nivel 6,
mercado; FAQPage y Fuentes nuevas; CTA suma `/ar/#contacto`) y
`salida-laboral-tecnico-tecnologia-alimentos-paraguay` 251 → 2.943 (tabla de 8
ámbitos, cadenas exportadoras 2025–2026, empleo INE/MTESS, normativa con el
Decreto 7634/2017 aclarando que el director técnico exige título de grado,
certificaciones y mercados, Aspatal, SMN; autoría Victoria Barrios mantenida;
FAQPage y Fuentes nuevas; CTA `/py/#contacto` en lugar de `/py/`).

Enlazado: párrafo contextual nuevo antes de la FAQ en 36 notas existentes
(incluidas 5 de las 6 con tráfico histórico: diferencias, métodos de cocción,
mise en place, brigada, que-estudiar-chef, cuanto-cuesta-AR; cortes-de-verduras
sin encaje). Desde las notas con tráfico se enlazaron además notas sin tráfico:
`que-se-aprende-curso-bartender` (desde mise en place, brigada y cuanto-cuesta-
AR) y `salida-laboral-tecnico-tecnologia-alimentos-paraguay` (desde brigada).
Entrantes: levadura 11, La Plata 9, tortas BO 12, bartender 9 (+3), tecnología
PY 6 (+4). dateModified y modified_time actualizados en las 38 notas tocadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 305
URLs y `lastmod` 2026-12-07 en el índice y en las 41 notas nuevas o tocadas;
XML validado). Banco de fotos: 19 sin usar. Verificación: JSON-LD válido en las
155 notas, un h1, descriptions 154–162 caracteres, todos los enlaces e imágenes
internos existen, sin hashes de raíz en las notas, GA4+Clarity+blog_cta_click en
las 3 nuevas. Sin PIL/ImageMagick: las fotos del banco ya vienen en 1200/800
jpg+webp 16:9, sólo se copiaron.


### 2026-12-01 — CTA comerciales en cuanto-gana-pizzero-argentina (sesión interactiva)

Un solo archivo de página modificado: `blog/cuanto-gana-pizzero-argentina/index.html`
(base `406fac4`). Se agregó un CTA discreto después de «En pocas palabras»
(ABC Chef AR), se reemplazó el `cta-final` por uno con ABC Chef y ABC Panadero
(Argentina, prioridad visual) y Maestro Pizzero Profesional (Paraguay,
secundario e identificado), se quitó `nofollow` de los 2 enlaces internos de
Fuentes y se amplió la medición: `blog_cta_click` conserva `article`,
`cta_text`, `cta_url` y suma `article_slug`, `cta_position` (inicio/final),
`course_name`, `destination_country`, `destination_url`; evento nuevo
`blog_cta_view` (50 % visible durante 1 s, una vez por bloque). Sin cambios en
title, description, canonical, robots, OG, JSON-LD, h1, encabezados
informativos, tablas, FAQ, fuentes, fechas, sitemap, RSS ni índice.

### 2026-11-30 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier, runReport sobre properties/392456474,
31/10 a 29/11/2026, limit 210 de 379 rutas; la acción figura como "write" y se
ejecuta con execute_zapier_write_action, pero sólo lee). Blog en el top 210:
metodos-de-coccion 819, salsas-madre 333, cuanto-gana-panadero-AR 232,
diferencias 195, cuanto-cuesta-AR 177, que-estudiar-chef 174, mise-en-place 165,
cortes-de-verduras 164, fondos 157, cuanto-gana-chef-AR 150, barista-AR 149,
calcular-costo 137, pastelero-AR 115, bartender-AR 105, mozo-AR 104, cremas 92,
brigada 82, emulsiones 82, merengues 79, bogota 77. Evento blog_cta_click: 50 en
30 días (whatsapp_click 3.360, generate_lead 424). Fichas: /ar/ 11.565, home
4.072, /py/ 1.596, /cl/ 376, /co/ 251, /br/ 182, /bo/ 157; chef-internacional AR
814, barista AR 496, abc-chef AR 456, pastelero-int AR 400, abc-panadero AR 167;
/py/ciudad-del-este.html 82; /bo/programas/barista.html 28, pastelero BO 10.
Datos guardados en el scratchpad de la sesión (ga4_2026-11-30.txt), no en el repo.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya tiene
2.647 palabras (177 vistas/30 días) desde la ampliación del 2026-09-07, por eso
se ampliaron dos notas cortas con intención "qué se aprende / dónde estudiar" y
ficha con tráfico: `que-se-aprende-curso-barista` (389 palabras; la ficha de
Barista AR es la segunda más vista del sitio, 496) y
`donde-estudiar-gastronomia-ciudad-del-este` (429; la ficha de la filial tiene
82 vistas). Brasil sigue en portugués con filiales "em breve": no se escribió
nota BR. País de la semana: Bolivia (14 fichas, ahora 12 notas). Chile y
Uruguay sin fichas: nada.

Publicado (cuerpo real dentro de `<article class="prose">`, sin TOC, autor,
fuentes ni related; generador propio con BlogPosting + BreadcrumbList + FAQPage):
- `blog/pastelero-internacional-bolivia-que-se-aprende/` — 3.127 palabras,
  es-BO (tz −04:00), CTA `/bo/programas/pastelero.html` +
  `master-pasteleria.html` + `/bo/#contacto`. Foto `pasteleria-torta-armado-01`.
  Ficha BO (1 año, 5 h semanales, 9 materias, Profesional Pastelero, título
  privado + certificación universitaria, incluye uniforme/manuales/recetarios/
  materias primas, sede La Paz Av. Busch 1774); tabla de materias y de
  técnicas con enlaces a las 7 guías de pastelería; altura 3.600 m con Colorado
  State Extension; R.M. 350/2023 para distinguir del Técnico Superior; mercado:
  64 kg harina/hab y 80 % pan (El Deber, ene. 2025), Anapo 92.010 t vs 850.000
  (11 %), INE 197.931 t harina ene–ago 2026, pan de batalla Bs 0,80 (acuerdo
  26/10/2026) vs costo Bs 1,35 (10/09/2026), Emapa Bs 290–310 (25/11/2026),
  D.S. 5516 Bs 3.300, Infocal SCZ Bs 3.300–3.600, Paylab 2.566–5.165 marcado
  como privado, INE Bs 5.058/2.979, 97.555 negocios y 145.208 empleos; tabla
  comparativa de 5 programas BO; 8 FAQ, 19 fuentes.
- `blog/cuanto-gana-pizzero-argentina/` — 3.682 palabras, es-AR, CTA
  `/ar/programas/abc-chef.html` (materia Panes, pizzas y empanadas) +
  `abc-panadero.html` + `/ar/#contacto` (AR no tiene ficha de pizzero; la de PY
  `maestro-pizzero.html` se enlaza en el texto). Foto `pizza-artesanal-01`.
  Tres convenios: CCT 24/88 oct. 2026 (maestro $2.231.026, segundo/hornero
  $1.584.196, fábrica pre-pizza $1.738.284, piso $1.111.136, 45 categorías;
  asignación 8,14 % oct. según Federación de Pasteleros, dicho que no se sabe si
  está incluida); CCT 329/00 ($1.863.345 + $106.211 sept. vía Perfil, + $137.888
  oct. vía Cronista, $2.001.233 nov. vía escala Federación); CCT 389/04 (maestro
  pizzero nivel 6 $1.292.026/$1.337.186/$1.524.806, cortador nivel 3
  $1.099.139/$1.342.334, pizzerías con salón cat. C según Infoleg); CCT 139/90
  mencionado sin cifras. LCT 200/201, Ley 27.802, Decreto 731/2024, SMVM
  $398.800/$406.400; APYCE ~6.000 pizzerías (sin censo, dicho), Noche de la Pizza
  15/09/2026 >1.500 comercios, 4,2 kg/hab; Indeed (2 sueldos) y Glassdoor
  descartados explícitamente; ejemplo de recibo como cálculo propio; 8 FAQ, 24
  fuentes. asistentelaboralargentino, federacionpasteleros, cronista, rappi,
  argentina.gob.ar, magyp y la prensa .py/.bo no se pudieron abrir desde la
  sesión (hosts no permitidos): se usaron los resúmenes de búsqueda con cifras.
- `blog/tipos-de-harina-000-0000-diferencias/` — 3.311 palabras, es-AR, CTA
  `/ar/programas/abc-panadero.html` + `pastelero-internacional.html` +
  `/ar/#contacto`. Foto `panaderia-amasado-manos-01`. CAA art. 661 (0000
  15,0/0,492/56–62/550; 000 15,0/0,65 con tolerancia 3 %/57–63/520; 00
  14,7/0,678/58–65/500; tipos 0 y ½ 0 sin cifras por no poder verificarlas);
  cenizas 900–920 °C; protocolo SAA 059; proteína y W orientativos (Directo al
  Paladar); Ley 25.630 (30/2,2/6,3/1,3/13 mg/kg) y Decreto 597/2003; Ley 26.588
  y Sin TACC; molienda dic. 2025–sep. 2026 5.633.125 t (+2,8 %), 450.000 t
  exportadas, cosecha 27,9 Mt, FAIM informalidad 13,8 %; tablas de usos por
  preparación, de otras harinas, de enriquecimiento y de 8 errores; 8 FAQ, 19
  fuentes. Primera nota del blog que menciona "0000".

Ampliadas: `que-se-aprende-curso-barista` 389 → 2.691 (ficha AR, tabla de 8
temas, SCA 310-2021, Kantar 138 → 207 tazas, CABA 250–300 cafeterías de
especialidad, World's 100 Best 2026, CCT 389/04 nivel 3, comparación con Arte
Latte, 8 FAQ, FAQPage y Fuentes nuevas) y `donde-estudiar-gastronomia-ciudad-
del-este` 429 → 2.391 (Censo 2022 325.819 / Gran CDE 578.920, Black Friday nov.
2026 ~400.000 visitantes y +15 % ventas, Itaipú 330.078 1S2026, SNPP y talleres
municipales, tabla de 4 opciones y de 18 programas con duración y cursada, Ley
4995, Decreto 6225, INE, Sinafocal, Senatur; 8 FAQ; FAQPage y Fuentes nuevas; CTA
`/py/ciudad-del-este.html` + `/py/programas/chef.html` + `/py/#contacto` en lugar
de `/py/` y `/py/#catalogo`; autoría de Victoria Barrios mantenida).

Enlazado: párrafo contextual nuevo antes de la FAQ en 52 notas existentes (las 6
con tráfico histórico salvo cortes-de-verduras, que no tenía encaje; salsas-madre, fondos, serie de
sueldos AR/CO/PY/BO, cluster panadería/pastelería, cluster BO, cluster PY).
Entrantes nuevos: pizzero AR 17, harina 18, pastelero BO 23, curso barista +4
(ya tenía 6), Ciudad del Este +7 (ya tenía 4). Desde las notas con tráfico se
enlazaron además notas sin tráfico: `que-se-aprende-curso-parrillas-fuegos`,
`estudiar-pasteleria-para-emprender`, `que-hace-chef-privado`,
`primer-segundo-ano-chef-internacional`, `chef-costos-marketing-gestion-
gastronomica`, `curso-barista-tecnica-servicio-practica`, `bartender-
internacional-trabajar-barra`, `materiales-herramientas-estudiar-pasteleria`,
`que-se-aprende-pastelero-internacional`. dateModified y modified_time
actualizados en las 54 notas tocadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 302
URLs y `lastmod` 2026-11-30 en el índice y en las 57 notas tocadas; XML
validado). Banco de fotos: 21 sin usar (se marcaron también las 3 fotos usadas
el 2026-11-23 que habían quedado como SIN USAR). Verificación: JSON-LD válido, un
h1, descriptions 158–165 caracteres, todos los enlaces e imágenes internos
existen, sin hashes de raíz en las notas, GA4+Clarity+blog_cta_click en las 3
notas nuevas. Pendiente detectado: la cabecera de `blog/index.html` usa
`/#catalogo`, `/#filiales`, `/#contacto`, `/#certificados` y `/#wsp` (hashes de
raíz, preexistentes; no se tocaron). No hay PIL ni ImageMagick: las fotos del
banco ya vienen en 1200/800 jpg+webp 16:9, sólo se copiaron.

### 2026-11-23 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier, runReport sobre properties/392456474,
24/10 a 22/11/2026, limit 210 de 372 rutas; la acción figura como "write" y se
ejecuta con execute_zapier_write_action, pero sólo lee). Blog: 83 rutas /blog/
dentro del top 210 suman 5.396 vistas en 30 días. Top: metodos-de-coccion 852,
salsas-madre 324, cuanto-gana-panadero-AR 247, cortes-de-verduras 217,
diferencias 212, fondos 175, cuanto-cuesta-AR 167, que-estudiar-chef 167,
cuanto-gana-chef-AR 160, mise-en-place 154, pastelero-AR 138, calcular-costo
135, barista-AR 131, bogota 103, cremas 84, bartender-AR 83, brigada 82.
Evento blog_cta_click: 49 en 30 días (whatsapp_click 3.469, generate_lead 455).
Fichas: /ar/ 11.766, home 3.800, /py/ 1.572, /cl/ 414, /co/ 259, /br/ 210, /bo/
195; chef-internacional AR 822, barista AR 506, abc-chef AR 463, mozo-maitre AR
210; /co/programas/abc-chef 19; /py/san-lorenzo.html 100. Datos guardados en el
scratchpad de la sesión (ga4_blog_views_2026-11-23.tsv), no en el repo.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya tiene
2.647 palabras (167 vistas/30 días), por eso se ampliaron dos notas cortas con
intención "dónde/qué estudiar" y ficha con tráfico:
`donde-estudiar-gastronomia-san-lorenzo-paraguay` (516 palabras; la ficha de la
filial tiene 100 vistas) y `abc-chef-curso-corto-empezar-cocina` (464; la ficha
ABC Chef AR tiene 463 vistas). Brasil sigue en portugués: no se escribió nota
BR. País de la semana: Colombia (7 fichas, ahora 7 notas; BO quedó en 11/14).
Chile y Uruguay sin fichas: nada.

Publicado (cuerpo real dentro de `<article class="prose">`, sin TOC, autor,
fuentes ni related; FAQPage JSON-LD agregado al generador):
- `blog/abc-chef-colombia-que-se-aprende/` — 2.611 palabras, es-CO (tz −05:00),
  CTA `/co/programas/abc-chef.html` + `cocina-internacional.html` +
  `/co/#contacto`. Foto `clase-cortes-verduras-01`. Ficha CO (60 h, 3 h
  semanales, 3 materias, incluye uniforme/recetarios/materias primas, título
  privado); Decreto 1075/2015 art. 2.6.6.8 (educación informal <160 h, constancia
  de asistencia) y concepto del MEN; Decreto 4904/2009 (ETDH ≥160 h, certificado
  de aptitud ocupacional); SMMLV 2026 $1.750.905 + auxilio $249.095; Computrabajo
  Bogotá nov. 2026 $1.463.500–$3.200.000 (moda $1.750.905); DANE GEIH jun. 2026
  +289.000 e informalidad 55,1 %; Acoga 4.400 cierres a sept. 2026 y 6.500
  proyectados, 143.000 de 791.000 empleos 2025; Acodrés 80.000 establecimientos
  en Bogotá y costos 87→109 %; SENA 50.000 cupos; tabla ABC Chef vs Técnico
  Laboral (4 semestres, 9 h, plan por semestre); 8 FAQ, 14 fuentes.
- `blog/cuanto-gana-ayudante-de-cocina-argentina/` — 3.012 palabras, es-AR, CTA
  `/ar/programas/abc-chef.html` + `chef-internacional.html` + `/ar/#contacto`.
  Foto `brigada-cocina-retrato-01`. Distinta de la nota de chef AR (escala
  completa): se centra en peón (nivel 1), ayudante (nivel 3, junto con cafetero
  y gambucero según escalas CABA/El Calafate del Consejo CABA) y comis. CCT
  389/04 jul–sep 2026: nivel 1 $990.555 D / $1.013.346 C / $1.038.120 B; nivel 2
  $1.102.324 B; nivel 3 $1.099.139 D y $1.342.334 especial; nivel 6 $1.292.026 /
  $1.337.186 / $1.524.806; techo $1.970.475; sumas no rem. $68.000–$134.000;
  acta 24/07/2026 básicos congelados y base oct. +8,03 % (sin escala oct–dic
  publicada al 23/11, dicho en la nota); adicionales 32 % y ejemplo ilustrativo
  neto $1.279.216 (cálculo propio); LCT arts. 200/201; Ley 27.802 y Decreto
  731/2024 (propinas); SMVM $398.800 nov. y $406.400 dic.; Computrabajo/Indeed
  CABA $900.000–$1.200.000; cadenas $1.108.417 / $1.863.345; FEHGRA 650.000,
  Hotelga 67.000, SIPA 269.900; CAA art. 21 (carnet); 8 FAQ, 21 fuentes.
  estudiovilaplana.com.ar no se pudo abrir desde la sesión (host no permitido):
  las cifras se tomaron de iProfesional/Perfil y de las notas previas del repo
  que ya citan Vilaplana/Atril.
- `blog/gelatina-agar-pectina-gelificantes-pasteleria/` — 3.656 palabras, es-AR,
  CTA `/ar/programas/pastelero-internacional.html` + `abc-pastelero.html` +
  `/ar/#contacto`. Foto `postres-en-vaso-01`. Bloom (6,67 %, 10 °C, 17 h, 12,7
  mm, 4 mm) vía Wikipedia/USP <1081>/Gelita (fusión ≈ +5 °C); hojas Platinum
  235–265 Bloom 1,7 g y Gold 190–220 2 g vía JWU; polvo 230–250 vía Wikibooks;
  fórmula (200 ÷ Bloom) × g; dosis 8–24 g/L (Canal 26 7 g/500 ml, Directo al
  Paladar 10 g/500 ml, Hola 3 hojas/250 ml); frutas con proteasas vía Wikibooks;
  agar 32–42 °C / >85 °C (Wikipedia E406, RSC 38/85), hervir, 15–30 g/L
  (BCcampus) y 8 g/450 g (OCW EHU), gel fluido; pectina HM >60 % sólidos y pH
  <3,5 (UAB), LM calcio 20–65 % y pH 3,6–4,0, NH 0,5–1 % / 1,5–2 % (Töufood),
  Cargill; CAA cap. XVIII INS 406/440 sin número de artículo; tabla comparativa,
  tabla de usos, tabla de 9 errores; 8 FAQ, 18 fuentes. Se evitó citar una
  temperatura de cuajado de la gelatina y la Res. GMC 55/98 por no poder
  verificarlas.

Ampliadas: `donde-estudiar-gastronomia-san-lorenzo-paraguay` 516 → 2.506
(Censo 2022 225.395 y Central 1.883.927; UNA 54.569; Infonegocios 4.458
comercios, 53 %, Shopping 13 gastronómicos, locales vacíos ago. 2026; tabla de 4
opciones y tabla de 18 programas de la ficha con duración y cursada; SNPP La
Casita del Sol 80 h (IP 03/03 y 28/07/2026); Sinafocal 255; Ley 4995; Decreto
6225; Sinafocal 77,4 %, INE 1.063.284, Senatur 972.835; serie de sueldos PY; 8
FAQ; Fuentes nueva; CTA `/py/san-lorenzo.html` + `/py/programas/chef.html` +
`/py/#contacto` en lugar de `/py/` y `/py/#catalogo`; autoría de Victoria Barrios
y revisión de Walter López mantenidas; FAQPage agregado) y
`abc-chef-curso-corto-empezar-cocina` 464 → 2.431 (ficha AR 5 meses / 1 clase de
2 h, 57 filiales enumeradas, 3 materias con enlaces a 14 guías técnicas, tabla
de técnicas, UFLO como certificación complementaria coherente con la nota de
certificación, tabla comparativa con Chef Internacional y 6 cursos, CCT nivel 3
$1.099.139 y nivel 1 $990.555, FEHGRA/Hotelga/SIPA; 8 FAQ; Fuentes nueva; CTA a
fichas AR + `/ar/#contacto` en lugar de `/ar/`; FAQPage agregado).

Enlazado: párrafo contextual nuevo antes de la FAQ en 46 notas existentes (las 6
con tráfico histórico, salsas-madre y cortes-de-verduras, serie de sueldos
AR/CO/PY/BO, cluster pastelería, cluster PY). Entrantes: ABC Chef CO 11,
ayudante AR 21, gelificantes 18, San Lorenzo 8, ABC Chef AR 19. Desde las notas
con tráfico se enlazaron además notas sin tráfico: `curso-mozo-camarera-maitre-
servicio-profesional`, `que-se-aprende-curso-barista`,
`curso-barista-tecnica-servicio-practica`, `materiales-herramientas-estudiar-
pasteleria`, `abc-pastelero-curso-inicial-pasteleria`, `abc-tortas-curso-tortas-
clasicas`, `diseno-tortas-curso-decoracion`, `chef-internacional-es-para-vos`,
`pastelero-profesional-es-para-vos`, `especializaciones-gastronomicas-como-
elegir`, `cocina-sostenible-reducir-desperdicios`, `como-disenar-menu-rentable`,
`catering-eventos-planificar-producir-servir`, `materias-chef-internacional`,
`primer-segundo-ano-chef-internacional`, `como-es-clase-chef-internacional-igi`,
`como-es-clase-pasteleria-profesional-igi`, `que-estudiar-para-ser-chef-san-
lorenzo-paraguay`, `perfiles-gastronomicos-mas-demandados-paraguay`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 299
URLs, `lastmod` 2026-11-23 en las 51 notas tocadas y en `/blog/`). Verificación
automática sobre las 51 notas + índice: JSON-LD válido, un h1, meta descriptions
de 70–165 caracteres (3 acortadas), enlaces e imágenes internas existentes,
anclas del TOC resueltas, sin directivas filtradas, analítica presente, lang =
og:locale, CTA a ficha del país en las 5 notas nuevas/ampliadas, las 3 nuevas por
encima de 1.300 palabras con el conteo estricto, feed y sitemap parsean como
XML, héroes 1200×675 y 800×450 copiados del banco. Preexistente y no tocado:
`blog/index.html` usa hashes de raíz en su nav; CTAs de notas viejas sin ficha de
programa (por ejemplo `metodos-de-coccion-guia`). CNAME,
google7c95af54c2fa6355.html e index.html de raíz sin tocar. Banco de fotos:
quedan 24 sin usar (verificado por checksum contra los héroes de las notas).
Bloqueo de red: WebFetch no resuelve hosts fuera de la lista permitida
(Wikipedia, Directo al Paladar, Cargill, IP, Infonegocios, Vilaplana): las
cifras se tomaron de los extractos de búsqueda y de fuentes ya citadas en el
repo.

### 2026-11-16 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: CON ACCESO A GA4 (Zapier ya autorizado; acción runReport sobre
properties/392456474, 17/10 a 15/11/2026, limit 210; la acción figura como
"write" en Zapier y se ejecuta con execute_zapier_write_action, pero sólo lee).
Blog: 85 rutas /blog/ dentro del top 210 suman 5.351 vistas en 30 días (contra
~344 en el diagnóstico de septiembre). Top: metodos-de-coccion 891, salsas-madre
316, cortes-de-verduras 250, cuanto-gana-panadero-argentina 226, diferencias
202, mise-en-place 169, fondos 167, cuanto-cuesta-AR 164, cuanto-gana-chef-AR
151, que-estudiar-chef 148, calcular-costo-plato 140, barista-AR 139,
pastelero-AR 135, bogota 118, brigada 97. Evento blog_cta_click: 43 en 30 días
(whatsapp_click 3.471, generate_lead 448). Fichas: /ar/ 11.712, home 3.612,
/py/ 1.542, chef-internacional AR 868, abc-chef 500, barista AR 493;
/bo/programas/barista.html es la ficha BO más vista (41). Datos guardados en el
scratchpad de la sesión (ga4_blog_views.tsv), no en el repo.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya tiene
2.650 palabras (164 vistas/30 días), por eso se ampliaron las dos notas cortas
con intención y vistas: `salida-laboral-pasteleria-emprendimientos` (425
palabras, 18 vistas) y `donde-estudiar-gastronomia-paraguay` (1.055, primera
del backlog). Brasil sigue en portugués con las tres filiales "Unidade não
disponível": no se escribió nota BR. País de la semana: Bolivia (14 fichas,
ahora 11 notas). Chile y Uruguay sin fichas: nada.

Publicado (cuerpo real dentro de `<article class="prose">`, sin TOC, autor,
fuentes ni related):
- `blog/cuanto-gana-cocinero-bolivia/` — 3.200 palabras, es-BO (tz −04:00), CTA
  `/bo/programas/chef.html` + `tecnico-superior.html` + `/bo/#contacto`. Foto
  `chef-salteado-01`. D.S. 5516 Bs 3.300 (hora Bs 13,75 y extra Bs 27,50 como
  cálculo propio), INE dic. 2023 restaurantes Bs 2.979 / privado Bs 5.058 /
  remuneración Bs 7.609 (eju.tv, RTP), Cazvid jun. 2026 Bs 3.300–6.000 y
  ayudante 3.300–5.700 marcados como portal privado, Paylab 4.083 (n<20), LGT
  art. 55 horas extra 100 % y art. 50 tope 2 h, nocturno 25–50 %, bono de
  antigüedad art. 60 D.S. 21060 (5/11/18/26/34/42/50 %) sobre SMN, aguinaldo y
  D.S. 1802, ejemplo ilustrativo Bs 4.498, Viceministerio de Gastronomía
  97.555 negocios (12.409 formales) y 145.208 empleos, bloqueos 2026 (21.819 /
  1.103 / 92.984), Cámara Gastronómica La Paz 80.000, turismo 1,1 M, Gustu,
  INE oct. 2026 2,07/6,03/7,08 %, dólar Bs 11,81, tabla de 7 programas BO;
  8 FAQ, 24 fuentes. WageIndicator BO no publica cifra abierta para cocineros:
  se enlaza la ficha sin citar número.
- `blog/cuanto-gana-panadero-paraguay/` — 2.813 palabras, es-PY (tz −03:00),
  CTA `/py/programas/abc-panadero.html` + `/py/#contacto` + `/py/#filiales`.
  Foto `panaderia-bandeja-panes-01`. Res. MTESS 670/2026 (ABC Color
  10/07/2026): maestro panadero confitero ₲ 3.613.073 y jornal ₲ 138.964,
  ayudante ₲ 3.044.469; Decreto 6225 ₲ 3.044.000 / 117.077; tabla de netos y
  horas (IPS 9 %, ÷208 h, nocturna +30 %, extra +50/+100 %) como cálculo
  propio; Tusalario 2.920.316–6.409.069 y 3.306.515–8.914.577; art. 234 CT y
  jornada nocturna 20–06 de 7 h; ejemplo ilustrativo ₲ 4.155.048 bruto /
  3.781.094 neto; Agroalimentaria/CCR US$ 67 M, 43.000 t, 61 % Asunción;
  Infonegocios 80.000 familias y 90 % informal; La Nación trigo 1,2 M t y
  molienda 700.000 t; Sinafocal jul. 2026 (certificación de panadero entre las
  más pedidas), IP 77,4 % y 437 vacantes, INE 1.063.284; tabla de 6 programas
  PY y 6 filiales enlazadas; 8 FAQ, 19 fuentes. No se citó el precio de la
  harina de Última Hora por fecha dudosa del artículo.
- `blog/puntos-del-almibar-azucar-caramelo/` — 3.346 palabras, es-AR, CTA
  `/ar/programas/pastelero-internacional.html` + `abc-pastelero.html` +
  `/ar/#contacto`. Foto `pasteleria-soplete-01`. Tabla de 9 puntos con °C,
  concentración, prueba del agua fría y usos (Exploratorium, CooksInfo,
  LibreTexts, Joy of Baking, Wikipedia es, Directo al Paladar, Comesaña), CAA
  cap. X arts. 767 y 777 (ANMAT PDF 2023), ebullición y concentración,
  corrección por altura 2 °F/1.000 pies (Land O'Lakes), cristalización e
  interferentes (glucosa, crémor tártaro 0,15–0,25 % vía Wikipedia, Cook's
  Illustrated 10 min), caramelización 160 °C / fusión 183 °C / tope 185–190 °C
  (Duarte, Zenodo) y 170 °C (Lifeder), seco vs húmedo, Maillard, tabla de 7
  errores, seguridad, zafra 2025 (Vía País 17.055.349 t caña y 1.192.677 t
  azúcar; Cadena 3 Tucumán 17,6 M t; exportaciones 576.442 t US$ 292 M y
  campaña 605.000 t US$ 306 M vía La Gaceta); 8 FAQ, 17 fuentes.

Ampliadas: `salida-laboral-pasteleria-emprendimientos` 425 → 2.149 palabras
(tabla de 9 ámbitos con convenio y requisitos, FEHGRA 650.000, Hotelga 84.000 /
67.000 / 17.000, SIPA 269.900, FAIPA 17.000 + 10.000 y caída de facturas/tortas,
básicos CCT 389/04 jul–sep 2026 niveles 3/5/6 reutilizados de la nota de
sueldos, CCT 272/96, checklist de 5 puntos para emprender con RNE/RNPA, tabla
de 6 programas AR de pastelería; 8 FAQ; Fuentes nueva; CTA a fichas +
`/ar/#contacto`; related suma la nota de almíbar) y
`donde-estudiar-gastronomia-paraguay` 1.055 → 2.264 (tabla de 6 filiales con
ficha `/py/<ciudad>.html` y guía, tabla de 18 programas por área con duración
según las fichas, Ley 4995/2013 y tres tipos de título, SNPP 80 h y Sinafocal
190 h, Sinafocal 77,4 %, INE 1.063.284, Senatur 972.835 +33,5 %, serie de
sueldos PY enlazada; 8 FAQ; Fuentes nueva; CTA `/py/programas/chef.html` +
`/py/#contacto` + `/py/#filiales` en lugar de `/py/` y `/py/#catalogo`; se
mantuvo la autoría de Victoria Barrios / Walter López). Descriptions,
`dateModified` y "Actualizado" al día en ambas.

Enlazado: párrafo contextual nuevo antes de la FAQ en 42 notas existentes (las
6 con tráfico histórico más salsas-madre y cortes-de-verduras, que hoy son 2.ª
y 3.ª del blog; cluster BO; serie de sueldos AR/PY/CO; cluster panadería y PY;
cluster pastelería y ciencia). Entrantes: cocinero BO 18, panadero PY 16,
almíbar 16, salida-laboral-pastelería 11, dónde-estudiar-PY 16. Desde las notas
con tráfico se enlazaron además notas sin tráfico:
`abc-panadero-curso-panificacion-inicial`, `abc-tortas-curso-tortas-clasicas`,
`materias-chef-internacional`, `primer-segundo-ano-chef-internacional`,
`como-es-clase-chef-internacional-igi`, `que-se-aprende-curso-parrillas-fuegos`,
`como-controlar-fuego-temperatura-parrilla`,
`cortes-puntos-coccion-reposo-parrilla`, `abc-chef-curso-corto-empezar-cocina`,
`certificacion-academica-universitaria-uflo-igi`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 296
URLs, `lastmod` 2026-11-16 en las 47 notas tocadas y en `/blog/`). Verificación
automática sobre las 47 notas + índice: JSON-LD válido, un h1, meta
descriptions de 70–165 caracteres (4 acortadas en la pasada), enlaces e
imágenes internas existentes, anclas del TOC resueltas, sin directivas
filtradas, analítica y CTA a ficha del país presentes, lang = og:locale, las 3
nuevas por encima de 1.300 palabras con el conteo estricto (sin TOC, autor,
fuentes ni related), feed y sitemap parsean como XML, héroes 1200×675 y
800×450. Preexistente y no tocado: `blog/index.html` usa `/#catalogo`,
`/#contacto`, `/#filiales`, `/#wsp` y `/#certificados` en su nav (hashes de
raíz; corregir en una pasada aparte). CNAME, google7c95af54c2fa6355.html e
index.html de raíz sin tocar. Banco de fotos: quedan 27 sin usar
(`blog/_banco/index.md` al día); sigue sin haber fotos de bartender, barista,
parrilla ni mozo.

Red externa: WebFetch no resuelve hosts fuera de la lista permitida de la
sesión (wageindicator.org, tusalario.org, vouga.com.py, ine.gob.bo,
exploratorium.edu fallaron); las fuentes se verificaron por búsqueda web con
extractos textuales y reutilizando URLs ya citadas en notas hermanas.
PENDIENTE: pasada de verificación HEAD 200 sobre los enlaces externos de las 5
notas tocadas desde un entorno con red.

Pendiente: ampliar `quimica-culinaria-pasteleria-profesional` (502 palabras, 27
vistas), `pasteleria-clasica-superior-vanguardia` (376, 23),
`certificacion-academica-universitaria-uflo-igi` (502, 20),
`maestro-pizzero-masas-fermentacion-produccion` (408, 17) y el cluster parrilla
AR; BO `que-se-aprende-curso-barista-bolivia` (ficha BO más vista) cuando haya
foto de barista; técnica `gelatinas-y-estabilizantes-pasteleria`; corregir los
hashes de raíz del nav de `blog/index.html`; `llms.txt` sigue sin listar las
notas de sueldos; decidir contenido BR en portugués.

### 2026-11-09 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: SIN ACCESO A GA4 en esta corrida. Zapier sigue sin autorizar en la
sesión (requiere OAuth desde la configuración de conectores de claude.ai).
Supermetrics tiene GA4 (GAWA) autenticado pero la licencia 1808536 del equipo
no incluye la fuente (LICENSE_DATA_SOURCE_NOT_AVAILABLE al pedir
pagePath/screenPageViews y eventName/eventCount). Se siguió el orden del
backlog con los datos GA4 del 2026-10-19 como referencia. No se inventó
ninguna cifra de tráfico.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` ya
tiene 2.650 palabras (ampliada el 2026-09-07), por eso se ampliaron las dos
siguientes del orden del backlog. Brasil sigue en portugués con filiales "em
breve" y Colombia ya tiene 6 notas sobre 7 fichas: país de la semana, Bolivia
(14 fichas, ahora 10 notas). Chile y Uruguay sin fichas: no se escribió nada.

Publicado (cuerpo real dentro de `<article class="prose">`, sin TOC, autor,
fuentes ni related):
- `blog/cuanto-cuesta-estudiar-gastronomia-bolivia/` — 3.354 palabras, es-BO
  (tz −04:00), CTA `/bo/programas/tecnico-superior.html` + `chef.html` +
  `/bo/#contacto`. Foto `aula-clase-teorica-01`. Tabla de referencias con
  fuente (institutos públicos gratuitos, Manq'a, UPB Bs 850/2.900/15.350 +
  Bs 800–1.500 materiales, Salesiana "consultar", técnicos Bs 4.000–6.000 por
  semestre, universidades Bs 2.000–8.000), R.M. 350/2023 y R.M. 0882/2022,
  gastos ocultos, qué incluye la cuota según las fichas BO, tabla de 14
  programas, INE oct. 2026 (2,07 % mensual, 6,03 % acumulada, 7,08 % i.a.,
  micro +14,55 %), fin del cambio fijo 26/06/2026 y oficial Bs 11,81, D.S.
  5516 Bs 3.300, INE +3,58 % y 11,4 %, 1,1 M turistas, Gustu; 8 FAQ, 18
  fuentes. Sin valores de cuota de IGI.
- `blog/cuanto-gana-mozo-paraguay/` — 3.116 palabras, es-PY (tz −03:00), CTA
  `/py/programas/mozo-maitre.html` + `/py/#contacto` + `/py/#filiales`. Foto
  `catering-mesa-01` (el banco no tiene foto de mozo sin usar). Decreto 6225
  (₲ 3.044.000, jornal ₲ 117.077, hora ≈ ₲ 14.635, nocturna ≈ ₲ 19.025, neto
  ≈ ₲ 2.770.040), tabla WageIndicator camareros, propina voluntaria (ABC 2021,
  La Nación 2023/2024, Bancard POS 5–20 %, La Nación 04/05/2026), tabla de
  recargos (art. 234 CT, nocturno 30 %, aguinaldo, IPS), ejemplo de mes
  marcado como ilustrativo, Sinafocal 42,3 %, INE 1.063.284, Senatur 972.835 y
  80 %, escalera mozo → maître con la ficha, 6 filiales enlazadas; 8 FAQ, 20
  fuentes.
- `blog/arroces-y-risotto-tecnica/` — 3.890 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `abc-chef.html` + `/ar/#contacto`.
  Foto `chef-olla-cocina-02`. Amilosa/amilopectina, gelatinización 61,6–73,9 °C
  (Redalyc), carnaroli/vialone nano 20–24 % amilosa (UJAR 2017, Foods 2021),
  tabla de 11 tipos con CAA art. 649, producción AR 2025/26 (1.471.673 t,
  204.900 ha, Corrientes 48,5 %, Entre Ríos 30 %, 502.000 t exportadas),
  tabla de 4 métodos, risotto en 5 etapas con tiempos (Bonato 14 min, UJAR
  15,8/12,8), mantecatura como emulsión, tabla de errores, Bacillus cereus
  (MPI NZ, Torbay, IFAS/FDA 74 °C); 8 FAQ, 17 fuentes.

Ampliadas: `estudiar-gastronomia-sin-experiencia` 684 → 2.522 palabras (tabla
de 8 programas AR que empiezan desde cero con duración e inclusiones, qué se
aprende primero con enlaces a mise en place, cuchillos, cortes, métodos,
fondos, salsas y arroces, sección nueva "El primer trabajo" con CCT 389/04,
FEHGRA 650.000, Hotelga 67.000, SIPA 269.900; 8 FAQ; Fuentes nueva; CTA a
fichas reales en lugar de `/ar/#catalogo` y `/ar/#wsp`) y
`donde-estudiar-pasteleria-profesional-paraguay` 703 → 2.332 (tabla de los 5
programas de pastelería PY con planes de estudio, opciones gratuitas
SNPP/Sinafocal, Ley 4995/CONES, qué incluye la cuota por ficha, Sinafocal
pastelero 39,7 %, INE 1.063.284, SMN, 6 filiales enlazadas a `/py/<ciudad>.html`
y a sus guías; 8 FAQ; Fuentes nueva; CTA `/py/#contacto` en lugar de `/py/`; se
mantuvo la autoría de Victoria Barrios / Walter López). Descriptions y
`dateModified` actualizados en ambas.

Enlazado: párrafo contextual nuevo antes de la FAQ en 39 notas existentes (las
6 con tráfico histórico, cluster BO, serie de costos, cluster PY/salón, cluster
técnica AR, cluster estudiar AR y cluster pastelería). Entrantes: cuesta BO 13,
mozo PY 12, arroces 16, sin experiencia 18, pastelería PY 11. Desde las notas
con tráfico se enlazaron además notas sin tráfico:
`abc-pastelero-vs-maestro-vs-profesional`,
`curso-mozo-camarera-maitre-servicio-profesional`,
`emplatado-profesional-tecnicas-errores`, `materias-chef-internacional`,
`certificado-igi-certificacion-uflo-diferencias`,
`catering-eventos-planificar-producir-servir`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 293
URLs, `lastmod` 2026-11-09 en las 44 notas tocadas y en `/blog/`).
Verificación automática: JSON-LD válido, un h1, meta descriptions de 70–165
caracteres (3 acortadas en la pasada), enlaces e imágenes internas existentes,
sin hashes de raíz, sin directivas filtradas, analítica y CTA a ficha del país
presentes, las 3 nuevas por encima de 1.300 palabras, cada nueva enlazada desde
al menos 12 notas, feed y sitemap parsean como XML. CNAME,
google7c95af54c2fa6355.html e index.html de raíz sin tocar. Banco de fotos:
quedan 30 sin usar (`blog/_banco/index.md` al día); sigue sin haber fotos de
bartender, barista, parrilla ni mozo.

Red externa: WebFetch no se usó; las fuentes se verificaron por búsqueda web
con extractos textuales y reutilizando URLs ya citadas en notas hermanas.
PENDIENTE: pasada de verificación HEAD 200 sobre los enlaces externos de las 5
notas tocadas desde un entorno con red.

Pendiente: autorizar Zapier (o sumar GA4 a la licencia de Supermetrics) para
recuperar la medición; ampliar `donde-estudiar-gastronomia-paraguay` (982) y
las 4 notas cortas del cluster parrilla AR (485–537 palabras); BO
`cuanto-gana-cocinero-bolivia` sólo con fuente oficial; CO
`cuanto-gana-barista-colombia` cuando haya foto de barista; técnica
`gelatinas-y-estabilizantes-pasteleria`; `llms.txt` sigue sin listar las notas
de sueldos; decidir contenido BR en portugués.

### 2026-11-02 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: SIN ACCESO A GA4 en esta corrida. Zapier sigue sin autorizar en la
sesión (requiere OAuth desde la configuración de conectores de claude.ai).
Supermetrics muestra la propiedad 392456474 "IGI - GA4" conectada, pero la
licencia 1808536 del equipo no incluye la fuente (error
LICENSE_DATA_SOURCE_NOT_AVAILABLE al pedir pagePath/screenPageViews y
eventName/eventCount). Se siguió el orden del backlog con los datos GA4 del
2026-10-19 como referencia. No se inventó ninguna cifra de tráfico.

Red externa: WebFetch no resolvió hosts externos (dominios fuera de la lista
permitida de la sesión); las fuentes se verificaron por búsqueda web con
extractos textuales y reutilizando URLs ya citadas en notas hermanas.
PENDIENTE: pasada de verificación HEAD 200 sobre los enlaces externos de las 5
notas tocadas desde un entorno con red.

Nota sobre la consigna: `cuanto-cuesta-estudiar-gastronomia-argentina` tiene
2.650 palabras (ampliada el 2026-09-07), no 536; se eligieron las dos
siguientes del orden de ampliación. Brasil sigue en portugués con filiales
"em breve": no se escribió nota BR. País de la semana: Bolivia (14 fichas,
ahora 9 notas); la nota de intención fue de Colombia (7 fichas, ahora 6 notas).

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/que-se-aprende-curso-parrillas-bolivia/` — 3.555 palabras, es-BO (tz
  −04:00), CTA `/bo/programas/parrillas.html` + `/bo/#contacto`. Foto
  `cocina-flambeado-01` (el banco no tiene fotos de parrilla; se usó la llama
  del flambeado, afín a "Fuegos"). Ficha completa del taller (12 clases, 3 h),
  tabla de 10 bloques, Maillard 140–165 °C, 9 preparaciones estilo gaucho,
  altura (USDA), tabla USDA 63/71/74 °C, embutidos y pacumutu/churrasco/llajua,
  mercado (ANA 46/23/12 kg 2024, IBCE 337.846 t 2025, US$ 188,5 M a nov. 2025,
  INE 1.145.165 turistas, SMN Bs 3.300); 9 FAQ, 15 fuentes.
- `blog/cuanto-cuesta-estudiar-gastronomia-colombia/` — 3.614 palabras, es-CO
  (tz −05:00), CTA `/co/programas/cocina-internacional.html` + `/co/#contacto`.
  Foto `aula-alumnos-estudio-01`. Tabla de referencias (SENA $0; Javeriana Cali
  $12.733.000; La Sabana $21.541.000 publicado para 2027; ECCI $4,3–6,3 M; San
  Mateo $5.515.720; UNICH $7.983.360; Mariano Moreno/Gato Dumas "a consultar"),
  marco ETDH (Ley 1064/2006, Decreto 4904/2009, SIET), gastos ocultos con
  TransMilenio $3.550, qué incluye la cuota según las 7 fichas CO, tabla de 7
  programas, Icetex ETDH (2 SMMLV, 14,10 % EA, 30/70, cierre 25/09/2026),
  inflación DANE 6,29 % sept. 2026, plantilla, sueldos (SMMLV, Computrabajo,
  ofertas), DANE GEIH, Acoga 4.400 cierres, Publimetro +12,7 %; 8 FAQ, 25 fuentes.
- `blog/masas-laminadas-hojaldre-croissant/` — 3.748 palabras, es-AR, CTA
  `/ar/programas/abc-panadero.html` + `pastelero-internacional.html` +
  `/ar/#contacto`. Foto `panaderia-croissants-01`. Tres familias, ciencia
  (vapor/gluten/plasticidad, ICE), tabla de capas 3→729 (INRAE, Académie de
  Versailles, Meilleur du Chef), paso a paso, tabla de temperaturas (Scoolinary
  4–6 °C, King Arthur 400 °F), CAA art. 596 (manteca 82 %) y art. 155 tris
  (trans 2 %, Res. Conj. 16/2023), invertido/rápido, tabla de errores, dónde se
  aprende; 8 FAQ, 14 fuentes.

Ampliadas: `donde-estudiar-gastronomia-salta` 807 → 2.572 palabras (tabla de
los 16 programas de la sede con enlace a cada ficha AR, UPATecO Tecnicatura
Universitaria en Gastronomía e ISFD Rural 6012 de El Carril, qué incluye la
cuota, Min. de Turismo de Salta 651.184 viajeros ene–feb 2026 / $137.437 /
4,5 noches, Carnaval +40 mil, ocupación 40 % en junio, CAME invierno, Concurso
de la Empanada 2026, PatryTer, CCT 389/04; 8 FAQ, Fuentes nueva, 10 enlaces
internos nuevos) y `donde-estudiar-gastronomia-la-paz-bolivia` 768 → 2.719
(tabla de 14 programas con enlace a cada ficha BO, Técnico Superior y R.M.
350/2023, tres tipos de certificación, Manq'a, INE 1.145.165, Dockweiler
300.000 visitantes, bloqueos Bs 1.100 M, Gustu 38 en 2024, DP 5486, SMN Bs
3.300, altura USDA; 8 FAQ, Fuentes nueva; se mantuvo la autoría de Gustavo
Molinari). Descriptions y `dateModified` actualizados en ambas.

Enlazado: párrafo contextual nuevo antes de la FAQ en 30 notas existentes (las
6 con tráfico histórico, cluster parrilla/BO, cluster CO, cluster
pastelería/panadería y la guía AR). Entrantes: parrillas BO 12, cuesta CO 8,
hojaldre 12. Desde las notas con tráfico se enlazaron además notas sin
tráfico: `como-controlar-fuego-temperatura-parrilla`, `que-hace-chef-privado`,
`abc-panadero-curso-panificacion-inicial`,
`estudiar-chef-internacional-mientras-trabajas`, más las dos ampliadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 290
URLs, `lastmod` 2026-11-02 en las 35 notas tocadas y en `/blog/`).
Verificación automática: JSON-LD válido, un h1, meta descriptions de 70–165
caracteres, enlaces e imágenes internas existentes, sin hashes de raíz, sin
directivas filtradas, analítica y CTA presentes, las 3 nuevas por encima de
1.300 palabras, cada nueva enlazada desde al menos 8 notas. CNAME,
google7c95af54c2fa6355.html e index.html de raíz sin tocar. Banco de fotos:
quedan 33 sin usar (`blog/_banco/index.md` al día); sigue sin haber fotos de
bartender, barista ni parrilla.

Pendiente: autorizar Zapier (o sumar GA4 a la licencia de Supermetrics) para
recuperar la medición; verificar enlaces externos de las 5 notas tocadas;
ampliar `estudiar-gastronomia-sin-experiencia` (684) y
`donde-estudiar-pasteleria-profesional-paraguay` (703); las 4 notas cortas del
cluster parrilla AR (485–537 palabras) son candidatas a ampliar; BO
`cuanto-cuesta-estudiar-gastronomia-bolivia`; CO `cuanto-gana-barista-colombia`
cuando haya foto de barista; técnica `gelatinas-y-estabilizantes-pasteleria`;
`llms.txt` sigue sin listar las notas de sueldos; decidir contenido BR en
portugués; revisar la ficha de González Catán/Laferrere en `filiales/index.html`.

### 2026-10-26 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición: SIN ACCESO A GA4 en esta corrida. El conector Zapier no estaba
autorizado en la sesión (requiere OAuth desde la configuración de conectores de
claude.ai) y Supermetrics tiene GA4 conectado pero la licencia del equipo no
incluye esa fuente (error LICENSE_DATA_SOURCE_NOT_AVAILABLE, licencia 1808536).
Se siguió el orden del backlog y se usaron como referencia los datos GA4 de la
corrida del 2026-10-19. No se inventó ninguna cifra de tráfico.

Red externa: WebFetch y curl fallaron para todos los hosts (el proxy de la
sesión respondió 403 a cada CONNECT). Las fuentes se verificaron por búsqueda
web (extractos textuales devueltos por el buscador, con dominio acotado) y
reutilizando URLs ya citadas en notas hermanas. Se eliminaron de la nota de
Paraguay dos fuentes que no pudieron confirmarse (una página de UNVES con slug
incoherente y una estimación de un blog de 2023). PENDIENTE: pasada de
verificación de enlaces externos (HEAD 200) sobre las 5 notas tocadas desde
un entorno con red.

Nota sobre la consigna: sigue citando a `cuanto-cuesta-estudiar-gastronomia-
argentina` con 536 palabras; tiene 2.484 desde el 2026-09-07. Brasil (`br/`)
sigue en portugués con filiales "em breve": no se escribió nota BR. Se eligió
Colombia (7 fichas, ahora 5 notas) como país de la semana.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/cuanto-gana-pastelero-colombia/` — 4.079 palabras, es-CO (tz −05:00),
  CTA `/co/programas/tecnico-pastelero.html` + `/co/#contacto`. Foto
  `pasteleria-manga-torta-01`. SMMLV 2026 $1.750.905 + auxilio $249.095
  (Decretos 1469 y 1470 de 2025), neto y costo empleador (Auren), Computrabajo
  pastelero $1.513.910 / panadero $1.385.019, ofertas 2026 (auxiliar = mínimo;
  junior $1,5–2 M; chef repostero $3.643.400; chef de pastelería $5,5–6 M),
  recargos (nocturno 35 %, dominical 90 % desde 1/7/2026, jornada 42 h),
  mercado (20.000 panaderías, 22 kg pan/hab., CCB 400.000 empleos, DANE jun.
  2026, impuesto a ultraprocesados); tabla de puestos; 8 FAQ, 23 fuentes.
- `blog/cuanto-cuesta-estudiar-gastronomia-paraguay/` — 3.760 palabras, es-PY,
  CTA `/py/programas/chef.html` + `/py/#contacto`. Foto `alumnos-platos-grupo-01`.
  Enfoque de la nota hermana AR: qué determina el costo, tabla de referencias
  públicas (SNPP y Sinafocal gratuitos, Infonegocios carreras privadas), gastos
  ocultos, qué incluye la cuota en IGI (textual de las fichas PY), tabla de 18
  programas con duración y cursada, inflación BCP (2025 3,1 %; sept. 2026 1,7 %
  i.a.), plantilla para comparar, SMN ₲ 3.044.000 (Decreto 6225, Res. MTESS
  670), demanda (Agencia IP 77,4 %, INE 1.063.284 ocupados, Senatur 972.835);
  8 FAQ, 15 fuentes.
- `blog/merengues-frances-italiano-suizo/` — 5.722 palabras, es-AR, CTA
  `/ar/programas/pastelero-internacional.html` + `/ar/#contacto`. Foto
  `pasteleria-torta-decorada-01`. Ciencia de la espuma (UNLP, UAEH), tabla de
  los tres merengues, almíbar 115–121 °C (118 °C el más citado), baño María
  45–60 °C, puntos de batido (Iowa State, American Egg Board), por qué no
  monta, estabilizantes, seguridad del huevo (MSAL, Senasa, Res. Conj. 1/2021
  CAA), derivados, errores; 8 FAQ, 14 fuentes.

Ampliadas: `curso-cocina-o-carrera-chef` 959 → 3.745 palabras (4 tablas con
datos reales de 5 fichas AR, CCT 389/04 jul–sep 2026 vía Vilaplana e
iProfesional, FEHGRA 650.000 puestos, Hotelga 2026, SIPA 269.900 asalariados,
INDEC ETI/EOH, perfiles, itinerarios ABC Chef → Chef Internacional → Master,
8 FAQ, sección Fuentes nueva; 9 enlaces internos nuevos) y
`donde-estudiar-gastronomia-buenos-aires` 888 → 3.994 (tabla de 29 filiales por
zona enlazando cada `/ar/<ciudad>.html`, tabla de 16 programas, qué incluye la
cuota, GCBA 7.000 establecimientos / 75.000 empleos, Ente de Turismo 1,61 M
turistas ene–jul 2026, Michelin 2026, CCT 389/04; 8 FAQ, Fuentes nueva; 14
enlaces internos nuevos). Hallazgo del repo: `filiales/index.html` lista "IGI
González Catán, Simón Pérez 4874" apuntando a `/ar/laferrere.html`, que es
"IGI Laferrere, Av. Luro 5960": revisar.

Enlazado: párrafo contextual nuevo antes de la FAQ en 31 notas existentes (las
6 con tráfico histórico, cluster pastelería, cluster PY y cluster CO).
Entrantes: pastelero CO 9, cuesta PY 13, merengues 16. Desde las notas con
tráfico se enlazaron además notas sin tráfico: `pastelero-profesional-es-para-
vos`, `como-disenar-menu-rentable`, `cocina-sostenible-reducir-desperdicios`,
`quimica-culinaria-pasteleria-profesional`, `especializaciones-gastronomicas-
como-elegir`, `abc-chef-curso-corto-empezar-cocina`, `estudiar-gastronomia-
despues-30-40`, `como-tramitar-certificacion-universitaria-uflo-igi`, `como-es-
clase-pasteleria-profesional-igi`, `curso-mozo-camarera-maitre-servicio-
profesional`, más las dos ampliadas.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 287
URLs, `lastmod` 2026-10-26 en las 36 notas tocadas y en `/blog/`).
Verificación: JSON-LD válido, un h1, meta descriptions de 70–165 caracteres,
enlaces e imágenes internas existentes, sin hashes de raíz, sin directivas
filtradas, las 3 nuevas por encima de 1.300 palabras. Banco de fotos: quedan 36
sin usar (`blog/_banco/index.md` al día); sigue sin haber fotos de bartender,
barista ni parrilla.

Pendiente: autorizar Zapier (o sumar GA4 a la licencia de Supermetrics) para
recuperar la medición; verificar enlaces externos de las 5 notas tocadas;
ampliar `donde-estudiar-gastronomia-salta` (807) y `donde-estudiar-gastronomia-
la-paz-bolivia` (768); BO `que-se-aprende-curso-parrillas-bolivia` (sin foto de
parrilla); CO `cuanto-gana-barista-colombia` cuando haya foto de barista;
técnica `gelatinas-y-estabilizantes-pasteleria`; `llms.txt` sigue sin listar
las notas de sueldos; decidir contenido BR en portugués; revisar la ficha de
González Catán/Laferrere en `filiales/index.html`.

### 2026-10-19 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-09-19 a 2026-10-18, vistas de
página, 300 filas, se pidieron 210): `/ar/` 10.241, home 2.845, `/py/` 1.104,
`/cl/` 399, `/bo/` 216, `/co/` 215, `/br/` 187, `/uy/` 127. Blog:
`metodos-de-coccion-guia` 715, `brigada-cocina` 315, `cortes-de-verduras` 242,
`/blog/` 200, `salsas-madre-cocina-guia` 199, `diferencias-panaderia-pasteleria-
reposteria` 187, `cuanto-gana-barista-argentina` 148, `cuanto-cuesta-estudiar-
gastronomia-argentina` 147, `cuanto-gana-chef-argentina` 121, `cuanto-gana-
pastelero-argentina` 112, `alfajor-mas-grande-del-mundo` 111, `que-estudiar-para-
ser-chef-profesional` 111, `mise-en-place` 110, `donde-estudiar-gastronomia-bogota`
95, `cuanto-gana-bartender-argentina` 76, `fondos-de-cocina-guia` 74, `cuanto-
dura-carrera-chef` 68, `ciencia-cocina` 53, `como-calcular-costo-plato` 50,
`salida-laboral-gastronomia-trabajos` 38, `chocolateria` 34, `donde-estudiar-
gastronomia-argentina` 33, `que-estudiar-para-ser-pastelero` 32, `donde-estudiar-
gastronomia-cordoba` 31, `masa-madre` 31, `emplatado` 30, `que-hace-barista` 30,
`como-empezar-emprendimiento` 29, `cuanto-gana-chef-colombia` 29, `tecnico-
superior-gastronomia-bolivia` 28, `cuanto-gana-cocinero-paraguay` 27, `donde-
estudiar-gastronomia-mendoza` 27, `masas-basicas` 26, `conviene-estudiar` 21,
`cremas-base` 20, `ia-tecnologia` 20, `parrillero` 19, `manipulacion` 18,
`donde-estudiar-gastronomia-rosario` 17, `pasteleria-clasica-superior-vanguardia`
17, `tecnologia-de-alimentos-paraguay` 17, `cuchillos` 16, `que-se-estudia-
panaderia` 15, `quimica-culinaria` 15, `certificacion-academica-uflo` 14,
`maestro-pizzero` 14, `cuanto-gana-mozo-camarero-argentina` 11, `cuanto-gana-
pastelero-paraguay` 11, `curso-cocina-o-carrera-chef` 11, `donde-estudiar-
pasteleria-profesional-paraguay` 11, `materias-chef-internacional` 11,
`cocteleria-sin-alcohol` 10, `como-es-clase-chef` 9, `abc-pastelero-vs-maestro`
8, `cortes-puntos-parrilla` 8, `ciudad-del-este` 8, `seguridad-higiene-ninos` 8,
`tecnico-laboral-cocina-internacional-colombia` 8, `donde-estudiar-gastronomia-
salta` 7, `que-hace-bartender` 7, `que-hace-chef-privado` 7, `alfajor-gigante` 6,
`gastronomia-vs-tecnologia-alimentos` 6, `primer-segundo-ano` 6, `abc-panadero`
5, `abc-pastelero` 5, `chef-costos-marketing` 5, `curso-cocina-ninos` 5, `donde-
estudiar-gastronomia-paraguay` 5, `que-se-aprende-curso-barista` 5, `que-se-
aprende-curso-sushi-bolivia` 5, `salida-laboral-pasteleria` 5, `tecnico-laboral-
panaderia-pasteleria-colombia` 5; `cuanto-gana-panadero-argentina` y `cuanto-
gana-barista-paraguay` no aparecen entre las 210 filas. Eventos: `blog_cta_click`
46 (vs. 42), `whatsapp_click` 3.144, `generate_lead` 362, `postulacion` 111.
Fichas más vistas: `/ar/programas/chef-internacional.html` 665, `abc-chef` 470,
`barista` 398, `abc-pastelero` 354, `pastelero-internacional` 333, `mozo-maitre`
240, `bartender` 218, `maestro-pastelero` 217, `abc-panadero` 184, `catering` 162,
`cocineritos` 141, `master-gastronomia` 121; `/py/programas/barista.html` 66,
`tecnologia-alimentos` 65, `tecnico-superior` 58, `chef` 49, `abc-chef` 40,
`bartender` 36 (motivo de la nota de bartender PY), `parrillas` 27;
`/py/asuncion.html` 115 (motivo de ampliar la nota de Asunción), `/py/san-lorenzo`
65, `/py/luque` 49; `/bo/la-paz.html` 66, `/bo/programas/barista.html` 32,
`tecnico-superior` 15, `chef` 9, `pastelero` 8, `sushi` 5, `pastas-salsas` no
aparece; `/co/restrepo-bogota.html` 55, `/co/programas/cocina-internacional` 25;
`/br/foz-do-iguacu.html` 37, `/br/programas/catering.html` 31, `/br/osasco` 23.

Nota sobre la consigna: sigue citando a `cuanto-cuesta-estudiar-gastronomia-
argentina` con 536 palabras; ya tiene 2.484 y 147 vistas. Brasil (`br/`) sigue en
portugués con filiales "em breve": no se escribió nota de Brasil (pendiente de
decisión del equipo). Se eligió Bolivia (pastas y salsas) como nota de país.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/que-se-aprende-curso-pastas-salsas-bolivia/` — 3.417 palabras, es-BO
  (tz −04:00), CTA `/bo/programas/pastas-salsas.html` + `/bo/#contacto`. Foto
  `alumnos-amasado-grupo-01`. Temario de la ficha en tabla, proporción 1 huevo
  por 100 g (Directo al Paladar, Visit Tuscany), rellenos/sellado/terminado en
  sartén, sección de cocción a 3.600 m (USDA FSIS, Consumer: ~85 °C), INE 47 kg
  fideos+pan por persona (ANF), Anapo 850.000 t y US$ 79,3 M importados (92 %
  Argentina), Correo del Sur arancel cero, INE +3,58 % y 11,4 %, 1,1 M turistas,
  Gustu 50 Best, SMN Bs 3.300; sorrentinos (HCDN 7210-D-2022) y ñoquis del 29;
  8 FAQ, 17 fuentes.
- `blog/cuanto-gana-bartender-paraguay/` — 3.024 palabras, es-PY, CTA
  `/py/programas/bartender.html` + `/py/#contacto`. Foto `emplatado-salon-01`
  (NO hay foto de bartender sin usar en el banco: se usó la de salón de
  restaurante, la más afín; avisado en el reporte). SMN ₲ 3.044.000 / jornal ₲
  117.077 (Decreto 6225, Res. 670), nocturno 30 % (≈ ₲ 3.957.000), art. 234 CT
  50/100 %, IPS 9 %/16,5 %, INE ₲ 3,2 M, Tusalario ₲ 2.935.935–15.642.566,
  Sinafocal jul. 2026 (Última Hora), Agencia IP 77,4 %/437 vacantes, ABC
  1.063.284 ocupados, propinas voluntarias (ABC 2021, La Nación 2023) y propina
  en el POS de Bancard 5–20 % (ABC 29/04/2026), Senatur 972.835 1S2026 (+33,5 %),
  Visit Paraguay, IWSR, World Class Paraguay; tabla de puestos; 7 FAQ, 16 fuentes.
- `blog/emulsiones-en-cocina-guia/` — 3.509 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `/ar/#contacto`. Foto
  `emplatado-aceite-01`. Definición (Ciencia Hoy), gotas/emulsionante/viscosidad
  (Alimentos Argentinos, UAEH lecitina), tabla de 7 emulsiones, mayonesa y CAA
  art. 1280 (≥5 % huevo / 2,5 % yema), alioli, holandesa 40–70 °C (Consumer) y
  LCB 50–55 / 45–50 °C, beurre blanc con manteca fría (Cook's Illustrated),
  vinagreta 3:1, por qué se corta y cómo recuperar, seguridad del huevo
  (Comunidad de Madrid, art. 513 bis CAA), emulsiones ocultas; 8 FAQ, 11 fuentes.

Ampliadas: `donde-estudiar-gastronomia-bolivia` 789 → 2.281 palabras (R.M.
350/2023 y niveles técnicos, datos de IGI La Paz, tabla de los 14 programas con
duración y cursada, qué incluye la cuota, SMN Bs 3.300, INE +3,58 % / 11,4 %,
1,1 M turistas e IBCE 2,6 M movimientos, Gustu, altura y trigo importado; 7
FAQ; sección Fuentes nueva con 11 fuentes; meta description nueva) y
`donde-estudiar-gastronomia-asuncion` 649 → 2.121 (dirección, WhatsApp,
teléfono, mail y horarios de la filial, tabla de los 18 programas con duración
y cursada, Ley 4995/2013 y MEC, qué incluye la cuota, SMN, Sinafocal, Agencia IP,
ABC, Senatur 1S2026, Forbes 60 % café en Asunción, filiales del área
metropolitana; 8 FAQ; Fuentes nueva con 9 fuentes; autoría Victoria Barrios
conservada).

Enlazado: párrafo contextual nuevo antes de la FAQ en 26 notas (las 6 con
tráfico histórico, cluster cocina/salsas, cluster bartender/PY y cluster BO).
Entrantes: pastas BO 9, bartender PY 13, emulsiones 11. Desde las notas con
tráfico se enlazaron además notas sin tráfico: `como-controlar-fuego-temperatura-
parrilla`, `que-hace-chef-privado`, `abc-panadero-curso-panificacion-inicial`,
`diseno-tortas-curso-decoracion`, `chef-internacional-es-para-vos`, `estudiar-
gastronomia-sin-experiencia`, `certificado-igi-certificacion-uflo-diferencias`,
`estudiar-gastronomia-despues-30-40`, `que-se-aprende-curso-barista`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 284
URLs únicas, `lastmod` 2026-10-19 en las 28 notas tocadas y en `/blog/`).
Verificación: JSON-LD válido, un h1, meta descriptions de 153–165 caracteres
(se recortaron 5 que habían quedado en 170–194), enlaces e imágenes
existentes, sin hashes de raíz en las notas, sin directivas filtradas.
Banco de fotos: quedan 39 sin usar; ya no hay fotos de bartender ni de barista
sin usar (`blog/_banco/index.md` al día).

Hallazgos: no existe cifra oficial ni relevamiento específico de sueldo de
bartender en Paraguay (Tusalario es estimación privada); no se encontró dato
de consumo de fideos por sí solo en Bolivia (el INE lo agrupa con pan); la
temperatura de ebullición en La Paz se citó como rango (~85–88 °C) porque las
fuentes difieren. `blog/index.html` conserva enlaces `/#contacto` de raíz
(preexistente, no se tocó).

Pendiente: ampliar `curso-cocina-o-carrera-chef` (959), `donde-estudiar-
gastronomia-salta` (807) y `donde-estudiar-gastronomia-la-paz-bolivia` (768);
BO `que-se-aprende-curso-parrillas-bolivia`; técnica `merengues-frances-
italiano-suizo`; `llms.txt` sigue sin listar las notas de sueldos; decidir si se
hace contenido BR en portugués; conseguir fotos de bartender y barista para el
banco.

### 2026-10-12 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-09-12 a 2026-10-11, vistas de
página, 304 filas, se pidieron 210): `/ar/` 10.097, home 2.918, `/py/` 1.117,
`/cl/` 345, `/co/` 205, `/bo/` 196, `/br/` 194, `/uy/` 119. Blog:
`metodos-de-coccion-guia` 639, `brigada-cocina` 313, `cortes-de-verduras` 232,
`/blog/` 198, `alfajor-mas-grande-del-mundo` 174, `cuanto-gana-barista-argentina`
147, `salsas-madre-cocina-guia` 135, `cuanto-cuesta-estudiar-gastronomia-
argentina` 131, `diferencias-panaderia-pasteleria-reposteria` 129, `cuanto-gana-
pastelero-argentina` 99, `que-estudiar-para-ser-chef-profesional` 96, `cuanto-
gana-chef-argentina` 88, `donde-estudiar-gastronomia-bogota` 83, `mise-en-place`
79, `cuanto-gana-bartender-argentina` 71, `cuanto-dura-carrera-chef` 70,
`fondos-de-cocina-guia` 57, `ciencia-cocina` 49, `como-calcular-costo-plato` 48,
`donde-estudiar-gastronomia-cordoba` 32, `donde-estudiar-gastronomia-argentina`
31, `salida-laboral-gastronomia-trabajos` 29, `como-empezar-emprendimiento` 28,
`donde-estudiar-gastronomia-mendoza` 27, `que-estudiar-para-ser-pastelero` 26,
`cuanto-gana-cocinero-paraguay` 25, `masa-madre` 22, `que-hace-barista` 22,
`ia-tecnologia` 21, `tecnico-superior-gastronomia-bolivia` 21, `chocolateria`
19, `cuanto-gana-chef-colombia` 19, `que-es-tecnologia-de-alimentos-paraguay`
19, `masas-basicas` 17, `donde-estudiar-gastronomia-rosario` 15, `cuanto-gana-
panadero-argentina` y `que-se-aprende-curso-sushi-bolivia` (publicadas el
05/10) no aparecen todavía; `cuchillos` 10. Eventos: `blog_cta_click` 42
(igual que la semana anterior), `whatsapp_click` 3.083, `generate_lead` 355,
`postulacion` 139. Fichas más vistas: `/ar/programas/chef-internacional.html`
622, `abc-chef` 433, `barista` 397, `abc-pastelero` 358, `pastelero-internacional`
331, `maestro-pastelero` 243, `mozo-maitre` 232, `bartender` 219, `abc-panadero`
188; `/py/programas/barista.html` 59 (la ficha PY más vista: motivo de la nota
de barista PY), `tecnologia-alimentos` 52, `chef` 49, `tecnico-superior` 47;
`/co/programas/cocina-internacional.html` 27, `tecnico-pastelero` 9;
`/bo/programas/barista.html` 29, `tecnico-superior` 20, `chef` 12, `sushi` 5.

Nota sobre la consigna: el diagnóstico de la rutina sigue citando a
`cuanto-cuesta-estudiar-gastronomia-argentina` con 536 palabras y 19 vistas;
ya fue ampliada el 2026-09-07 (hoy 2.428 palabras y 131 vistas). Se eligieron
otras dos notas cortas para ampliar.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/tecnico-laboral-panaderia-pasteleria-colombia-que-es/` — 3.003
  palabras, es-CO (tz −05:00), CTA `/co/programas/tecnico-pastelero.html` +
  `/co/#contacto`. Foto `pasteleria-tortas-clase-01`. Marco ETDH (Ley 1064,
  Decreto 4904: 600 h, 50 % práctica, noveno grado; Decreto 1075), ficha (4
  semestres, 9 h, plan por semestre, sedes Chapinero/Restrepo/Chía), SMMLV
  2026 $1.750.905 + $249.095, Computrabajo pastelero $1.513.910 / panadero
  $1.385.019, ofertas Elempleo $1,5–2,5 M (feb. 2026), Adepan 22 kg/hab y
  400.000 empleos, Levapan 20.000 panaderías, $4,75 billones, Andi −9,7 %,
  impuesto ultraprocesados 20 % (pan exento, pastelería gravada), DANE +289.000,
  convocatoria Bogotá 250 vacantes; 8 FAQ, 15 fuentes.
- `blog/cuanto-gana-barista-paraguay/` — 3.028 palabras, es-PY, CTA
  `/py/programas/barista.html` + `/py/#contacto`. Foto `barista-taza-cafe-01`.
  No existe sueldo oficial por puesto (se dice explícitamente): SMN ₲ 3.044.000
  / jornal ₲ 117.077 (Decreto 6225/2026, Res. MTESS 670/2026), nocturno ₲
  3.957.200, recargos 30/50/100 %, IPS 9 % + 16,5 %, INE ingreso promedio ₲ 3,2
  M (3T2025), MTESS feb. 2026 (77,4 % intención de contratar, 437 vacantes),
  INE 1.063.284 ocupados, importaciones de café +71,8 % en 2025 (1.400 t, US$
  13 M; La Tribuna y ABC oct. 2026), CCR US$ 34 M, Forbes 60 % Asunción, Café
  Martínez 19 tiendas (2025), Kaffe'i top 100 Sudamérica 2025, Senatur
  2.252.532 visitantes; 7 FAQ, 19 fuentes.
- `blog/cremas-base-pasteleria-guia/` — 3.097 palabras, es-AR, CTA
  `/ar/programas/pastelero-internacional.html` + `/ar/#contacto`. Foto
  `pasteleria-batido-crema-01`. Cinco cremas (pastelera, inglesa, chantilly,
  ganache, de manteca) con tabla de agentes espesantes, gelatinización del
  almidón (52–64 / 62–74 °C), inglesa 82–85 °C, FDA 68 °C/17 s y enfriado
  57→21 °C, crema para batir >35 % (Res. Conj. 3/2022, art. 585 bis CAA),
  proporciones de ganache 1:2/1:1/2:1, derivadas (mousseline, diplomata,
  chiboust, frangipane, bavaroise), errores; 7 FAQ, 10 fuentes.

Ampliadas: `masa-madre-tendencia-panaderia` 954 → 2.553 palabras (ciencia del
fermento: F. sanfranciscensis, 22–24 °C, pH 3,5–4, relación acético/láctico
4:1 a 4 °C y 1:1 a 10 °C, FOS −76 a −97 % según Foods 2021, sin afirmaciones
médicas; proceso en 7 pasos; Argentina: 55 % sabor, Sudamérica +118 % dulces,
La Nación, concurso de Pan Danés abr. 2026, Mordor USD 51.690 M; 4 FAQ y 8
fuentes nuevas; meta description nueva) y `donde-estudiar-gastronomia-rosario`
894 → 2.126 (datos de contacto y horarios de la filial, tabla de los 16
programas con duración y cursada tomada de `ar/rosario.html`, mercado: AEHGAR
1.748 locales 2022, ETuR 1S2026 1.910.860 visitantes / 54 % ocupación /
$137.180 M, 2025 +2,4 M, Juegos Suramericanos; escala UTHGRA jul–sep 2026 por
nivel; 4 FAQ; sección Fuentes nueva con 8 fuentes; TOC actualizado).

Enlazado: párrafo contextual nuevo antes de la FAQ en 20 notas (las 6 con
tráfico histórico más cortes, salsas madre y barista AR incluidas).
Entrantes: CO pastelería 10, barista PY 8, cremas 9. Desde las notas con
tráfico se enlazaron además notas sin tráfico: `cocina-sostenible-reducir-
desperdicios`, `estudiar-chef-internacional-mientras-trabajas`, `curso-mozo-
camarera-maitre-servicio-profesional`, `catering-eventos-planificar-producir-
servir`, `materiales-herramientas-estudiar-pasteleria`, `materias-chef-
internacional`, `como-es-clase-chef-internacional-igi`, `certificacion-
universitaria-cursos-cortos-igi`, `curso-barista-tecnica-servicio-practica`,
`barista-vs-arte-latte-diferencias`, `estudiar-pasteleria-para-emprender`,
`que-se-aprende-pastelero-internacional`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 281
URLs únicas, `lastmod` 2026-10-12 en las 22 notas tocadas y en `/blog/`).
Verificación: JSON-LD válido, un h1, meta descriptions de 156–163 caracteres,
enlaces e imágenes existentes, sin hashes de raíz, sin directivas filtradas.
Banco de fotos: quedan 42 sin usar (`blog/_banco/index.md` al día).

Hallazgos: computrabajo.com (PY y CO), tusalario.org, wageindicator.org y
latribuna.com.py están bloqueados por el proxy; se usaron los resúmenes de
búsqueda con cifras citadas y se enlazó la fuente original. El acuerdo UTHGRA
de octubre 2026 todavía no estaba publicado al 12/10: se citó la escala
jul–sep 2026 y la reapertura. `br/` sigue en portugués con filiales "em
breve" (Foz do Iguaçu 35 vistas, Osasco 23): no se escribió nota de Brasil.
No hay PIL ni ImageMagick: las fotos del banco ya vienen en 1200/800 jpg+webp.

Pendiente: ampliar `donde-estudiar-gastronomia-bolivia` (789 palabras) y
`curso-cocina-o-carrera-chef` (959); BO `que-se-aprende-curso-pastas-salsas-
bolivia`; técnica `merengues-frances-italiano-suizo`; serie PY
`cuanto-gana-bartender-paraguay`; `llms.txt` sigue sin listar las notas de
sueldos; decidir si se hace contenido BR en portugués.

### 2026-10-05 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-09-05 a 2026-10-04, vistas de
página, 299 filas): `/ar/` 10.166, home 3.867, `/py/` 1.184, `/cl/` 307,
`/co/` 224, `/bo/` 195, `/br/` 191, `/uy/` 125. Blog: `metodos-de-coccion-guia`
499, `alfajor-mas-grande-del-mundo` 244, `cortes-de-verduras` 217, `/blog/`
191, `cuanto-gana-barista-argentina` 115, `cuanto-cuesta-estudiar-gastronomia-
argentina` 95, `cuanto-gana-pastelero-argentina` 95, `brigada-cocina` 94,
`diferencias-panaderia-pasteleria-reposteria` 91, `salsas-madre-cocina-guia`
89, `que-estudiar-para-ser-chef-profesional` 74, `donde-estudiar-gastronomia-
bogota` 72, `mise-en-place` 65, `cuanto-gana-chef-argentina` 63, `cuanto-gana-
bartender-argentina` 55, `cuanto-dura-carrera-chef` 53, `como-calcular-costo-
plato` 51, `ciencia-cocina` 46, `donde-estudiar-gastronomia-argentina` 31,
`cuanto-gana-cocinero-paraguay` 27, `donde-estudiar-gastronomia-cordoba` 24,
`masa-madre` 24, `donde-estudiar-gastronomia-mendoza` 21, `ia-tecnologia-
gastronomia` 20, `tecnico-superior-gastronomia-bolivia-que-es` 18, `que-es-
tecnologia-de-alimentos-paraguay` 17, `que-estudiar-para-ser-pastelero-
profesional` 17, `que-hace-barista-profesional` 16, `fondos-de-cocina-guia` 14,
`salida-laboral-gastronomia-trabajos` 14, `masas-basicas-pasteleria-guia` 10,
`cuanto-gana-mozo-camarero-argentina` 9, `conviene-estudiar-gastronomia` 9,
`cuanto-gana-chef-colombia` 7, `tecnico-laboral-cocina-internacional-colombia`
no aparece entre las 210 filas pedidas. Eventos: `blog_cta_click` 42 (vs. 56 la
semana anterior), `whatsapp_click` 3.140, `generate_lead` 345, `postulacion`
215. Fichas más vistas: `/ar/programas/chef-internacional.html` 515,
`abc-chef.html` 374, `barista.html` 359, `abc-pastelero.html` 306,
`pastelero-internacional.html` 277, `maestro-pastelero.html` 218,
`mozo-maitre.html` 190, `bartender.html` 182, `abc-panadero.html` 175 (motivo
de la nota de panadero); `/bo/programas/barista.html` 21, `tecnico-superior`
15, `parrillas` 7, `chef` 6 (`sushi` no aparece entre las 210 filas);
`/br/foz-do-iguacu.html` 44, `/br/osasco.html` 24.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/cuanto-gana-panadero-argentina/` — 2.762 palabras, es-AR, CTA
  `/ar/programas/abc-panadero.html` + `/ar/#contacto`. Foto
  `panaderia-horno-facturas-01`. CCT 478/06 FAUPPA–FAIPA con categorías del
  texto del convenio (OIT/Cinterfor), escala junio 2026 vía Perfil (maestro
  $1.285.276, medio oficial $1.265.873, ayudante $1.263.326, dependiente
  $1.261.541, peón $1.260.130; 2,80 % no rem. + $20.000), enero 2026 UPPARNYN
  (maestro $1.134.268), otros convenios locales (231/94, 269/95), jornada
  nocturna LCT, FAIPA (17.000 panaderías, 10.000 despachos, 2.000 cierres,
  16.000 puestos, 75 kg/hab), 7 FAQ, 10 fuentes.
- `blog/que-se-aprende-curso-sushi-bolivia/` — 2.520 palabras, es-BO
  (tz −04:00), CTA `/bo/programas/sushi.html` + `/bo/#contacto`. Foto
  `emplatado-fine-dining-01` (no hay foto de sushi en el banco). Temario de
  la ficha por bloques, técnica de arroz/corte/enrollado, seguridad con
  pescado crudo (FDA Food Code §3-402.11, Reg. CE 853/2004), trucha del
  Titicaca (planta Tiquina Bs 75,4 M / 488 t; 153 jaulas), SIN vía ABI
  (US$ 312 M 1S2023, La Paz 96 M), INE (alojamiento y comidas +3,58 % 2025;
  11,4 % de ocupados urbanos ≈ 557.000), delivery Statista US$ 11,14 M, SMN
  2026 Bs 3.300 (D.S. 5516), IGI La Paz Av. Busch 1774, 7 FAQ, 12 fuentes.
- `blog/cuchillos-de-cocina-tipos-afilado/` — 2.848 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `/ar/#contacto`. Foto
  `clase-tecnicas-corte-01`. Tabla de 10 cuchillos, acero alemán (54–57 HRC,
  20°) vs japonés (60–61 HRC, 12–15°), agarre de pinza y garra, afilado con
  piedra (1000 trabajo, 3000–6000 pulido), chaira alinea no afila, tablas
  HACCP por color, errores, 7 FAQ, 8 fuentes.

Ampliadas: `que-hace-barista-profesional` 506 → 2.440 palabras (jornada hora
por hora, tabla de parámetros SCA del espresso, agua 75–250 mg/L, microespuma
60–65 °C, filtrados y catación, mantenimiento, mercado: Hotelga 300
cafeterías CABA, PedidosYa +33 %/+12 %/1.400 cafeterías al 01/10/2026, CAC 138
→ 208 tazas, World's 100 Best 2026; 7 FAQ, 8 fuentes; meta description
nueva); `conviene-estudiar-gastronomia` 705 → 1.832 (tabla del mercado:
FEHGRA 84.000 establecimientos, SIPA 269.900 empleos a mayo 2026 −1,4 %,
INDEC ETI agosto 2026 262,4 mil +19,7 % y 3.797.000 ene–ago, cafeterías,
FAIPA; tabla de 6 programas AR con duraciones reales de las fichas: Chef 2
años lectivos, Pastelero 1 año, ABC Chef 5 meses, Barista 3, Bartender 6,
Master 1 año; lista de decisión con dos columnas; 7 FAQ; 6 fuentes; se
corrigió el CTA `/ar/#wsp` por `/ar/programas/chef-internacional.html` +
`/ar/#contacto`).

Enlazado: párrafo contextual nuevo antes de la FAQ en 18 notas (las 6 con
tráfico incluidas). Entrantes: panadero AR 10, sushi BO 8, cuchillos 9,
barista 8, conviene 9. Desde las notas con tráfico se enlazaron además notas
sin tráfico: `chef-costos-marketing-gestion-gastronomica`, `chef-internacional-
es-para-vos`, `chef-internacional-certificacion-uflo`, `certificado-igi-
certificacion-uflo-diferencias`, `datos-certificado-formacion-gastronomica`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 278
URLs, `lastmod` 2026-10-05 en las 23 notas tocadas y en `/blog/`). Banco de
fotos: quedan 45 sin usar (índice `blog/_banco/index.md` al día). Sin fotos
específicas de sushi ni de cuchillos en el banco: se usaron las más afines.

Hallazgos: perfil.com, iprofesional, upparnyn, hotelga, ladevi, agencianova,
hamonoclub, teloafilo, knivesandtools y sindicatopanaderossanjuan están
bloqueados por el proxy; se usaron los resúmenes de búsqueda con cifras
citadas y se enlazó la fuente original. El acuerdo de panaderos del
28/09/2026 que aparece en búsquedas corresponde al CCT 231/94 (Santiago del
Estero), no al 478/06: se citó como convenio local. `blog/index.html` sigue
usando hashes de raíz en su nav (`/#catalogo`, `/#contacto`, `/#wsp`): es
preexistente y no se tocó. `br/` sigue en portugués con filiales "em breve":
no se escribió nota de Brasil.

Pendiente: ampliar `masa-madre-tendencia-panaderia` (24 vistas, 887 palabras)
y `donde-estudiar-gastronomia-bolivia` (726); segunda nota CO
(`tecnico-laboral-panaderia-pasteleria-colombia-que-es`); BO
`que-se-aprende-curso-pastas-salsas-bolivia`; técnicas `cremas-base-pasteleria-
guia` y `merengues`; `llms.txt` sigue sin listar las notas de sueldos.

### 2026-09-28 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-08-29 a 2026-09-27, vistas de
página): `/ar/` 10.610, home 4.715, `/py/` 1.176, `/cl/` 262, `/bo/` 196,
`/co/` 186, `/br/` 175, `/uy/` 129. El blog completo sumó 2.321 vistas
(2.152 sin el índice), contra ~344 en la auditoría del 2026-09-02.
Blog: `metodos-de-coccion-guia` 356, `alfajor-mas-grande-del-mundo` 224,
`/blog/` 169, `cortes-de-verduras` 166, `diferencias-panaderia-pasteleria-
reposteria` 103, `brigada-cocina` 95, `cuanto-cuesta-estudiar-gastronomia-
argentina` 80, `cuanto-gana-barista-argentina` 75, `cuanto-gana-pastelero-
argentina` 75, `que-estudiar-para-ser-chef-profesional` 71, `mise-en-place`
69, `como-calcular-costo-plato` 51, `donde-estudiar-gastronomia-bogota` 49,
`cuanto-dura-carrera-chef` 47, `salsas-madre-cocina-guia` 44,
`cuanto-gana-chef-argentina` 43, `ciencia-cocina` 38, `cuanto-gana-cocinero-
paraguay` 31, `donde-estudiar-gastronomia-argentina` 28, `cuanto-gana-
bartender-argentina` 26, `donde-estudiar-gastronomia-cordoba` 23,
`donde-estudiar-gastronomia-mendoza` 19, `masa-madre` 19, `que-es-tecnologia-
de-alimentos-paraguay` 19, `conviene-estudiar-gastronomia` 13, `que-hace-
barista-profesional` 13, `que-estudiar-para-ser-pastelero-profesional` 12,
`tecnico-superior-gastronomia-bolivia-que-es` 12, `fondos-de-cocina-guia` 5
(publicada el 21/09), `cuanto-gana-mozo-camarero-argentina` 4 (ídem),
`cuanto-gana-chef-colombia` no aparece entre las 210 filas pedidas.
Eventos: `blog_cta_click` 56 (vs. 49 la semana anterior), `whatsapp_click`
3.197, `generate_lead` 326. Fichas más vistas: `/ar/programas/chef-
internacional.html` 428, `/ar/programas/barista.html` 333, `/ar/programas/
abc-chef.html` 276, `/ar/programas/pastelero-internacional.html` 249,
`/ar/programas/abc-pastelero.html` 243 (motivo de la nota de masas);
`/co/programas/cocina-internacional.html` 23, `/co/restrepo-bogota.html` 61.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/tecnico-laboral-cocina-internacional-colombia-que-es/` — 3.149
  palabras, es-CO, CTA `/co/programas/cocina-internacional.html` +
  `/co/#contacto`. Foto `alumnos-emplatado-grupo-01`. Marco legal ETDH (Ley
  1064/2006, Decreto 4904/2009 compilado en Decreto 1075/2015: 600 h mínimas,
  50 % práctica, noveno grado, certificado de aptitud ocupacional "Técnico
  Laboral en…"), tabla técnico laboral vs. técnico profesional vs. tecnólogo,
  plan por semestre de la ficha, tres sedes con dirección, sueldos
  (Computrabajo jun. 2026, SMMLV 2026), DANE +289.000 ocupados a junio 2026.
- `blog/cuanto-gana-pastelero-paraguay/` — 2.671 palabras, es-PY, CTA
  `/py/programas/pastelero.html` + `/py/#contacto`. Foto
  `pasteleria-vitrina-01`. SMN ₲ 3.044.000 / jornal ₲ 117.077 (Decreto 6225 y
  Res. MTESS 670/2026), liquidación con IPS 9 %, rangos WageIndicator/
  Tusalario 2026 (₲ 2.920.316–8.594.602; inicio 2.920.316–6.409.069; tras 5
  años 3.306.515–8.914.577, 48 h), Sinafocal (panaderos entre los más
  demandados; 77,4 % con intención de contratar), INE 1.063.284 ocupados,
  recargos art. 234 CT (50/100 %, nocturno 30 %), tabla de 3 programas PY.
- `blog/masas-basicas-pasteleria-guia/` — 3.417 palabras, es-AR, CTA
  `/ar/programas/pastelero-internacional.html` + `/ar/#contacto`. Foto
  `panaderia-amasado-palote-01`. Cinco familias (quebradas brisée/sucrée/
  sablée/frola con sablage vs. crémage y regla 3-2-1; hojaldre con détrempe,
  beurrage, 6 vueltas, manteca 14–18 °C; choux 250/125/150/4; batidas
  livianas y pesadas; fermentadas y hojaldradas fermentadas), tabla
  comparativa, tabla de errores, mise en place, 8 FAQ, 10 fuentes.

Ampliadas: `que-es-tecnologia-de-alimentos-paraguay` 406 → 2.738 palabras
(qué hace un técnico, INAN/RSPA 37 días y 5 años, Decreto 7634/2017 de
dirección técnica, industria 19 % del PIB y 353.031 ocupados en manufactura
2T 2026, exportaciones de carne ene–may 2026, plan por año, comparación con
las otras carreras PY, 8 FAQ, 9 fuentes; se conservó el author-box de
Victoria Barrios / Walter López y se agregó nota de ampliación);
`que-estudiar-para-ser-pastelero-profesional` 494 → 2.477 (mapa de 8 bloques
de contenido, tabla de 6 programas AR con duración y cursada, costos,
habilidades, escalas CCT 389/04 jul–sep 2026 y CCT 272/96 abril–octubre 2026
del Sindicato de Pasteleros, errores al elegir, 7 FAQ, 8 fuentes; se
corrigió la FAQ que citaba "40 horas" del material paraguayo).

Enlazado: párrafo contextual nuevo antes de la FAQ en 21 notas. Entrantes a
las nuevas: masas 11 (diferencias-panaderia, metodos-de-coccion, mise-en-
place, alfajor-record, que-se-estudia-panaderia, chocolateria, cuanto-gana-
pastelero-ar, quimica-culinaria, donde-estudiar-pasteleria-py, que-estudiar-
pastelero ampliada, blog/index), pastelero PY 12, técnico laboral CO 7. Desde las notas
con tráfico se enlazaron además notas sin tráfico: `primer-segundo-ano-chef-
internacional`, `materias-chef-internacional`, `como-es-clase-chef-
internacional-igi`, `como-es-clase-pasteleria-profesional-igi`, `pasteleria-
clasica-superior-vanguardia`, `cocina-sostenible-reducir-desperdicios`,
`estudiar-chef-internacional-mientras-trabajas`, `carreras-cursos-gastronomia-
salida-laboral`, `estudiar-gastronomia-sin-experiencia`, `estudiar-pasteleria-
para-emprender`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems arriba; sitemap con 275
URLs únicas, `lastmod` 2026-09-28 en las 26 notas tocadas y en `/blog/`).
Banco de fotos: quedan 48 sin usar (índice `blog/_banco/index.md` al día).

Hallazgos del repo: `br/` sigue en portugués con filiales "em breve" (la
única entrada BR en el JSON de filiales es "IGI Brasil, Em breve"): no se
escribió nota de Brasil. wageindicator.org, py.computrabajo.com y la mayoría
de los diarios están bloqueados por el proxy de salida; se usaron los
resúmenes de búsqueda con cifras citadas, como en corridas anteriores.

Pendiente: ampliar `masa-madre-tendencia-panaderia`, `conviene-estudiar-
gastronomia` y `que-hace-barista-profesional`; segunda nota CO
(`tecnico-laboral-panaderia-pasteleria-colombia-que-es`); notas de técnica
`cremas-base-pasteleria-guia` y `merengues`; `llms.txt` sigue sin listar las
notas de sueldos.

### 2026-09-21 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-08-22 a 2026-09-20, vistas de
página): `/ar/` 11.275, home 5.100, `/py/` 1.203, `/bo/` 214, `/br/` 175,
`/co/` 167, `/cl/` 158, `/uy/` 117. Blog: `metodos-de-coccion-guia` 217,
`alfajor-mas-grande-del-mundo` 193, `/blog/` 153, `cortes-de-verduras` 123,
`brigada-cocina` 102, `diferencias-panaderia-pasteleria-reposteria` 97,
`mise-en-place` 66, `cuanto-cuesta-estudiar-gastronomia-argentina` 59,
`que-estudiar-para-ser-chef-profesional` 58, `cuanto-gana-pastelero-argentina`
52, `como-calcular-costo-plato` 51, `cuanto-dura-carrera-chef` 39,
`ciencia-cocina` 34, `cuanto-gana-barista-argentina` 34 (publicada el 07/09),
`cuanto-gana-chef-argentina` 34, `cuanto-gana-cocinero-paraguay` 29,
`donde-estudiar-gastronomia-argentina` 26, `donde-estudiar-gastronomia-cordoba`
23, `masa-madre` 20, `donde-estudiar-gastronomia-mendoza` 19,
`que-es-tecnologia-de-alimentos-paraguay` 18, `donde-estudiar-gastronomia-bogota`
16, `salsas-madre-cocina-guia` 13 (publicada el 14/09), `cuanto-gana-bartender-argentina`
9, `tecnico-superior-gastronomia-bolivia-que-es` 5. Eventos: `blog_cta_click`
49 (vs. 43 la semana anterior), `whatsapp_click` 3.395, `generate_lead` 332.
Fichas más vistas: `/ar/programas/chef-internacional.html` 375,
`/ar/programas/barista.html` 275, `/ar/programas/abc-chef.html` 238,
`/ar/programas/mozo-maitre.html` 100 (motivo para la nota de mozo);
`/co/programas/cocina-internacional.html` 17.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/cuanto-gana-chef-colombia/` — 2.758 palabras, es-CO, CTA
  `/co/programas/cocina-internacional.html` + `/co/#contacto`. Foto
  `chef-clase-fuego-01`. SMMLV 2026 $1.750.905 + auxilio $249.095 (Decretos
  1469/1470 de 2025, suspensión del Consejo de Estado y Decreto 0159 de 2026),
  promedios por puesto (Computrabajo jun. 2026: cocinero $1.407.138, chef
  cocinero $1.703.087, subchef $1.783.742, chef de restaurante $2.345.932;
  Indeed abr. 2026 chef $1.838.789, Medellín $1.946.547; chef ejecutivo
  $2.576.179–$3.294.954), Ley 1935/2018 de propinas, jornada de 42 h (Ley
  2101) y recargo dominical 90 % (Ley 2466), ejemplo bruto→neto, DANE
  (−109.000 empleos en enero, +289.000 en el año a junio), Decreto 4904/2009.
- `blog/cuanto-gana-mozo-camarero-argentina/` — 2.606 palabras, es-AR, CTA
  `/ar/programas/mozo-maitre.html` + `/ar/#contacto`. Foto `servicio-mozos-01`.
  Niveles del salón en el CCT 389/04 (mozo de mostrador 2, comis de comedor
  3, cajero 5, mozo y maître 6, maître principal 7), básicos jul–sep 2026
  ($1.292.026 D / $1.337.186 C / $1.524.806 Especial + $88.000–$104.000;
  nivel 7 $1.538.297 en B), ejemplo de liquidación, propinas (Decreto 731/2024
  y Ley 27.802 del 6/03/2026: no remunerativas), eventos, plan del curso.
- `blog/fondos-de-cocina-guia/` — 3.349 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `/ar/#contacto`. Foto
  `chef-coccion-olla-01`. Fondo vs caldo vs consomé, cuatro ingredientes,
  proporciones (1 kg : 2 L; Escoffier 1903 para 10 L), fondo blanco, oscuro,
  fumet, verduras y court-bouillon, glace y demi-glace, reglas de oro, tabla
  de errores, usos, 7 FAQ, 8 fuentes.

Ampliadas: `cuanto-gana-cocinero-paraguay` 1.053 → 2.420 palabras (datos
completos de Sinafocal: 77,4 % de empresas con intención de contratar, 437
vacantes en 25 ocupaciones, 52,6 % en ayudante/cocinero/mozo; tabla del sector
con INE 2T 2024 (876.130 ocupados, 29,5 %), ABC ago. 2026 (+73.575 →
1.063.284), Senatur (97.000 nuevas ocupaciones 2T 2025, 2.252.532 visitantes
ene–sep 2025, 80 % de ocupación hotelera ene. 2026); Código del Trabajo
(recargo nocturno 30 %, extras 50 %/100 %, IPS 9 %, aguinaldo 1/12); ejemplo
bruto→neto ₲ 3.044.000 → ₲ 2.770.040; tabla de puestos; 3 FAQ y 9 fuentes
nuevas; enlaces a Técnico Superior PY, Colombia, brigada, costo de plato);
`donde-estudiar-gastronomia-mendoza` 848 → 2.219 (Vendimia 2026: 41.593
visitantes, $11.714 M, $94.207/día, 85 % de ocupación; enoturismo: 876
bodegas, 209–230 abiertas, 1,59 M visitas 2024, 53,85 % con gastronomía;
tabla de los 16 programas de `ar/mendoza.html` con duración; secciones de
costo, certificación y salida laboral; 3 FAQ nuevas y sección Fuentes con 8
enlaces; meta description reescrita).

Enlazado: `cuanto-gana-mozo-camarero-argentina` recibe 10 entrantes
(`brigada-cocina`, `cuanto-cuesta`, `cuanto-gana-chef-argentina`,
`cuanto-gana-bartender`, `cuanto-gana-barista`, `cuanto-gana-pastelero`,
`curso-mozo-camarera-maitre`, `catering-eventos`, `salida-laboral`,
`diferencias-panaderia`, `donde-estudiar-gastronomia-mendoza`);
`cuanto-gana-chef-colombia` 5 (`brigada-cocina`, `que-estudiar-para-ser-chef`,
`cuanto-gana-chef-argentina`, `donde-estudiar-gastronomia-bogota`,
`salida-laboral`, `cuanto-gana-cocinero-paraguay`); `fondos-de-cocina-guia` 8
(`salsas-madre`, `metodos-de-coccion`, `mise-en-place`, `brigada-cocina`,
`que-estudiar-para-ser-chef`, `cortes-de-verduras`, `cuanto-dura-carrera-chef`,
`materias-chef-internacional`). Desde las notas con tráfico se sumaron además
enlaces a notas sin tráfico: `que-se-aprende-pastelero-internacional`,
`abc-tortas-curso-tortas-clasicas`, `materiales-herramientas-estudiar-pasteleria`,
`chef-internacional-es-para-vos`, `que-se-aprende-curso-parrillas-fuegos`,
`estudiar-gastronomia-sin-experiencia`, `estudiar-chef-internacional-mientras-trabajas`,
y desde Mendoza a `certificado-igi-certificacion-uflo-diferencias`,
`que-revisar-formacion-certificacion-universitaria`, `abc-pastelero-vs-maestro-vs-profesional`,
`como-es-clase-chef-internacional-igi`, `curso-cocina-o-carrera-chef`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems nuevos arriba; sitemap
con 272 URLs y `lastmod` 2026-09-21 en las 23 notas tocadas). Se acortó la
meta description de `blog/index.html` (170 → 162 caracteres), pendiente desde
la corrida anterior. Banco de fotos: quedan 51 sin usar.

Fuentes verificadas por búsqueda web el 2026-09-21 (los dominios .com.ar,
.com.co, .com.py, .gov.py, .gob.ar, computrabajo, scoolinary, wikisource y
mendoza.gov.ar no se pueden abrir desde el entorno; se usaron los resúmenes
de búsqueda con cifras citadas): Computrabajo/Indeed/Magneto365 Colombia,
Impera Abogados y Consultorsalud (SMMLV 2026), Siigo y SUIN-Juriscol (Ley
1935), Actualícese y Portafolio (jornada y recargos 2026), El Colombiano y El
Tiempo (DANE), Función Pública (Decreto 4904); Vilaplana (categorías CCT
389/04: mozo y maître en nivel 6), Atril, Perfil, El Sindicato, Restaurant
Argentina, Boletín Oficial (Decreto 731/2024), Argentina.gob.ar,
Abogados.com.ar (Ley 27.802); Wikisource Escoffier 1903, Scoolinary,
Gastronosfera, ABC Color gastronomía, Culinaria Mexicana, USDA FSIS; Los
Andes, Sitio Andino, ADN País, Prensa Mendoza, MDZ, Diario Uno, UTHGRA
Mendoza; Agencia IP, MarketData, ABC Color economía, Senatur, La Tribuna,
TopTrabajos, Lenox HR, Vacantes.com.

Hallazgo: la nota de brigada de cocina decía que mozo y maître "comparten
nivel con el cocinero y el jefe de partida", y las guías consultadas lo
confirman (nivel 6); el mozo de mostrador está en el nivel 2 y el comis de
comedor en el 3, no en el 5 como se podía inferir del backlog.

Pendiente: segunda nota de Colombia (`tecnico-laboral-cocina-internacional-colombia-que-es`),
ampliar `que-es-tecnologia-de-alimentos-paraguay` (406 palabras, 18 vistas) y
`masa-madre-tendencia-panaderia`; `br/` sigue en portugués sin filial
confirmada; revisar `llms.txt` para sumar las notas de sueldos.

### 2026-09-14 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-08-15 a 2026-09-13, vistas de
página): `/ar/` 9.300, home 7.541, `/py/` 987, `/bo/` 165, `/co/` 147,
`/cl/` 138, `/br/` 133. Blog: `alfajor-mas-grande-del-mundo` 144,
`metodos-de-coccion-guia` 144, `cortes-de-verduras` 84,
`diferencias-panaderia-pasteleria-reposteria` 78, `brigada-cocina` 76,
`mise-en-place` 55, `cuanto-cuesta-estudiar-gastronomia-argentina` 43,
`que-estudiar-para-ser-chef-profesional` 41, `cuanto-gana-pastelero-argentina`
39, `como-calcular-costo-plato` 34, `cuanto-dura-carrera-chef` 25,
`cuanto-gana-chef-argentina` 23, `cuanto-gana-cocinero-paraguay` 23,
`donde-estudiar-gastronomia-cordoba` 15, `cuanto-gana-barista-argentina` 7
(publicada el 07/09), `donde-estudiar-gastronomia-bogota` 4. Eventos:
`blog_cta_click` 43 (vs. 32 la semana anterior), `whatsapp_click` 3.504,
`generate_lead` 345. Fichas más vistas: `/ar/programas/chef-internacional.html`
277, `/ar/programas/barista.html` 192, `/ar/programas/bartender.html` 88.
El diagnóstico de la consigna (cuanto-cuesta con 536 palabras) ya estaba
resuelto el 07/09: hoy tiene 1.994 palabras de cuerpo y 43 vistas.

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/cuanto-gana-bartender-argentina/` — 2.377 palabras, es-AR, CTA
  `/ar/programas/bartender.html` + `/ar/#contacto`. Foto `cocteleria-clase-01`.
  Barman nivel 6 ($1.292.026 D / $1.524.806 Especial + $88.000–$104.000),
  ayudante nivel 3, ejemplo de liquidación, propinas (iProfesional 2026),
  World's 50 Best Bars 2025 (Tres Monos 10, CoChinChina 26, Florería
  Atlántico 90).
- `blog/tecnico-superior-gastronomia-bolivia-que-es/` — 2.585 palabras,
  es-BO, CTA `/bo/programas/tecnico-superior.html` + `/bo/#contacto`. Foto
  `alumnos-practica-mesada-01`. Niveles Técnico Medio/Superior (Ministerio de
  Educación, R.M. 350/2023), R.M. 0882/2022, plan de 3 años, comparativa con
  Chef Internacional y cursos, INE turismo 2025 (2,65 M visitantes, 1.145.165
  extranjeros, 27 % del gasto en alimentos y bebidas), SMN 2026 Bs 3.300 (D.S.
  5516). Sede La Paz; Santa Cruz sigue sin ficha.
- `blog/salsas-madre-cocina-guia/` — 2.785 palabras, es-AR, CTA
  `/ar/programas/chef-internacional.html` + `/ar/#contacto`. Foto
  `emplatado-salsa-01`. Carême/Escoffier, fondos y roux con proporciones,
  las 5 salsas con derivadas, tabla resumen, errores y correcciones.

Ampliadas: `cuanto-gana-pastelero-argentina` 891 → 1.893 palabras (tabla
niveles 3/5/6 por categoría D y Especial, ejemplo de liquidación, sección
sobre el CCT 272/96 de pastelerías con el acuerdo abril–octubre 2026 del
Sindicato de Pasteleros, evolución de la carrera, 3 FAQ y 5 fuentes nuevas);
`donde-estudiar-gastronomia-cordoba` 506 → 2.125 (cifras de la Agencia
Córdoba Turismo: +2 M turistas verano 2026, $273.000 M, 70,33 % ocupación,
378 mil turistas en invierno; tabla de las 5 filiales `ar/cordoba.html`,
`villa-carlos-paz`, `rio-cuarto`, `villa-dolores`, `marcos-juarez`; tabla de
los 16 programas AR con duración; costo, certificación, salida laboral,
checklist, 6 FAQ, 6 fuentes; CTAs corregidos a `/ar/cordoba.html` +
`/ar/#contacto`).

Enlazado: `cuanto-gana-bartender-argentina` recibe 8 entrantes
(`brigada-cocina`, `cuanto-cuesta`, `cuanto-gana-barista`,
`cuanto-gana-pastelero`, `que-hace-bartender-profesional`,
`que-se-aprende-curso-bartender`, `salida-laboral-gastronomia-trabajos`,
`donde-estudiar-gastronomia-cordoba`); `tecnico-superior-gastronomia-bolivia-que-es`
4 (`que-estudiar-para-ser-chef-profesional`, `donde-estudiar-gastronomia-bolivia`,
`donde-estudiar-gastronomia-la-paz-bolivia`, `cuanto-dura-carrera-chef`);
`salsas-madre-cocina-guia` 7 (`metodos-de-coccion-guia`, `cortes-de-verduras`,
`mise-en-place`, `brigada-cocina`, `que-estudiar-para-ser-chef-profesional`,
`ciencia-cocina`, `emplatado-profesional`). Desde las 6 notas con tráfico se
agregaron además enlaces a notas del cluster sin tráfico:
`manipulacion-segura-alimentos-claves`, `emplatado-profesional-tecnicas-errores`,
`cocina-sostenible-reducir-desperdicios`, `como-es-clase-chef-internacional-igi`,
`catering-eventos-planificar-producir-servir`, `curso-mozo-camarera-maitre-servicio-profesional`,
`que-hace-bartender-profesional`, `abc-panadero-curso-panificacion-inicial`,
`abc-pastelero-curso-inicial-pasteleria`, `diseno-tortas-curso-decoracion`,
`masa-madre-tendencia-panaderia`, `estudiar-pasteleria-para-emprender`,
`pasteleria-clasica-superior-vanguardia`, `materias-chef-internacional`,
`especializaciones-gastronomicas-como-elegir`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems nuevos arriba; sitemap
con 269 URLs únicas y `lastmod` 2026-09-14 en las 22 notas tocadas). También
se acortaron las meta descriptions de `alumnos-igi-record-guinness-alfajor`
(180 → 148) y `como-escalar-receta-pasteleria-alfajor-gigante` (174 → 159),
que superaban los 165 caracteres desde la corrida anterior.

Fuentes verificadas por búsqueda web el 2026-09-14 (los dominios .com.ar,
.bo y minedu.gob.bo no se pueden abrir desde el entorno; se usaron los
resúmenes de búsqueda con cifras citadas): escala UTHGRA jul–sep 2026 nivel 6
$1.292.026 (D) / $1.524.806 (Especial) + $88.000 / $104.000, nivel 3
$1.099.139 / $1.342.334, nivel 5 $1.210.980 + $83.000, referencia intermedia
Perfil $1.337.186 + $91.000 (Atril, Perfil, El Sindicato, Vilaplana);
iProfesional bartender $900.000–$1.200.000 con propinas; Sindicato de
Pasteleros CCT 272/96 acuerdo abril–octubre 2026 (2,5 % → 15,97 %, 15,97 % al
básico en octubre, antigüedad 2 %–19 %); INE Bolivia 2025 vía La Patria y
eju.tv; D.S. 5516 y R.M. 088/26 (Unitel, Ferrere); Agencia Córdoba Turismo vía
prensa.cba.gov.ar, Hoy Día, Dailyweb y El Diario de Carlos Paz; Circuito
Gastronómico 13.073 votos.

Hallazgos del repo: `ar/index.html` y `bo/index.html` son SPA con vistas
(`id="v-contacto"`) y no tienen `id="contacto"`; los enlaces `/{pais}/#contacto`
dependen del router por hash, igual que en todas las notas anteriores.
`br/` sigue en portugués con filiales "em breve": no se escribió nota de
Brasil. `blog/index.html` conserva enlaces `/#contacto` de raíz y una meta
description de 170 caracteres (preexistentes, no se tocaron). Banco de fotos:
quedan 54 sin usar.

Pendiente: nota de Colombia (7 fichas, 1 sola nota), ampliar
`donde-estudiar-gastronomia-mendoza`, `masa-madre-tendencia-panaderia` y
`cuanto-gana-cocinero-paraguay`; `fondos-de-cocina-guia` como continuación de
salsas madre; revisar `llms.txt` para sumar las notas de sueldos.


### 2026-09-07 — 3 notas nuevas + 2 ampliaciones + enlazado interno

Medición (GA4, runReport vía Zapier, 2026-08-08 a 2026-09-06, vistas de
página): home 7.430, `/ar/` 6.814, `/py/` 699. Blog: `/blog/` 66,
`metodos-de-coccion-guia` 73, `brigada-cocina-puestos-funciones` 61,
`diferencias-panaderia-pasteleria-reposteria` 60, `cortes-de-verduras` 34,
`mise-en-place` 34, `cuanto-cuesta-estudiar-gastronomia-argentina` 30,
`que-estudiar-para-ser-chef-profesional` 30, `como-calcular-costo-plato` 22,
`cuanto-dura-carrera-chef` 18, `cuanto-gana-pastelero-argentina` 17,
`cuanto-gana-chef-argentina` 16. Evento `blog_cta_click`: 32 en 30 días
(`whatsapp_click` 3.047, `generate_lead` 300). Fichas de programa más vistas:
`/ar/programas/chef-internacional.html` 185, `/ar/programas/barista.html` 114
(motivo para priorizar la nota de sueldo de barista).

Publicado (cuerpo real dentro de `<article class="prose">`):
- `blog/cuanto-gana-barista-argentina/` — 2.243 palabras, es-AR, CTA
  `/ar/programas/barista.html` + `/ar/#contacto`. Foto `barista-portafiltro-01`.
- `blog/donde-estudiar-gastronomia-bogota/` — 2.419 palabras, es-CO, CTA
  `/co/programas/cocina-internacional.html` + `/co/#contacto`. Foto
  `aula-clase-cocina-01`.
- `blog/chocolateria-profesional-que-se-aprende/` — 2.590 palabras, es-AR,
  CTA `/ar/programas/pastelero-internacional.html` + `/ar/#contacto`. Foto
  `pasteleria-petit-fours-01`.

Ampliadas: `cuanto-cuesta-estudiar-gastronomia-argentina` 536 → 2.043
palabras (qué incluye la cuota en IGI, tabla de duraciones de los 16
programas AR, inflación INDEC jul-2026, tabla de básicos de convenio,
checklist de preguntas, FAQ, fuentes); `salida-laboral-gastronomia-trabajos`
689 → 1.987 (sector en números FEHGRA/Fundar, tabla de niveles del convenio,
consejos de contratación, FAQ, fuentes).

Enlazado: las 3 nuevas reciben enlaces contextuales desde
`que-estudiar-para-ser-chef-profesional`, `brigada-cocina-puestos-funciones`,
`metodos-de-coccion-guia`, `mise-en-place-que-es-como-hacerla`,
`diferencias-panaderia-pasteleria-reposteria`, `que-hace-barista-profesional`,
`cafe-de-especialidad-2026`, `donde-estudiar-gastronomia-bolivia`,
`que-estudiar-para-ser-pastelero-profesional`, `donde-estudiar-gastronomia-argentina`
y las 2 ampliadas (mínimo 5 entrantes por nota nueva). Desde las 6 notas con
tráfico se agregaron además enlaces a notas del cluster sin tráfico:
`que-hace-chef-privado`, `primer-segundo-ano-chef-internacional`,
`como-controlar-fuego-temperatura-parrilla`, `cortes-puntos-coccion-reposo-parrilla`,
`ciencia-cocina-quimica-fisica-microbiologia`, `manipulacion-segura-alimentos-claves`,
`emplatado-profesional-tecnicas-errores`, `abc-pastelero-vs-maestro-vs-profesional`,
`que-se-estudia-panaderia-profesional`, `donde-estudiar-gastronomia-cordoba`,
`conviene-estudiar-gastronomia`, `donde-estudiar-gastronomia-rosario`,
`donde-estudiar-gastronomia-mendoza`.

Índice, feed y sitemap actualizados (3 tarjetas/ítems nuevos arriba; sitemap
con 262 URLs únicas y `lastmod` 2026-09-07 en las 15 notas tocadas).

Fuentes clave verificadas por búsqueda web el 2026-09-07 (la mayoría de los
dominios no se pueden abrir desde el entorno; se usaron los resúmenes de
búsqueda con cifras citadas): escala UTHGRA jul–sep 2026 nivel 3 (cafetero)
$1.099.139 / $1.220.868 / $1.342.334 + $75.000 / $83.000 / $92.000 (Atril,
El Sindicato); Cámara Argentina de Café 138 → 208 tazas/hab 2014–2024;
FEHGRA 650.000 puestos, 67.000 establecimientos gastronómicos; Fundar 1,2 M
ocupados en turismo 2022; INDEC IPC jul-2026 2,1 % / 33,8 % i.a.; Colombia
SMMLV 2026 $1.750.905 + $249.095 (Decretos 1469/1470 de 2025), Acodrés >1,2 M
empleos y >80.000 locales en Bogotá, DANE +143.000 ocupados 2025, Computrabajo
cocinero $1.407.138; Decreto 4904/2009; Callebaut curvas de templado; ICCO
precios cacao 2024–2026.

Hallazgos del repo: `co/chapinero-bogota.html` y `co/chia.html` son
redirecciones a `/co/` (no fichas). `br/` está en portugués y su única
filial figura "Em breve": no se escribió nota de Brasil. El banco de fotos
tenía las 60 fotos sin usar (la consigna hablaba de ~24); ahora quedan 57.
No hay PIL ni ImageMagick en el entorno: las fotos del banco ya vienen
procesadas (1200/800, jpg+webp, 16:9), sólo se copiaron y renombraron.

Pendiente: seguir ampliando notas cortas (lista en el backlog), nota de
bartender AR con las mismas cifras, y revisar si `llms.txt` debe listar las
notas de sueldos.

### 2026-09-02 — publicación de 3 notas (recuperadas de la corrida del 31/08)

Situación encontrada: la corrida del 2026-08-31 había redactado 3 notas, pero
se subieron a mano al repo (commits "Add files via upload") y quedaron
sueltas en la raíz: `index (1).html`, `index (2).html`, `index (3).html`,
`feed.xml` y las 12 imágenes héroe. La tercera nota (pastelero) había
sobrescrito temporalmente `index.html` de la home (luego restaurada) y solo
quedaba en la historia de git. El `sitemap.xml` ya apuntaba a las 3 URLs,
que devolvían 404. `claude/` no existía en el repo.

Hecho:
- `blog/cuanto-gana-pastelero-argentina/` (recuperada de `git show b42837d:index.html`).
- `blog/cocteleria-sin-alcohol-tendencia/` y `blog/cafe-de-especialidad-2026/`
  (movidas desde la raíz; se corrigió `lang`/`og:locale`/`inLanguage` a es-PY
  para que coincidan con los CTAs a `/py/`).
- Imágenes héroe movidas a la carpeta de cada nota (1200/800, jpg + webp).
- `blog/index.html` y `blog/feed.xml` reemplazados por las versiones con las
  3 tarjetas/ítems nuevos; `sitemap.xml` con `lastmod` del índice actualizado.
- Raíz limpia: eliminados `index (1..3).html` y `feed.xml` sueltos.
- Cifras re-verificadas por búsqueda web el 2026-09-02: escala UTHGRA
  jul–sep 2026 (cat. 5 $1.210.980, cat. 6 $1.292.026–$1.524.806,
  gratificaciones $83.000–$104.000, acuerdo 24/07/2026 en homologación,
  adicionales 10/10/12 %), IWSR ene. 2026 (+9 % 2025, +36 % 2024–2029,
  10 mercados incl. Brasil, 7.973 encuestados, 37–40 % salud), NCA 2023
  (52 % / 62 % en 25–39), citas de Fine Dining Lovers y Dalla Corte.
- Creados `claude/backlog-temas-blog.md` y este archivo.

Pendiente / a decidir por el equipo:
- Confirmar el orden del backlog propuesto (no había backlog en el repo).
- Si se quería que las 2 notas de tendencia apunten a Argentina en vez de
  Paraguay, cambiar CTAs y `lang` juntos.
- `llms.txt` podría sumar la nota de sueldo de pastelero.
