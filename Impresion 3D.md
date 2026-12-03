---
layout: default
title: "Impresion 3D"
nav_order: 7
permalink: /impresion-3d/
---

<div class="print3d-labels"><span>Diseño TinkerCAD</span><span>Fabricación aditiva</span><span>Inteligencia artificial</span><span>Comparación de procesos</span></div>

## Introducción

En esta práctica trabajé con **dos modelos tridimensionales desarrollados de maneras diferentes**: una **una mano róbotica que diseñé personalmente** y un **casco de Halo que fue generado mediante inteligencia artificial**.

El objetivo fue comparar lo que implica **crear y ajustar una geometría manualmente** frente a partir de una propuesta generada por una herramienta de IA, así como observar qué sucede cuando un diseño digital se lleva a la impresión 3D.

No se trata de comparar únicamente cuál figura se ve mejor. La diferencia importante está en **quién toma las decisiones de diseño**, cuánto control se tiene sobre las piezas, qué ajustes necesita el modelo y cómo se comprueba su viabilidad en la fabricación.

## 1. Proyecto 1 — Mano robótica hecha por mí

### 1.1 Modelado en TinkerCad

Para la mano robotica trabajé directamente sobre su geometría y diseño en el programa de **Tinkercad**. El modelo tiene una apariencia geométrica de bloques, rectángulos, dedos, elementos de unión y partes móviles o articuladas, especialmente en la zona de los dedos.

El trabajo manual requiere decidir las dimensiones, organizar las piezas y revisar cómo encajan. También permite modificar una parte sin depender de que una IA vuelva a interpretar el modelo completo.

<div class="print3d-grid">
<figure class="print3d-media">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/modelado 1 .jpeg' | relative_url }}" alt="Vista trasera de como se diseñó manualmente la articulación de los dedos." onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>IMG-20261018-WA0037.jpeg</code></div>
  <figcaption>"Vista trasera de como se diseñó manualmente la articulación de los dedos."</figcaption>
</figure>
<figure class="print3d-media">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/boceto.jpeg' | relative_url }}" alt="Ensamble de la articulaciones con la mano vista desde arriba" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>image-1792478797677.jpg</code></div>
  <figcaption>"Ensamble de la articulaciones con la mano vista desde arriba."</figcaption>
</figure>
</div>

### 1.2 Ajuste de piezas y ensamble

El diseño no termina con la apariencia exterior. Al integrar varias piezas hay que prestar atención a la **coincidencia de los orificios, el movimiento de las articulaciones y los espacios entre componentes**. La imagen siguiente muestra el modelo desde otro ángulo, lo que ayuda a revisar la posición relativa de las piezas.

<figure class="print3d-media">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/ajustes 3d.jpeg' | relative_url }}" alt="Modelo de la abeja abierta en visor tridimensional" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>image-1792479435068.jpg</code></div>
  <figcaption>Revisión del modelo desde un ángulo distinto en el visor 3D para verificar que queden exactos los cortes.</figcaption>
</figure>

### 1.3 Revisión en visor 3D

Después del modelado, el archivo se visualizó en un visor de modelos STL. Esta etapa permite comprobar la forma general de la figura fuera del entorno del CAD y observar posibles problemas antes de imprimirla.

<figure class="print3d-media">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/Captura de pantalla visor.png' | relative_url }}" alt="Vista de la abeja en un visor STL con modelo azul claro" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>IMG-20261015-WA0096.jpeg</code></div>
  <figcaption>Modelo abierto en un visor de archivos STL antes de su fabricación.</figcaption>
</figure>

### 1.4 Evidencía del proceso de diseño

<figure class="print3d-video">
  <video controls playsinline preload="metadata" poster="{{ '/assets/impresion3d/image-1792478797677.jpg' | relative_url }}" aria-label="Grabación del diseño de la abeja en CAD">
    <source src="{{ '/assets/img/vid mano diseño.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
  <figcaption>Grabación del modelado de la mano robotica en el programa TinkerCAD</figcaption>
</figure>

### 1.5 Impresión 3D y resultado físico

Una vez preparado el diseño, se llevó a una **impresora 3D Creality** y una **Bmabu lab A1**. Las fotografías registran el proceso de impresión y las piezas obtenidas. Como sucede con cualquier pieza impresa, el resultado físico sirve para revisar los ajustes, la definición de los detalles y la unión de las partes.

Se usaron dos softwares diferentes correspondientes para cada impresora para dar los últimos ajustes antes de imprimir y colocar los soportes para las piezas ya que también la intención era comparar dos impresoras diferentes para poder revisar los posibles cambios que hay entre softwares y calidades de impresión. 

Es **importante** que al modelar u obtener un modelo 3D lo tenemos que exportar en formato **stl** para poder ponerlo dentro de los softwares y ya de los softwares lo tenemos que convertir en archivos **Gcode**.

<div class="print3d-grid">
<figure class="print3d-media">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/software bambu.png' | relative_url }}" alt="Software 3D Creality para iniciar con la impresión y colocación de soportes" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>IMG_20261020_152254.jpg</code></div>
  <figcaption>Software 3D de Bmabulab para iniciar con la impresión y colocación de soportes.</figcaption>
</figure>
<figure class="print3d-media">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/software creality mano.png' | relative_url }}" alt="Software 3D Creality para iniciar con la impresión y colocación de soportes" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>IMG-20261020-WA0025.jpeg</code></div>
  <figcaption>Software 3D Creality para iniciar con la impresión y colocación de soportes.</figcaption>
</figure>
</div>

<figure class="print3d-media print3d-wide">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/impresion mano.jpeg' | relative_url }}" alt="Figura blanca de abeja impresa y ensamblada" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>IMG-20261020-WA0027.jpeg</code></div>
  <figcaption>Impresión del mismo archivo en diferente impresora.</figcaption>
</figure>

#### Fotografías adicionales del resultado físico

<div class="print3d-grid print3d-extra-grid">
  <figure class="print3d-media">
    <img loading="lazy" decoding="async" src="{{ '/assets/img/resultado bambu.jpeg' | relative_url }}" alt="Resultado físico de la impresión realizada en Bambu Lab">
    <figcaption>Resultado impresora Bambu Lab</figcaption>
  </figure>
  <figure class="print3d-media">
    <img loading="lazy" decoding="async" src="{{ '/assets/img/resultado creality.jpeg' | relative_url }}" alt="Resultado físico de la impresión realizada en Creality">
    <figcaption>Resultado impresora 3D Creality</figcaption>
  </figure>
</div>

#### Videos del proceso de impresión

<div class="print3d-grid print3d-extra-grid">
  <figure class="print3d-media print3d-video">
    <video controls playsinline preload="metadata">
      <source src="{{ '/assets/img/impresion bambu.mp4' | relative_url }}" type="video/mp4">
      Tu navegador no puede reproducir este video.
    </video>
    <figcaption>Video del proceso de impresión Bambu Lab</figcaption>
  </figure>
  <figure class="print3d-media print3d-video">
    <video controls playsinline preload="metadata">
      <source src="{{ '/assets/img/impresion creality.mp4' | relative_url }}" type="video/mp4">
      Tu navegador no puede reproducir este video.
    </video>
    <figcaption>Video del proceso de impresión 3D Creality</figcaption>
  </figure>
</div>

## 2. Proyecto 2 — Casco de Halo diseñado por IA

Para la segunda figura utilicé una imagen de google donde se mostraba un casco de Halo y lo puse en el programa de https://makerworld.com. En vez de construir manualmente cada elemento de su geometría, el punto de partida fue un resultado producido por la herramienta de IA.

La imagen muestra un modelo del casco visto desde la mitad de la cara y cabeza y con IA, el programa logró reconstruirlo para completar la figura y así acercados mucho a un resultado muy cercano de un modelo completo hecho desde 0.

<figure class="print3d-media print3d-wide">
  <img loading="lazy" decoding="async" src="{{ '/assets/img/ia halo 1.jpeg' | relative_url }}" alt="Render de un gólem de cobre de apariencia cúbica, STL de 48 milímetros, generado con IA" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
  <div class="print3d-missing">Fotografía pendiente de subir: <code>Etapa_5_modelo_completo.png</code></div>
  <figcaption>Modelo generado en el programa makerworld.com.</figcaption>
</figure>

#### Evidencia adicional del casco

<div class="print3d-grid print3d-extra-grid">
  <figure class="print3d-media print3d-video">
    <video controls playsinline preload="metadata">
      <source src="{{ '/assets/img/impresion creality halo.mp4' | relative_url }}" type="video/mp4">
      Tu navegador no puede reproducir este video.
    </video>
    <figcaption>Video del proceso de impresión del casco de Halo.</figcaption>
  </figure>
  <figure class="print3d-media">
    <img loading="lazy" decoding="async" src="{{ '/assets/img/resultado casco.jpeg' | relative_url }}" alt="Resultado físico del casco de Halo" onerror="this.closest('figure').classList.add('print3d-unavailable');this.remove()">
    <div class="print3d-missing">No se pudo cargar la fotografía: <code>assets/img/resultado casco.jpeg</code></div>
    <figcaption>Fotografía del resultado del casco de Halo.</figcaption>
  </figure>
</div>

**Lo que aporta este método:** permite obtener con rapidez una propuesta tridimensional que después puede revisarse, ajustarse y prepararse para fabricación. Sin embargo, generar una figura no garantiza automáticamente que tenga tolerancias adecuadas, articulaciones funcionales o una geometría lista para imprimir.

En este caso, las imágenes compartidas documentan **el modelo digital del casco de Halo**. No hay una fotografía de una impresión física del casco, de modo que no lo presento como una pieza ya fabricada.

## 3. Comparación — IA frente al diseño realizado por mí

| Aspecto | Mano robótica: diseño propio | Casco Halo: modelo con IA |
|:--|:--|:--|
| **Autoría del modelado** | Yo construí el modelo en CAD | La IA generó el modelo base |
| **Punto de partida** | Decisiones manuales sobre formas, componentes y piezas articuladas | Resultado generado a partir de la herramienta de IA |
| **Control geométrico** | Puedo intervenir directamente en medidas y ensambles | Debo inspeccionar y, si hace falta, corregir el resultado |
| **Articulaciones** | Creación de cadenas y uniones modeladas para lograr la articulación del modelado | No se ha documentado un mecanismo articulado |
| **Verificación** | TinkerCAD, visor STL e impresión física | Imagen del modelo STL |
| **Resultado documentado** | Diseño e impresión de la mano robótica | Diseño digital del casco de Halo |

### Lo que aprendí de ambos procesos

**Diseñar por mi cuenta** implicó tomar decisiones y comprobar cómo una pieza se relaciona con otra. Fue un proceso más directo en cuanto al control sobre la geometría, pero también exigió revisar ensambles y preparar las piezas para la fabricación.

**Trabajar con IA** facilitó obtener una propuesta tridimensional sin modelar manualmente toda la figura. La principal diferencia es que un resultado generado necesita validación: una forma que parece correcta en pantalla puede necesitar modificaciones para imprimirse o ensamblarse.

Por eso, la IA puede ser una **herramienta de apoyo al diseño**, pero no reemplaza las decisiones técnicas sobre dimensiones, ajustes, resistencia y fabricación.

## 4. Conclusión

La práctica permitió comparar dos maneras de desarrollar una figura 3D. En la **mano robótica**, el mayor aprendizaje estuvo en el modelado propio, la organización del ensamble y el paso del archivo digital a una pieza física. En el **casco de Halo**, la experiencia consistió en utilizar IA para obtener un modelo tridimensional y reconocer la necesidad de evaluar su geometría antes de fabricar.

Ambos enfoques pueden complementarse: la IA ayuda a explorar formas o acelerar propuestas, mientras que el diseño manual permite ajustar con precisión las piezas cuando se requiere un montaje funcional.

<style>
.print3d-labels{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0 25px}
.print3d-labels span{font-size:.8rem;border:1px solid #bdcdd7;background:#f1f6f8;color:#334c60;padding:5px 11px;border-radius:25px}
.print3d-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px;margin:20px 0}
.print3d-media{max-width:680px;margin:20px auto 28px;text-align:center}
.print3d-grid .print3d-media{margin:0}
.print3d-media.print3d-wide{max-width:760px}
.print3d-media img{display:block;width:100%;max-height:620px;object-fit:contain;border-radius:12px;border:1px solid #d9e2e7;background:#f3f6f8}
.print3d-grid .print3d-media img{max-height:470px}
.print3d-media figcaption,.print3d-video figcaption{font-size:.9rem;color:#5d6d78;line-height:1.55;margin-top:9px}
.print3d-missing{display:none;border:1px dashed #aac0cd;border-radius:10px;min-height:160px;align-items:center;justify-content:center;padding:15px;background:#f5f8fa;color:#536a78}
.print3d-media.print3d-unavailable .print3d-missing{display:flex}
.print3d-video{max-width:800px;margin:22px auto 30px;text-align:center}
.print3d-video video{display:block;width:100%;max-height:520px;border-radius:12px;background:#10151c}
.print3d-extra-grid{margin:16px 0 28px}
.print3d-slot{min-width:0}
.print3d-upload-slot{min-height:210px;padding:22px 16px;border:2px dashed #8eb8c8;border-radius:12px;background:linear-gradient(145deg,#f2fbfd,#e7f4f8);color:#31596a;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:9px;text-align:center}
.print3d-upload-slot small{font-size:.85rem;color:#607985;line-height:1.45}
.print3d-slot-icon{width:42px;height:42px;display:flex;align-items:center;justify-content:center;border-radius:50%;background:#d7eef4;color:#087d98;font-size:1.6rem;font-weight:700}
.print3d-video-slot{background:linear-gradient(145deg,#f4f7fb,#e8edf5);border-color:#9eacc5;color:#40516f}
.print3d-video-slot .print3d-slot-icon{background:#dce4f2;color:#405b8b}
@media(max-width:750px){.print3d-grid{grid-template-columns:1fr}.print3d-grid .print3d-media{max-width:100%}}
</style>
