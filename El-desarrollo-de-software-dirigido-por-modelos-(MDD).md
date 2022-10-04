# ****Ciclo de vida dirigido por modelos****

Este ciclo de vida es similar al ciclo de vida tradicional, se identifican las mismas fases. Una de las mayores diferencias
está en el tipo de los artefactos que se crean durante el proceso de desarrollo. Los artefactos son modelos formales, es decir, modelos que 
pueden ser comprendidos por una computadora. (MDD: Model Driven software Development)

## MDD identifica distintos tipos de modelos:

* PIM: Platform Independent Model
* PSM: Platform Specific Model
* CIM: Computational Independent Model
* IM: Implementation Model

En el proceso de desarrollo de software tradicional la transformacion del modelo a codigo es hecho con intervencion humana.  Muchas herramientas pueden generar codigo a partir del modelo.   Las transformaciones MDD son siempre ejecutadas por herramientas, En la Figura 1 se muestra gráficamente el ciclo de vida del desarrollo de software dirigido por modelos.

![Imagen1](https://github.com/wasanchez81/wiki-clase01/blob/main/imagen1_MDD.png)

Las transformaciones MDD son siempre ejecutadas por herramientas, la propuesta que propone MDD es que las transformaciones entre modelos (por ejemplo, de un PIM a PSMs) sean automatizadas 

En la Figura que se muestra a continuación se puede visualizar los pasos principales en el MDD.

![Imagen2](https://github.com/wasanchez81/wiki-clase01/blob/main/imagen2_MDD.png)


## Orígenes de MDD

MDD es la evolución natural de la ingeniería de software basada en modelos enriquecida mediante el agregado de transformaciones automáticas entre modelos. Por su parte, la técnica de transformaciones sucesivas tampoco es algo novedoso.

MDD Es más amplio pues ofrece la posibilidad de transformar modelos escritos en distintos lenguajes (por ejemplo, podemos transformar un modelo escrito en UML en otro modelo escrito en notación Entidad-Relación). 

## Beneficios de MDD

El desarrollo de software dirigido por modelos permite mejorar las prácticas corrientes de desarrollo de software. Las ventajas de MDD son las siguientes:

**Incremento en la productividad:** MDD reduce los costos de desarrollo de software mediante la generación automática del código y otros artefactos a partir de los modelos, lo cual incrementa la productividad de los desarrolladores. Notemos que deberíamos sumar el costo de desarrollar (o comprar) transformaciones, pero es esperable que este costo se amortice mediante el re-uso de dichas transformaciones.

**Adaptación a los cambios tecnológicos:** El progreso de la tecnología hace que los componentes de software se vuelvan obsoletos rápidamente. MDD ayuda a solucionar este problema a través de una arquitectura fácil de mantener donde los cambios se implementan rápida y consistentemente, habilitando una migración eficiente de los componentes hacia las nuevas tecnologías. Los modelos de alto nivel están libres de detalles de la implementación, lo cual facilita la adaptación a los cambios que pueda sufrir la plataforma tecnológica subyacente o la arquitectura de implementación.  

**Adaptación a los cambios en los requisitos:** Poder adaptarse a los cambios es un requerimiento clave para los negocios, y los sistemas informáticos deben ser capaces de soportarlos. Cuando usamos un proceso MDD, agregar o modificar una funcionalidad de negocios es una tarea bastante sencilla, ya que el trabajo de automatización ya está hecho. Cuando agregamos una nueva función, sólo necesitamos desarrollar el modelo específico para esa nueva función. 

**Consistencia:** La aplicación manual de las prácticas de codificación y diseño es una tarea propensa a errores. A través de la automatización MDD favorece la generación consistente de los artefactos. 

**Re-uso:** En MDD se invierte en el desarrollo de modelos y transformaciones. Esta inversión se va amortizando a medida que los modelos y las transformaciones son re-usados. Por otra parte, el re-uso de artefactos ya probados incrementa la confianza en el desarrollo de nuevas funcionalidades y reduce los riesgos ya que los temas técnicos han sido previamente resueltos.

**Mejoras en la comunicación con los usuarios:** los modelos omiten detalles de implementación que no son relevantes para entender el comportamiento lógico del sistema. Por ello, los modelos están más cerca del dominio del problema, reduciendo la brecha semántica entre los conceptos que son entendidos por los usuarios y el lenguaje en el cual se expresa la solución. Esta mejora en la comunicación influye favorablemente en la producción de software mejor alineado con los objetivos de sus usuarios.

**Mejoras en la comunicación entre los desarrolladores:** los modelos facilitan el entendimiento del sistema por parte de los distintos desarrolladores. Esto da origen a discusiones más productivas y permite mejorar los diseños. Además, el hecho de que los modelos son parte del sistema y no sólo documentación, hace que los modelos siempre permanezcan actualizados y confiables.

**Captura de la experiencia:** las organizaciones y los proyectos frecuentemente dependen de expertos clave quienes toman las decisiones respecto al sistema. Al capturar su experiencia en los modelos y en las transformaciones, otros miembros del equipo pueden aprovecharla sin requerir su presencia.  Además, este conocimiento se mantiene aún cuando los expertos se alejen de la organización.

**Los modelos son productos de larga duración:** en MDD los modelos son productos importantes que capturan lo que el sistema informático de la organización hace. Los modelos de alto nivel son resistentes a los cambios a nivel plataforma y sólo sufren cambios cuando lo hacen los requisitos del negocio.

**Posibilidad de demorar las decisiones tecnológicas:** cuando aplicamos MDD, las primeras etapas del desarrollo se focalizan en las actividades de modelado. Esto significa que es posible demorar la elección de una plataforma tecnológica específica o una versión de producto hasta más adelante cuando se disponga de información que permita realizar una elección más adecuada.

