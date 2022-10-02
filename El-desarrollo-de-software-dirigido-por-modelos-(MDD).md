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

![Imagen1](http://www.scielo.org.co/img/revistas/dyna/v81n184/v81n184a25fig01.gif)

Las transformaciones MDD son siempre ejecutadas por herramientas, la propuesta que propone MDD es que las transformaciones entre modelos (por ejemplo, de un PIM a PSMs) sean automatizadas 

En la Figura que se muestra a continuación se puede visualizar los pasos principales en el MDD.

![Imagen2](https://www.researchgate.net/profile/Yois-Pascuas-2/publication/319972990/figure/fig1/AS:631672471048214@1527613861174/Pasos-en-el-proceso-del-desarrollo-del-MDD.png)

## Orígenes de MDD

MDD es la evolución natural de la ingeniería de software basada en modelos enriquecida mediante el agregado de transformaciones automáticas entre modelos. Por su parte, la técnica de transformaciones sucesivas tampoco es algo novedoso.

MDD Es más amplio pues ofrece la posibilidad de transformar modelos escritos en distintos lenguajes (por ejemplo, podemos transformar un modelo escrito en UML en otro modelo escrito en notación Entidad-Relación). 

## Beneficios de MDD

El desarrollo de software dirigido por modelos permite mejorar las prácticas corrientes de desarrollo de software. Las ventajas de MDD son las siguientes:

Incremento en la productividad: MDD reduce los costos de desarrollo de software mediante la generación automática del código y otros artefactos a partir de los modelos, lo cual incrementa la productividad de los desarrolladores. Notemos que deberíamos sumar el costo de desarrollar (o comprar) transformaciones, pero es esperable que este costo se amortice mediante el re-uso de dichas transformaciones.

Adaptación a los cambios tecnológicos: el progreso de la tecnología hace que los componentes de software se vuelvan obsoletos rápidamente. MDD ayuda a solucionar este problema a través de una arquitectura fácil de mantener donde los cambios se implementan rápida y consistentemente, habilitando una migración eficiente de los componentes hacia las nuevas tecnologías. Los modelos de alto nivel están libres de detalles de la implementación, lo cual facilita la adaptación a los cambios que pueda sufrir la plataforma tecnológica subyacente o la arquitectura de implementación.
