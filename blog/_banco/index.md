# Banco de fotos del blog — reserva SIN USAR

> Estado al 2026-12-21: 13 fotos sin usar, 47 usadas (ver tabla).

Fotos propias de IGI, procesadas para usarse como **imagen héroe** de las notas del blog.
Armado el **2026-09-02** desde los bancos de Dropbox del titular.

**Total: 60 fotos** · 4 archivos por foto (1200 y 800 px de ancho, `.jpg` calidad 82 y `.webp` calidad 80) · recorte 16:9 · 240 archivos, ~16 MB.

## Control de no-repetición (cómo se hizo)

Se calculó una huella perceptual (pHash 64 bits) de **las 488 imágenes que ya viven en `blog/` y en la raíz del sitio**
y se comparó contra el **recorte 16:9 final** de cada foto candidata (no contra el original: recortar cambia la huella,
y comparar sin recortar deja pasar fotos ya usadas). Toda candidata a distancia de Hamming ≤ 10 se descartó y se reemplazó.
La foto más parecida del banco a una imagen ya usada queda a distancia 11, y se verificó a ojo que son fotos distintas.
Tampoco hay dos fotos parecidas entre sí dentro del banco.

## Cómo usarlas

1. Elegir una foto de la lista que diga **SIN USAR**.
2. Copiar sus 4 archivos a la carpeta de la nota (`blog/<slug>/`), renombrándolos con el patrón que use la nota.
3. Volver a este archivo y cambiar `SIN USAR` por `USADA en <slug>` para que la próxima corrida no la repita.

Fuente: bancos de Dropbox del titular (`Banco imágenes propio`, `Banco 2025`, `banco de imagenes 2023 2024`). Son fotos propias de IGI: sin problema de licencia.

## Faltantes conocidos (no había material en los bancos)

- **Parrilla / asado**: no se encontró ninguna foto apaisada de parrilla o asado en los tres bancos.
- **Bartender**: las dos únicas fotos de bartender de los bancos (`bartender.jpg` y `bartender 2.jpg`) **ya están usadas** en el sitio, así que sólo entró una foto de clase de coctelería.
- **Barista**: sólo dos tomas disponibles, ambas del mismo set de 2025.

## Chef / cocina y emplatado (16)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `chef-salteado-01` | Chef salteando en sartén durante una clase | USADA en `cuanto-gana-cocinero-bolivia` (2026-11-16) |
| `chef-clase-fuego-01` | Chef instructor y alumna trabajando sobre el fuego | USADA en `cuanto-gana-chef-colombia` (2026-09-21) |
| `chef-coccion-olla-01` | Chef cocinando en olla sobre la cocina industrial | USADA en `fondos-de-cocina-guia` (2026-09-21) |
| `chef-retrato-cocina-01` | Retrato de chef con brazos cruzados en cocina profesional | **SIN USAR** |
| `chef-retrato-cocina-02` | Retrato de chef mujer en cocina profesional | USADA en `cuanto-gana-barista-colombia` (2026-12-14) |
| `cocina-flambeado-01` | Flambeado con llama alta frente a los alumnos | USADA en `que-se-aprende-curso-parrillas-bolivia` (2026-11-02) |
| `chef-olla-cocina-02` | Chef con olla en cocina de la escuela | USADA en `arroces-y-risotto-tecnica` (2026-11-09) |
| `chef-cucharon-01` | Chef extendiendo un cucharón hacia cámara | USADA en `huevos-tecnicas-de-coccion-temperaturas` (2026-12-14) |
| `emplatado-fine-dining-01` | Emplatado fino con pinza sobre plato terminado | USADA en `que-se-aprende-curso-sushi-bolivia` (2026-10-05) |
| `emplatado-salsa-01` | Chef sirviendo salsa sobre el plato | USADA en `salsas-madre-cocina-guia` (2026-09-14) |
| `emplatado-aceite-01` | Aceite en hilo sobre bocados emplatados | USADA en `emulsiones-en-cocina-guia` (2026-10-19) |
| `emplatado-gourmet-01` | Plato gourmet en detalle con salsa | **SIN USAR** |
| `emplatado-flor-01` | Alumno decorando un plato con flor comestible | **SIN USAR** |
| `emplatado-salon-01` | Chef emplatando en el salón de un restaurante | USADA en `cuanto-gana-bartender-paraguay` (2026-10-19) |
| `hamburguesa-gourmet-01` | Hamburguesa gourmet terminada por una alumna | **SIN USAR** |
| `pizza-artesanal-01` | Pizza artesanal sobre tabla de madera | USADA en `cuanto-gana-pizzero-argentina` (2026-11-30) |

## Pastelería (15)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `pasteleria-manga-torta-01` | Alumna decorando una torta con manga | USADA en `cuanto-gana-pastelero-colombia` (2026-10-26) |
| `pasteleria-tortas-clase-01` | Clase de tortas con el grupo alrededor de la mesada | USADA en `tecnico-laboral-panaderia-pasteleria-colombia-que-es` (2026-10-12) |
| `pasteleria-naked-cake-01` | Naked cake decorada con flores | **SIN USAR** |
| `pasteleria-manga-detalle-01` | Detalle de manos trabajando con manga pastelera | USADA en `cuanto-gana-pastelero-bolivia` (2026-12-21) |
| `pasteleria-batido-crema-01` | Batido de crema con batidor de alambre | USADA en `cremas-base-pasteleria-guia` (2026-10-12) |
| `pasteleria-torta-decorada-01` | Torta decorada con merengues de colores | USADA en `merengues-frances-italiano-suizo` (2026-10-26) |
| `pasteleria-torta-artistica-01` | Torta artística terminada con decoración modelada | USADA en `diseno-de-tortas-bolivia-que-se-aprende` (2026-12-07) |
| `pasteleria-soplete-01` | Postre en copa terminado con soplete | USADA en `puntos-del-almibar-azucar-caramelo` (2026-11-16) |
| `postres-en-vaso-01` | Postres en vaso con frutos rojos | USADA en `gelatina-agar-pectina-gelificantes-pasteleria` (2026-11-23) |
| `pasteleria-manga-vasitos-01` | Armado de postres individuales con manga | **SIN USAR** |
| `pasteleria-cupcakes-01` | Alumna decorando cupcakes | USADA en `abc-pastelero-colombia-que-se-aprende` (2026-12-21) |
| `pasteleria-petit-fours-01` | Chef con bandeja de petit fours | USADA en `chocolateria-profesional-que-se-aprende` (2026-09-07) |
| `pasteleria-vitrina-01` | Pastelera junto a una vitrina de tortas | USADA en `cuanto-gana-pastelero-paraguay` (2026-09-28) |
| `pasteleria-tarta-alumna-01` | Alumna apoyada en la mesada junto a su tarta | USADA en `cuanto-dura-carrera-pastelero` (2026-12-14) |
| `pasteleria-torta-armado-01` | Armado y decorado de una torta en la mesada | USADA en `pastelero-internacional-bolivia-que-se-aprende` (2026-11-30) |

## Panadería (8)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `panaderia-alumnos-panes-01` | Alumnos trabajando con panes recién horneados | **SIN USAR** |
| `panaderia-croissants-01` | Croissants y facturas terminadas sobre la mesada | USADA en `masas-laminadas-hojaldre-croissant` (2026-11-02) |
| `panaderia-amasado-palote-01` | Amasado con palote en clase de panificación | USADA en `masas-basicas-pasteleria-guia` (2026-09-28) |
| `panaderia-bandeja-panes-01` | Bandeja de panes y bollos terminados | USADA en `cuanto-gana-panadero-paraguay` (2026-11-16) |
| `panaderia-amasado-manos-01` | Detalle de manos amasando sobre la mesada | USADA en `tipos-de-harina-000-0000-diferencias` (2026-11-30) |
| `panaderia-bollos-clase-01` | Clase de panadería armando bollos | USADA en `levadura-fresca-seca-instantanea-fermentacion-pan` (2026-12-07) |
| `panaderia-horno-industrial-01` | Horno industrial en uso durante la clase | USADA en `temperaturas-del-horno-guia-horneado` (2026-12-21) |
| `panaderia-horno-facturas-01` | Chef sacando una bandeja de facturas del horno | USADA en `cuanto-gana-panadero-argentina` (2026-10-05) |

## Bartender / coctelería (1)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `cocteleria-clase-01` | Clase de cocteliería: tragos y frutas sobre la mesada | USADA en `cuanto-gana-bartender-argentina` (2026-09-14) |

## Barista / café (2)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `barista-portafiltro-01` | Barista con dos portafiltros frente a la máquina de café | USADA en `cuanto-gana-barista-argentina` (2026-09-07) |
| `barista-taza-cafe-01` | Barista mostrando una taza de café | USADA en `cuanto-gana-barista-paraguay` (2026-10-12) |

## Aula y clases (5)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `aula-clase-cocina-01` | Clase de cocina con el grupo alrededor de la isla | USADA en `donde-estudiar-gastronomia-bogota` (2026-09-07) |
| `aula-clase-teorica-01` | Clase teórica en aula con proyector | USADA en `cuanto-cuesta-estudiar-gastronomia-bolivia` (2026-11-09) |
| `aula-alumnos-estudio-01` | Alumnos estudiando en el aula | USADA en `cuanto-cuesta-estudiar-gastronomia-colombia` (2026-11-02) |
| `clase-cortes-verduras-01` | Clase práctica de cortes de verduras | USADA en `abc-chef-colombia-que-se-aprende` (2026-11-23) |
| `clase-tecnicas-corte-01` | Alumnos practicando técnicas de corte en fila | USADA en `cuchillos-de-cocina-tipos-afilado` (2026-10-05) |

## Alumnos y prácticas (8)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `alumnos-amasado-grupo-01` | Grupo de alumnos amasando en la mesada | USADA en `que-se-aprende-curso-pastas-salsas-bolivia` (2026-10-19) |
| `brigada-cocina-retrato-01` | Retrato de brigada de cocina en la escuela | USADA en `cuanto-gana-ayudante-de-cocina-argentina` (2026-11-23) |
| `alumnos-emplatado-grupo-01` | Grupo de alumnos emplatando con el chef | USADA en `tecnico-laboral-cocina-internacional-colombia-que-es` (2026-09-28) |
| `alumnos-emplatado-01` | Alumnos emplatando sobre tabla de corte | **SIN USAR** |
| `alumnos-verduras-01` | Alumnos trabajando con verduras frescas | USADA en `donde-estudiar-gastronomia-la-plata` (2026-12-07) |
| `alumnos-platos-grupo-01` | Grupo de alumnos con sus platos terminados | USADA en `cuanto-cuesta-estudiar-gastronomia-paraguay` (2026-10-26) |
| `alumnos-pizza-01` | Alumna presentando una pizza sobre tabla | **SIN USAR** |
| `alumnos-practica-mesada-01` | Práctica de alumnos en la mesada de la cocina | USADA en `tecnico-superior-gastronomia-bolivia-que-es` (2026-09-14) |

## Cocineritos (niños) (3)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `cocineritos-grupo-01` | Grupo de chicos de Cocineritos con gorro de chef | **SIN USAR** |
| `cocineritos-cortando-01` | Chicos cortando verduras en clase de Cocineritos | **SIN USAR** |
| `cocineritos-batiendo-01` | Chicos batiendo en bowl durante un taller | **SIN USAR** |

## Catering y servicio de sala (2)

| Archivo (base) | Descripción | Estado |
|---|---|---|
| `catering-mesa-01` | Mesa de catering con bocados y postres | USADA en `cuanto-gana-mozo-paraguay` (2026-11-09) |
| `servicio-mozos-01` | Equipo de servicio de sala con bandejas | USADA en `cuanto-gana-mozo-camarero-argentina` (2026-09-21) |

## Origen de cada foto

| Archivo (base) | Tema | Archivo original en Dropbox |
|---|---|---|
| `barista-portafiltro-01` | barista | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ90744.jpg` |
| `barista-taza-cafe-01` | barista | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ90755.jpg` |
| `cocteleria-clase-01` | bartender | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97341.jpg` |
| `chef-salteado-01` | chef | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97148.jpg` |
| `chef-clase-fuego-01` | chef | `Banco imágenes propio/fotos 2020/MAR_6972.JPG` |
| `chef-coccion-olla-01` | chef | `Banco imágenes propio/fotos 2020/MAR_6979.JPG` |
| `chef-retrato-cocina-01` | chef | `Banco imágenes propio/fotos 2020/MAR_6987.JPG` |
| `chef-retrato-cocina-02` | chef | `Banco imágenes propio/fotos 2020/MAR_7148.JPG` |
| `cocina-flambeado-01` | chef | `Banco imágenes propio/fotos 2020/MAR_7173.JPG` |
| `chef-olla-cocina-02` | chef | `Banco imágenes propio/fotos 2018/nuevas/02.jpg` |
| `chef-cucharon-01` | chef | `Banco imágenes propio/fotos 2018/nuevas/22.jpg` |
| `emplatado-fine-dining-01` | chef | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ91022.jpg` |
| `emplatado-salsa-01` | chef | `Banco imágenes propio/fotos 2020/MAR_6879.JPG` |
| `emplatado-aceite-01` | chef | `Banco imágenes propio/fotos 2020/MAR_7000.JPG` |
| `emplatado-gourmet-01` | chef | `Banco imágenes propio/fotos 2020/MAR_7009.JPG` |
| `emplatado-flor-01` | chef | `Banco imágenes propio/fotos 2020/MAR_7026.JPG` |
| `emplatado-salon-01` | chef | `Banco imágenes propio/Tomas Fotograficas IGI 2015/_MG_4321.jpg` |
| `hamburguesa-gourmet-01` | chef | `Banco imágenes propio/banco de imagenes 2021/DSC_6111.JPG` |
| `pizza-artesanal-01` | chef | `Banco imágenes propio/fotos 2020/MAR_7256.JPG` |
| `pasteleria-manga-torta-01` | pasteleria | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ90993.jpg` |
| `pasteleria-tortas-clase-01` | pasteleria | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ91148.jpg` |
| `pasteleria-naked-cake-01` | pasteleria | `Banco 2025/tomas octubre/71.jpg` |
| `pasteleria-manga-detalle-01` | pasteleria | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97181.jpg` |
| `pasteleria-batido-crema-01` | pasteleria | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97308.jpg` |
| `pasteleria-torta-decorada-01` | pasteleria | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97320.jpg` |
| `pasteleria-torta-artistica-01` | pasteleria | `Banco imágenes propio/fotos 2020/MAR_7069.JPG` |
| `pasteleria-soplete-01` | pasteleria | `Banco imágenes propio/fotos 2020/MAR_7083.JPG` |
| `postres-en-vaso-01` | pasteleria | `Banco imágenes propio/fotos 2020/MAR_7101.JPG` |
| `pasteleria-manga-vasitos-01` | pasteleria | `Banco imágenes propio/fotos 2020/MAR_7106.JPG` |
| `pasteleria-cupcakes-01` | pasteleria | `Banco imágenes propio/banco de imagenes 2021/DSC_6289.JPG` |
| `pasteleria-petit-fours-01` | pasteleria | `Banco imágenes propio/Tomas fotos 2015/IGI 2016/_74A0235.jpg` |
| `pasteleria-vitrina-01` | pasteleria | `Banco imágenes propio/fotos 2016/quiles 2/master pastelero.jpg` |
| `pasteleria-tarta-alumna-01` | pasteleria | `Banco imágenes propio/fotos 2018/tomas paraguay/_ZAM1878 (1).JPG` |
| `panaderia-alumnos-panes-01` | panaderia | `Banco 2025/tomas octubre/42.jpg` |
| `panaderia-croissants-01` | panaderia | `Banco 2025/tomas octubre/55.jpg` |
| `panaderia-amasado-palote-01` | panaderia | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97166.jpg` |
| `panaderia-bandeja-panes-01` | panaderia | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97278.jpg` |
| `panaderia-amasado-manos-01` | panaderia | `Banco imágenes propio/fotos 2020/MAR_7193.JPG` |
| `panaderia-bollos-clase-01` | panaderia | `Banco imágenes propio/fotos 2020/MAR_7206.JPG` |
| `panaderia-horno-industrial-01` | panaderia | `Banco imágenes propio/fotos 2020/MAR_7217.JPG` |
| `aula-clase-cocina-01` | aula | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ91040.jpg` |
| `aula-clase-teorica-01` | aula | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ91330.jpg` |
| `aula-alumnos-estudio-01` | aula | `Banco imágenes propio/fotos 2018/tomas paraguay/DSC_3693.JPG` |
| `clase-cortes-verduras-01` | aula | `Banco imágenes propio/fotos 2018/tomas paraguay/DSC_3579.JPG` |
| `clase-tecnicas-corte-01` | aula | `Banco imágenes propio/banco de imagenes 2021/DSC_6314.JPG` |
| `alumnos-amasado-grupo-01` | alumnos | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ91308.jpg` |
| `brigada-cocina-retrato-01` | alumnos | `Banco 2025/tomas octubre/176.jpg` |
| `alumnos-emplatado-grupo-01` | alumnos | `Banco 2025/tomas octubre/188.jpg` |
| `alumnos-emplatado-01` | alumnos | `banco de imagenes 2023 2024/crudo fotos 2023 2024/OK IGI/_RZ97045.jpg` |
| `alumnos-verduras-01` | alumnos | `Banco imágenes propio/fotos 2020/MAR_6953.JPG` |
| `alumnos-platos-grupo-01` | alumnos | `Banco imágenes propio/banco de imagenes 2021/DSC_6161.JPG` |
| `alumnos-pizza-01` | alumnos | `Banco imágenes propio/banco de imagenes 2021/DSC_6125.JPG` |
| `alumnos-practica-mesada-01` | alumnos | `Banco 2025/tomas septiembre/OK IGI 2024/_RZ91117.jpg` |
| `cocineritos-grupo-01` | cocineritos | `Banco imágenes propio/fotos 2020/MAR_7051.JPG` |
| `cocineritos-cortando-01` | cocineritos | `Banco imágenes propio/fotos 2020/MAR_7062.JPG` |
| `cocineritos-batiendo-01` | cocineritos | `Banco imágenes propio/Nenes/20221226_141905.jpg` |
| `catering-mesa-01` | catering | `Banco imágenes propio/fotos 2020/MAR_7230.JPG` |
| `servicio-mozos-01` | catering | `Banco imágenes propio/mozo.jpg` |
| `panaderia-horno-facturas-01` | panaderia | `Banco imágenes propio/fotos 2020/MAR_7312.JPG` |
| `pasteleria-torta-armado-01` | pasteleria | `Banco 2025/tomas octubre/68.jpg` |
