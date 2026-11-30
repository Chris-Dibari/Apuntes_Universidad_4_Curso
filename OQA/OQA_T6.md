<style>
img {
    width: 50% !important; /* Forzamos el tamaño con !important */
    max-width:50% !important;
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

##  Oceanografía Química Aplicada - TEMA 6. Acoplamiento biogeoquímico en el Atlántico Norte.

![alt text](<imagenes-4-curso/captu-oqa-6.1.png>)

3300 millas con 15 estaciones.

### Ocean Data View

Variable experimentales de partida: CTD 
- t, s, fluorescencia y P
- Nutrientes;
- $pH_T$ espectofotométrico;
- Alcalinidad total;
- Oxígeno disuelto.

1. Identificación de masas de agua -> diagramas T-S y gráfica de perfiles verticales.
2. Interpretación biogeoquímica de la sección.
3. Análisis de clorofila.

**Parte I:** Se utiliza un perfil vertical:

![alt text](<imagenes-4-curso/captu-oqa-6.2.png>)

- Calcule la AOU utilizando la ecuación de Weiss:

![alt text](<imagenes-4-curso/captu-oqa-6.3.png>)

- Represente y explique las variaciones verticales de la temperatura, salinidad, concentración deoxígeno, AOU, flourescencia y turbidez.
- Calcule la temperatura potencial y realice un diagrama T-S en esta estación. Identifique y marque sobre el diagrama las 4 principales masas de agua que observe.

---

Vamos a abrir el fichero "CTD 8 ODV.xls" con ODV.

Calculamos la T (K), luego calculamos el LN mediante la ecuación de Weiss y seguidamente la $C^*$ aplicando exponencial.
La AOU se calcula como la solubilidad ($C^*$) - oxígeno.
Copiamos la columna de AOU y pegamos como valaores, de esta forma podemos eliminar las columnas de T, $C^*$ puesto que solo nos sirve la. AOU.
Se procede exportando el archivo en txt para importarlo en ODV.

En ODV: File > New > Seleccionar archivo.txt (no hace falta cambiar nada de las opciones por defecto).
Una vez obtenido el mapa: import > ODV Spreadsheet > Seleccionamos el archivo y miremos que las variables estén bien acopladas.

---

**Parte II:** utilizando la sección: Interpretación biogeoquímica de la sección

- Que factores explican las variaciones de AOU y nutrientes en la sección?
- Que nutriente limita la PP en aguas superficiales?
- Explicar la distribución vertical de alcalinitad, DIC y pH. Como cambia especiación del C con la profundidad? Que evidencias existen de la bomba de C? (valores más pequeños arriba y más grandes abajo) Como varía el grado de saturación de $CaCO_3$ (disminuye con h).

Se importa en ODV el fichero en .txt: Roseta profunda datos ODV
Fichero ODV -> Ultimo-seminario-ODV-3011

Comparación entre las gráficas realizadas: variables.

![alt text](imagenes-4-curso/sem-m1.gif)

![alt text](imagenes-4-curso/sem-m2.gif)

![alt text](imagenes-4-curso/sem-m3.gif)

![alt text](imagenes-4-curso/sem-m4.gif)

![alt text](imagenes-4-curso/sem-m5.gif)

![alt text](imagenes-4-curso/sem-m6.gif)

![alt text](imagenes-4-curso/sem-m7.gif)

![alt text](imagenes-4-curso/sem-m8.gif)

![alt text](imagenes-4-curso/sem-m9.gif)

**Factores que explican las variaciones de AOU y nutrientes en la sección?**

T y S => termoclina bastante establecida. Los máx de nitrato y fosfato aparecen debajo de la termoclina (compuestos ligado a la MOP).
El silicato tiene comportamiento diferente (crece hasta el fondo). Aumento debido a la retroalimentación de aguas frías de altas latitudes.
Fluorescencia => se ve muy poca radiación (pequeña mancha roja => afloramiento de las Azores).
Como afecta la lamina superficial a la distribución de nutrientes? no hay nutrientes en las aguas superficiales -> perfil nutriente. Aumento tanto de concentración de nutrientes como AOU en zona de la termoclina. Desplazandonos hacia la derecha, la concentración de nutrientes aumenta -> ver indicios de afloramiento.

---

**Nutriente limitante:** 

Me interesa localizar en la gráfica de N/P la relación de Redfield (valores por encima y por debajo de esta relación).
Claramente inferior a 16 hasta que se pase el afloramiento de las Azores. La parte izq -> relación N/P < 16. Por tanto, el nutriente limitante es N (si fuera > 16 el limitante sería el P). Donde se produce la zona de afloramiento, la relación es muy próxima a 16 y no se sabe claramente si algún nutriente actúa como limitante.

![alt text](imagenes-4-curso/sem-m10.gif)

**Tercer punto:**

![alt text](imagenes-4-curso/sem-m11.gif)

Los valores tan elevados en la zona superficiales puede deberse a la fotosíntesis (consume nitrato y aumenta la alcalinidad total). En la parte del afloramiento hay una disminución de alcalinidad (zona derecha de la gráfica). Utilizando la AT no hay evidencias del transporte de C.

Teniendo en cuenta el DIC: Se retira de las aguas superficiales -> evidencias de transporte de C mediante el estudio del DIC.

![alt text](imagenes-4-curso/sem-m12.gif)

**Como cambia especiación del C con la profundidad?**

![alt text](imagenes-4-curso/sem-m13.gif)

![alt text](imagenes-4-curso/sem-m14.gif)

![alt text](imagenes-4-curso/sem-m15.gif)

Se han tenido en cuenta también las gráficas de AT y el DIC.
Zona de termoclina -> mayor valor de $CO_2$ y mayor consumo de $O_2$.

Grado de saturación va disminuyendo con la profundidad. Se dibuja un contorno de 1 (omega, solubilidad del Carbonato cálcico).
Hasta 4000m de profundidad son estables, más abajo tienden a disolverse como indica la gráfica.

![alt text](imagenes-4-curso/sem-m16.gif)

![alt text](imagenes-4-curso/sem-m17.gif)

Como esperado, la isolinea de Ar se confirma más superficial.

