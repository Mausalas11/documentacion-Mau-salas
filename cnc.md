---
layout: default
title: Proyecto CNC 
nav_order: 8
---

## CNC con lápiz 3D

# Introducción

Para este proyecto mi equipo (Leonardo García, Yeferson Vega, Sara Moncada y Fernanda) decidimos hacer algo diferente e hicimos la construcción de una **CNC de tres ejes (X, Y y Z)**. La propuesta parte de una estructura de perfiles de aluminio y mecanismos de desplazamiento que permiten controlar la posición de una herramienta.

La principal modificación respecto de una CNC de dibujo convencional será **adaptar un lápiz 3D** en lugar de un lápiz común de grafito. Así, en vez de trazar únicamente sobre una superficie, la herramienta depositará filamento siguiendo una trayectoria programada para formar capas sucesivas.

La arquitectura se toma como referencia del siguiente trabajo:

[Referencia CNC — Huber Girón](https://hubergiron.github.io/cnc/)

<div class="cnc-section-note"><strong>Estado actual:</strong> se dispone de evidencias del diseño de piezas, preparación de perfiles, soportes y montaje de la estructura. La adaptación definitiva del lápiz 3D, la configuración de control y las pruebas completas de impresión se documentarán cuando se realicen.</div>

## 1. Arquitectura de la CNC

La máquina está planteada con **tres movimientos lineales independientes**, que después se coordinan mediante instrucciones de control:

| Eje | Movimiento | Función |
|:--|:--|:--|
| **X** | Horizontal | Desplazar la herramienta lateralmente |
| **Y** | Hacia adelante y atrás | Recorrer la profundidad del área de trabajo |
| **Z** | Vertical | Subir o bajar la herramienta respecto de la superficie |

Los ejes **X e Y** permitirán seguir el contorno de una figura. El eje **Z** se utilizará para separar la herramienta de la superficie y, en la aplicación propuesta, incrementar la altura entre capas.

<div class="cnc-workflow">
  <div><strong>Diseño digital</strong><span>Geometría y trayectoria</span></div>
  <div><strong>Movimiento XYZ</strong><span>Transmisión mecánica</span></div>
  <div><strong>Lápiz 3D</strong><span>Depósito de filamento</span></div>
</div>

### Revisión del diseño 3D

El uso de modelos y archivos **STL** ayuda a visualizar soportes, perforaciones, rebajes y zonas de ensamble antes de fabricar una pieza. La siguiente imagen corresponde a la visualización de un componente en un visor 3D; no representa por sí sola una prueba de impresión terminada.

## 3D
<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(17).jpeg' | relative_url }}" alt="Modelado" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
</figure>
<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(16).jpeg' | relative_url }}" alt="Modelado" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
</figure>
<figure class="cnc-photo">
<div class="placeholder"><strong>Fotografía pendiente de agregar</strong><span>Falta CNC(15).jpeg en assets/images</span></div>
<figcaption>Proceso y diseño.</figcaption>
</figure>

## 2. Materiales y componentes

Los materiales previstos para el proyecto se agrupan en tres categorías:

| Categoría | Componentes |
|:--|:--|
| **Electrónica y control** | Arduino UNO, CNC Shield V3, drivers A4988, motores paso a paso NEMA 17, fuente de alimentación y cable USB |
| **Mecánica** | Perfil de aluminio 2020, banda dentada GT2, poleas, husillo, piñón y cremallera, rodamientos, guías, soportes, tornillos y uniones |
| **Herramienta y fabricación** | Computadora, lápiz 3D, filamento, modelos STL y componentes impresos en 3D |

Esta lista describe el **sistema planeado**. Las fotografías disponibles documentan algunos de los elementos mecánicos; no se considera comprobada la instalación de todos los componentes electrónicos hasta disponer de evidencia de su montaje.

### Preparación de materiales

Los perfiles deben cortarse y ajustarse antes del ensamble. La precisión de las longitudes y la calidad de las uniones influyen en la alineación del bastidor y en el recorrido de sus carros.

<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(5).jpeg' | relative_url }}" alt="Persona trabajando en el corte de un perfil de aluminio en el taller" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<figcaption>Preparación de un perfil de aluminio durante la fabricación de la estructura.</figcaption>
</figure>

### Materiales pendientes de fotografiar

Se añadirán imágenes individuales del Arduino UNO, la CNC Shield V3, los drivers, los motores y el lápiz 3D, cuando estén disponibles.

## 3. Sistema mecánico

Los motores **NEMA 17** generan movimiento rotativo. Para convertirlo en desplazamiento lineal, se emplean transmisiones mecánicas y elementos de guiado. Siguiendo la arquitectura de referencia indicada para el proyecto, se propone:

- **Eje X — banda dentada GT2:** transmite el movimiento hacia el carro y resulta útil para desplazamientos relativamente rápidos.
- **Eje Y — husillo:** transforma el giro en avance lineal, con una relación de movimiento determinada por el paso del husillo.
- **Eje Z — piñón y cremallera:** se plantea para subir y bajar la herramienta.

Es importante distinguir ambos conceptos: **las guías** restringen la trayectoria y dan soporte; **las transmisiones** producen el avance. La correspondencia exacta de cada mecanismo con su eje se verificará durante el armado completo.

### Base y estructura de aluminio

La estructura utiliza perfiles de aluminio, con un diseño modular que facilita desmontar componentes y corregir su posición. La base debe mantener la geometría del conjunto para evitar esfuerzos indebidos sobre los carros y mecanismos de avance.

<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC.jpeg' | relative_url }}" alt="Persona trabajando en el corte de un perfil de aluminio en el taller" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
</figure>

### Soportes y rodamientos

Los rodamientos y soportes fijan la posición de las piezas giratorias. Su alineación es importante para evitar rozamientos y pérdidas de movimiento durante las pruebas.



<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(2).jpeg' | relative_url }}" alt="Persona trabajando en el corte de un perfil de aluminio en el taller" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
</figure>

# Conjunto de sujeción y apoyo mecánico instalado sobre un perfil estructural.


### Carro móvil y ruedas

El conjunto de ruedas permite guiar el carro sobre un perfil. Se deberán comprobar la separación, el contacto y la holgura de los componentes para que el desplazamiento sea uniforme.


<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(10).jpeg' | relative_url }}" alt="Persona trabajando en el corte de un perfil de aluminio en el taller" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
</figure>

# Detalle del sistema de ruedas y de la pieza de soporte del carro móvil.


## 4. Diseño y fabricación de piezas en 3D

Para integrar los mecanismos se necesitan soportes y adaptadores diseñados según el espacio y las perforaciones disponibles. La impresión 3D permite fabricar estas piezas y modificar su geometría si el primer ajuste no resulta adecuado.

La imagen muestra la preparación de un archivo en una impresora **Creality**. Documenta el proceso de fabricación digital, no necesariamente la finalización exitosa de esa impresión.

<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(14).jpeg' | relative_url }}" alt="Persona trabajando en el corte de un perfil de aluminio en el taller" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
</figure>

# Archivo de una pieza mecánica preparado en la impresora 3D.

## 5. Adaptación del lápiz 3D

La modificación central del proyecto consiste en **sustituir el lápiz convencional por un lápiz 3D sujeto al eje Z**. El soporte deberá mantener la herramienta estable y permitir que la punta alcance la superficie de trabajo sin interferir con los demás componentes.

A diferencia de un lápiz ordinario, el lápiz 3D **deposita filamento**. Por ello será necesario relacionar la velocidad de avance de X e Y con la velocidad de salida del material, la altura de la punta y el tiempo de enfriamiento.

Como punto de partida, se propone una **altura de capa de aproximadamente 1 mm**. Al terminar la trayectoria de una capa, el eje Z subiría esa distancia antes de comenzar la siguiente. Este valor es una **meta inicial de prueba**, no un parámetro validado: puede necesitar ajustes según el lápiz, el tipo de filamento y el diámetro del material depositado.

### Modelo digital asociado al soporte del lápiz 3D

La siguiente imagen muestra un modelo tridimensional adicional compartido para la etapa de adaptación de la herramienta. Esta referencia visual permite estudiar su geometría antes de decidir cómo fijar el lápiz 3D al carro del eje Z. **Todavía se requiere comprobar el ajuste con las dimensiones reales del lápiz y del soporte.**

<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(17).jpeg' | relative_url }}" alt="Modelo tridimensional en visor digital compartido para el desarrollo de la sujeción del lápiz 3D" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><span>image-1794968722488.jpg</span></div>
<figcaption>Referencia digital del diseño asociado a la adaptación de la herramienta. El soporte definitivo se validará sobre la máquina.</figcaption>
</figure>

### Ensamble de la estructura superior

La siguiente imagen presenta el estado de uno de los montajes realizados: perfiles verticales, travesaño, ruedas de guiado y un motor paso a paso. La integración definitiva del lápiz 3D y la conexión del sistema de control permanecen por documentar.

<figure class="cnc-photo">
<img src="{{ '/assets/images/CNC(2).jpeg' | relative_url }}" alt="Estructura CNC con motor paso a paso y carro superior de ruedas" loading="lazy" decoding="async" onerror="this.closest('figure').classList.add('missing');this.remove()">
<div class="placeholder"><strong>Fotografía pendiente de subir</strong><span>cnc-07-ensamble-actual.jpg</span></div>
<figcaption>Vista del ensamble mecánico en una de sus etapas más avanzadas.</figcaption>
</figure>

## 6. Hardware y conexiones

Para controlar los tres ejes se plantea utilizar un **Arduino UNO**, una **CNC Shield V3**, **drivers A4988** y motores **NEMA 17**.

- **Arduino UNO:** ejecutará el firmware que interpreta las órdenes de movimiento.
- **CNC Shield V3:** permitirá instalar los drivers y conectar los motores de los ejes X, Y y Z.
- **Drivers A4988:** controlarán las señales de paso y dirección, además de permitir seleccionar microstepping.
- **Motores NEMA 17:** producirán el giro de los mecanismos de transmisión.
- **Fuente externa:** alimentará los motores; el cable USB se utilizará para programar y establecer comunicación con la computadora.

Antes de energizar el equipo se deberá comprobar el cableado, ajustar la limitación de corriente de los A4988 conforme al motor utilizado y verificar la alimentación adecuada de los distintos componentes.

## 7. Software

El sistema de control se desarrollará mediante **Arduino IDE, GRBL 1.1 y OpenBuilds CONTROL**.

### 7.1 Arduino IDE

Arduino IDE sirve para cargar el firmware en el Arduino UNO. El procedimiento previsto es:

1. Conectar el Arduino a la computadora con el cable USB.
2. Seleccionar la placa **Arduino UNO** y el puerto correspondiente.
3. Instalar GRBL en la versión que se utilizará.
4. Abrir el ejemplo de carga, normalmente **Archivo → Ejemplos → grbl → GrblUpload**, y cargarlo en la placa.

Este procedimiento se completará y documentará cuando se verifique la comunicación real con la CNC.

### 7.2 GRBL 1.1

**GRBL** es el firmware que recibe comandos **G-code** y genera las señales necesarias para accionar los motores paso a paso.

Entre los parámetros que será necesario configurar están los **pasos por milímetro**, la velocidad máxima y la aceleración de cada eje. Estos valores dependen del motor, el microstepping y las dimensiones de las transmisiones; no se deben copiar sin comprobarlos en el prototipo.

### 7.3 OpenBuilds CONTROL

**OpenBuilds CONTROL** permitirá comunicarse con la máquina para:

- Establecer conexión con el Arduino y GRBL.
- Mover manualmente los ejes X, Y y Z.
- Comprobar el sentido y el recorrido de los motores.
- Ajustar parámetros de funcionamiento.
- Cargar y ejecutar archivos G-code con las trayectorias previstas.

Antes de ejecutar una figura completa se harán desplazamientos cortos de prueba, con la herramienta retirada o asegurada, para verificar que los movimientos sean correctos.

## 8. Pruebas y resultados pendientes

Las fotografías muestran avances concretos en la **fabricación y el ensamble mecánico**, pero no bastan para afirmar que el control automático o la impresión multicapa ya se hayan completado.

Los siguientes pasos serán:

1. Verificar el alineamiento de perfiles, guías y soportes.
2. Revisar el movimiento de los carros y la transmisión de cada eje.
3. Conectar y probar los motores con la CNC Shield y los drivers.
4. Configurar GRBL y validar desplazamientos conocidos.
5. Instalar el lápiz 3D, ajustar la altura de la punta y realizar trayectorias simples.
6. Evaluar el depósito de filamento y ajustar la separación entre capas.
7. Registrar resultados y agregar fotografías de las pruebas.

## Conclusión provisional

La construcción de esta CNC permite relacionar **diseño mecánico, fabricación digital, electrónica de control y programación** en un mismo proyecto. Los avances actuales muestran el paso de los modelos y los materiales a una estructura física con soportes, ruedas, transmisión y elementos impresos en 3D.

El siguiente objetivo será integrar el control de los tres ejes y adaptar el lápiz 3D para formar figuras mediante trayectorias y capas de filamento. Los resultados de funcionamiento se añadirán una vez que se hayan probado.

**Área:** Ingeniería en Mecatrónica · diseño mecánico · electrónica · impresión 3D  
**Estado:** proyecto en desarrollo.


## Resultado final

A continuación se presenta el video del resultado final del proyecto CNC.

<div class="cnc-video">
  <video controls playsinline preload="metadata">
    <source src="{{ '/assets/videos/438b8afd-4968-435a-89be-f6b2ffc48569.mov' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
</div>

<style>
.cnc-tags{display:flex;flex-wrap:wrap;gap:9px;margin:12px 0 24px}
.cnc-tags span{font-size:.81rem;padding:5px 11px;border:1px solid #bed0d7;border-radius:50px;background:#eef4f6;color:#46616a}
.cnc-photo{max-width:610px;width:100%;margin:18px auto 30px;text-align:center}
.cnc-photo.wide{max-width:900px}
.cnc-photo img{display:block;width:100%;height:auto;object-fit:contain;max-height:800px;background:#edf2f4;border:1px solid #d7e0e5;border-radius:12px}
.cnc-photo figcaption{font-size:.92rem;line-height:1.55;color:#53636d;margin:9px auto}
.cnc-photo .placeholder{display:none;min-height:175px;padding:30px 14px;box-sizing:border-box;background:#f4f8fa;border:1px dashed #aac0ca;border-radius:12px;color:#486473;flex-direction:column;justify-content:center;gap:8px}
.cnc-photo.missing .placeholder{display:flex}
.cnc-photo .placeholder strong{font-size:1rem}
.cnc-photo .placeholder span{font:12px monospace;overflow-wrap:anywhere}
.cnc-next{background:#f4f8fa;border-left:3px solid #7898a8;padding:15px 18px;border-radius:6px;margin:18px 0}
@media(max-width:650px){.cnc-photo img{max-height:none}.cnc-tags span{font-size:.75rem}}

.cnc-section-note{padding:15px 17px;border-left:3px solid #7e9ba7;background:#f3f8fa;border-radius:6px;margin:18px 0}
.cnc-steps{counter-reset:cnc-step}
.cnc-workflow{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,165px),1fr));gap:10px;margin:15px 0 24px}
.cnc-workflow div{padding:13px 15px;border:1px solid #cbd9df;border-radius:8px;background:#f4f8fa}
.cnc-workflow strong{display:block;color:#354d5a;margin-bottom:4px}
.cnc-workflow span{font-size:.85rem;color:#55656f}

.cnc-video{max-width:900px;width:100%;margin:18px auto 30px}
.cnc-video video{display:block;width:100%;height:auto;max-height:620px;background:#111;border:1px solid #d7e0e5;border-radius:12px}
@media(max-width:650px){.cnc-video video{max-height:none}}
</style>
