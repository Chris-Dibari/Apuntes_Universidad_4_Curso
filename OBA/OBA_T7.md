<style>
img {
    width: 60% !important; /* Forzamos el tamaño con !important */
    max-width:60% !important;
    display: block;
    margin: 0 auto !important; /* Centrado obligatorio */
}

/* Esto asegura que se aplique al exportar a PDF */
p, li, div, h2, h3 {
    text-align: justify !important;
}
</style>

<!-- Usamos el atributo 'align' que es el único que la vista previa y el PDF respetan a la vez -->
<div align="justify">

## Ecosistemas Marinos. TEMA 7. Modelado de ecosistemas.

**Introducción al modelado ecosistémico**



**Modelo NPZ** = Nutrients-Phytoplancton-Zooplancton.
Es el modelo más simple que puede expresar las relaciones principales en el ecosistema pelágico. Un NPZD incluiría también el compartimiento de detritus y aún seguiría siendo simple. No obstante, tienen su utilidad y, además, son el germen de muchos modelos más complejos.

Diagrama conceptual: expresión de las relaciones fitoplancton-zooplancton y nutrientes orgánicos como núcleo de los procesos biológicos en oceanografía. Son modelos que generalmente se basan en ciclos de nutrientes. Es frecuente que el nutriente elegido sea el N y la biomasa se mida en cantidad de N orgánico por L.

![alt text](<imagenes-4-curso/OBA-7.1.png>)

Definición de las relaciones: Flujos (entrada-salida de N) y cambio en los compartimientos.
- Fitoplancton: Asimilación - mortalidad del fito-grazing.
- Zooplancton: Graxing (* eficiencia de crecimiento) - mortalidad del zoo.
- Nutrientes: Asimilación + (1-eficiencia de crecimiento) * grazing + mortalidad del fito + mortalidad del zoo.

![alt text](<imagenes-4-curso/OBA-7.2.png>)

En nutrientes, la asimilación es negativa, por lo tanto en la fórmula falta el signo menos delante del cociente en el primer término.

**Fito:** el aumento de biomasa con el tiempo.
El crecimiento se asintotiza ($V_m$ = crecimiento máx). La concentración de nutrientes (N) aparece tanto en numerador que denominador, sumados a la cte de semisaturación y arriba multiplicado por P = biomasa del fito.
El término que se resta es la mortalidad del fito por grazing (depredado por zooplancton).
La cte de Ivlev es en realidad un parámetro = cambia de especie en especie, mientras que una cte es cte para todo.

![alt text](<imagenes-4-curso/OBA-7.3.png>)

![alt text](<imagenes-4-curso/OBA-7.4.png>)

### Modelos de Simulación Dinámica: Ejemplo clásico de Narragansett Bay

**Modelado de estuarios**

El modelado de estuarios a nivel Ecosistema reúne en un modelo de procesos acoplados muchos modelos ecofisiológicos. Es en muchas ocasiones un ejercicio heurístico en el que se puede aprender mucho del sistema, su organización e interacciones. Es útil para detectar lagunas en el conocimiento, planificar investigación, analizar tendencias y realizar ensayos científicos o de gestión.
Pero, en algunas ocasiones, no alcanza un valor predictivo absolutamente fiable y termina siendo un esquema cerrado que no da cuenta de potenciales cambios intrínsecos del sistema o de sus cambios a largo plazo.
La elección de un objetivo claro, la simplificación del problema identificando los elementos y procesos más relevantes de manera que no se proponga un supermodelo con innumerables parámetros es necesario para que se gane en predictibilidad y robustez en ese ámbito concreto.
La necesidad de un conocimiento profundo del sistema concreto y sus procesos para lograr buenos modelos de ecosistema, fuerza a una evolución conjunta de los modelos existentes y el avance del conocimiento.

**Pasos para modelado de simulación dinámica de un ecosistema:**

1. Identificación del objetivo y selección de la escala

El nivel de detalle y la elección de los elementos y procesos relevantes, así como el nivel de agregación tienen mucho que ver con la escala y el objetivo del modelo. **Diap 5:** (Kemp et al en Day, 1990). Muestra esa idea y cómo se relaciona también con las escalas y la complejidad en el diseño de observaciones y medidas, así, podemos imaginar estudios de teledetección-SIG, estudios de mayor o menor escala en el campo, experimentos en mesocosmos o experimentos muy controlados en microcosmos, en este caso centrándose cada vez más en las praderas de macrófitos estuáricos.

2. Recopilación de información

Narragansett es un estuario con unos 18 km de ancho en la boca y un prisma mareal de un 13% del volumen medio del estuario y que representa un volumen unas 250 veces mayor que el aportado por el río durante el ciclo de mareas. Es mezclado. Con una salinidad de unos 24 a 32, no hay zonas húmedas importantes conectadas y se considera que la cadena PLANCTÓNICA domina con producción de diatomeas, que son consumidas por copépodos, en su mayoría del género Acartia (clausi y tonsa).
Planctívoros como ctenóforos (Mnemiopsis) y peces clupeidos (Brevoortia) son a su vez consumidos por peces de nivel trófico superior. El bentos está dominado por bivalvos y poliquetos. El modelo se diseñó para simular ciclos estacionales.

![alt text](<imagenes-4-curso/OBA-7.5.png>)

La red trófica del estuario era mucho más compleja, pero para la elección de parámetros y la primera definición simplificada tuvieron que elegir los organismos que explicaban la mayor parte del flujo de energía. No olvidemos que el retrato matemático de una especie o conjunto de ellas reside en la elección de los parámetros de los modelos ecofisiológicos de proceso.

3. Organización de la información en un Diagrama conceptual
4. Identificación y simulación de Variables forzantes o externas
5. Identificación y formulación de flujos de entrada y salida que definen las Variables de Estado
6. Selección de Ecuaciones o modelos de proceso
7. Propuesta de Parámetros y proceso de calibración

Como un ejemplo complementario a los modelos de marisma, el modelo de Narragansett Bay, un clásico de la Ecología, fue desarrollado finalmente para simular el flujo de energía en el sistema planctónico, al ser un estuario en el que esta fracción domina. Realizar un modelo detallado que recree toda la complejidad de las redes tróficas estuáricas es una tarea ardua y probablemente solo con valor heurístico.

![alt text](<imagenes-4-curso/OBA-7.6.png>)

Variables de estado: nutrientes, zoo, fito, benthos..
Variables externas: sol, marea, inputs advectivos (no dependen de lo que hay dentro, no se calcula con biomasa etc).

En la naturaleza, todas las variables están continuamente cambiando. Hay que encontrar fórmulas acopladas que integren todas estas regulaciones.

![alt text](<imagenes-4-curso/OBA-7.7.png>)







</div>