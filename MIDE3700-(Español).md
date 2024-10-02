Texto adaptado del artículo publicado por [Aidelman (2017)](https://ui.adsabs.harvard.edu/abs/2017BAAA...59...13A/abstract)

# 1. Breve introducción al sistema espectrofotométrico BCD

La construcción de este sistema de clasificación espectral llevó alrededor de 15 años de estudio. Comenzó con la propuesta de caracterizar la discontinuidad (o salto) de Balmer con parámetros observables ([Barbier & Chalonge, 1939](https://ui.adsabs.harvard.edu/abs/1939ApJ....90..627B/abstract)), y recién en 1952 se logró la equivalencia con
los sistemas MK y Yerkes ([Chalonge & Divan, 1952](https://ui.adsabs.harvard.edu/abs/1952AnAp...15..201C/abstract)). A partir de entonces, el tipo espectral y la clase de luminosidad de una estrella más caliente que G0 (y más fría que O9) quedan determinadas por los valores de la altura, _D_, y la posición media, $\lambda_{1}$, que caracterizan su discontinuidad de Balmer (como se muestra en la Figura 1). Poco después, se introdujo un tercer parámetro, también medible, llamado gradiente de color intrínseco $\Phi_{b}^{0}$, relacionado con la temperatura de color del continuo estelar en el rango violeta-azul $(4600 − 4000$ &#8491;, [Chalonge, 1956](https://ui.adsabs.harvard.edu/abs/1956AnAp...19..258C/abstract)$)$. Actualmente este sistema se conoce con el nombre de _Sistema espectrofotométrico de clasificación BCD_. La denominación "BCD" viene de las iniciales de los apellidos de sus creadores: Barbier, Chalonge y Divan.

|![BCD_Sigma_2](https://github.com/user-attachments/assets/d1aa4059-5202-4ad9-ad93-30fe263a3b13)|
|:--:| 
| *Figura 1: Clasificación espectral BCD en función de los parámetros &lambda;<sub>1</sub> − 3700 &#8491;, _D_ y &Phi;<sub>b</sub><sup>0</sup>. Imagen tomada de la página [http://laserstars.org/spectra/BalmerJump.html](http://laserstars.org/spectra/BalmerJump.html).* |

Una vez lograda la equivalencia del sistema BCD con el sistema de clasificación espectral tradicional MK, se construyeron planos de calibración para poder determinar los parámetros fundamentales de las estrellas, estos son: temperatura efectiva, $T_{\rm eff}$, gravedad superficial, $\log(g)$, y magnitudes absolutas visual y bolométrica, $M_{\rm v}$ y $M_{\rm bol}$, respectivamente ([Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract); [Zorec et al., 2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...501..297Z/abstract)). Estas calibraciones consisten en curvas de nivel sobre el plano ($\lambda_{1} − 3700$, _D_) como se muestra en las Figs. 2, 3, 4 y 5, respectivamente.

|![TeffyTE_Zorec_2009](https://github.com/user-attachments/assets/bc3371f4-167e-4007-be92-15138df6759d)|![Logg_Zorec_1986](https://github.com/user-attachments/assets/dc83dc1b-809c-4a56-bdcd-daecf3c309d9)|
|:--:|:--:|
| *Figura 2: Calibración para la temperatura efectiva (panel izquierdo) y para el tipo espectral y clase de luminosidad (panel derecho) dadas por [Zorec et al., 2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...501..297Z/abstract)* | *Figura 3: Calibración para el logaritmo de la gravedad superficial dada por [Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract)* |
|![Mv_Zorec_1986](https://github.com/user-attachments/assets/1a5134aa-3cb4-4806-af0a-76a44e143eef)|![Mbol_Zorec_1986](https://github.com/user-attachments/assets/5c30aaff-cfe9-45e0-8990-27b875c1fe0a)|
| *Figura 4: Calibración para la magnitud visual absoluta dada por [Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract)* | *Figura 5: Calibración para la magnotid bolométrica dada por [Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract)* |

## 1.1. Método BCD aplicado a estrellas normales

Para determinar el tipo espectral y los parámetros fundamentales de una estrella más caliente que G0 (y más fría que O9), primero hay que determinar los valores de los tres parámetros _D_, $\lambda_{1}$ y $\Phi_{b}^{0}$.

### Medición de _D_

La definición dada por Barbier & Chalonge (1939) es la siguiente:

```math
D = \log(F_{+3700} / F_{−3700} )
```

donde $F_{+3700}$ corresponde al punto de intersección entre la extrapolación del continuo de Paschen hasta $\lambda = 3700$ &#8491; y $F_{-3700}$ es el punto al cual converge la envolvente inferior de las líneas de Balmer en $\lambda = 3700$ &#8491;, como se muestra en la Fig. 6. En una estrella normal el punto al cual convergen la envolvente inferior de las líneas de Balmer, la envolvente superior de las mismas y el continuo de Balmer en $\lambda = 3700$ &#8491;, es el mismo y corresponde a la base de la discontinuidad. Por esta razón, las envolventes de las líneas permiten definir el continuo de Balmer en una estrella normal.

Este parámetro está relacionado con la temperatura efectiva de la estrella. La altura máxima corresponde al tipo espectral A2 (Barbier & Chalonge, 1941): para estrellas más frías la altura disminuye porque emiten una menor cantidad de fotones capaces de ionizar el hidrógeno, mientras que para las estrellas más calientes la altura disminuye porque sus fotosferas tienen casi todo el hidrógeno ionizado.

### Medición de &lambda;<sub>1</sub>

Se traza una recta paralela al continuo de Paschen que pase por el punto determinado por $\lambda = 3700$ &#8491; y $\log(F) = \log(F_{-3700}) + D/2$. Luego se traza una curva que corresponda a la envolvente superior de las líneas de Balmer. El valor de $\lambda_{1}$ corresponde a la longitud de onda del punto de intersección entre la recta y la envolvente (ver Fig. 6).

Este parámetro está relacionado con la gravedad efectiva de la estrella. Las estrellas enanas tienen líneas de Balmer más anchas que las gigantes, y como consecuencia, el punto de intersección que determina el valor de $\lambda_{1}$ ocurre a longitudes de onda más grandes en las estrellas enanas.

### Medición de &Phi;

El valor del gradiente de color observado se calcula utilizando la siguiente relación:

```math
\Phi_{ab} = - \dfrac{\ln\left(\dfrac{\lambda^{5}_{a}\,F_{\lambda_{a}}}{\lambda^{5}_{b}\,F_{\lambda_{b}} } \right)}{\dfrac{1}{\lambda_{a}} - \dfrac{1}{\lambda_{b}}}
```
donde $F_{\lambda_{a}}$ y $F_{\lambda_{b}}$ son el flujo observado en las longitudes de onda $\lambda_{a}$ y $\lambda_{b}$, respectivamente.
De acuerdo al rango espectral observado se utiliza la siguiente notación: 

```math
  \begin{array}{ll}
    \Phi_{\rm uv} & \text{para la regi\'on espectral}\; 3200-3700\, &#8491;\\
    \Phi_{\rm rb} & \text{para la regi\'on espectral}\; 4000-6700\, &#8491;\\
    \Phi_{\rm b} & \text{para la regi\'on espectral}\; 4000-4800\, &#8491;\\
    \Phi_{\rm bb} & \text{para la regi\'on espectral}\; 4000-4600\, &#8491;\\
  \end{array}
```

|![BCD_Bnormal](https://github.com/user-attachments/assets/ea053a7d-439d-4383-aee0-de952ea8f879)|
|:--:|
| *Figura 6: Medición de los parámetros D, &lambda;<sub>1</sub> y &Phi; en un espectro de una estrella normal.* |

Una vez determinados los valores de _D_ y $\lambda_{1}$ se utilizan las calibraciones mencionadas previamente para determinar el tipo espectral y los parámetros fundamentales de la estrella. Además como el gradiente de color está relacionado con la absorción del medio interestelar (ya que dicha absorción modifica la pendiente del continuo de Paschen) podemos calcular el exceso de color $E(B − V)$ y la absorción, $A_{\rm v}$ , utilizando las relaciones teóricas descritas en Aidelman et al. (2012), tomando un valor del coeficiente de absorción selectiva $R_{\rm v} = 3.1$:

```math
A_{\mathrm v} = 1.7\,(\Phi_{\mathrm{rb}}-\Phi_{\mathrm{rb}}^{0})
           = 2.1\,(\Phi_{\mathrm b}-\Phi_{\mathrm b}^{0})
           = 2.3\,(\Phi_{\mathrm{bb}}-\Phi_{\mathrm{bb}}^{0})
```

Finalmente si contamos con alguna medición de la magnitud visual aparente, $m_{\rm v}$, se puede calcular el módulo de distancia, $(m_{\rm v} - M_{\rm v})_{0}$.

# 2. Descripción del código MIDE3700

MIDE3700 es el acrónimo de _Medición Interactiva de la Discontinuidad En 3700_. Es un código que permite medir interactivamente los parámetros _D_, $\lambda_{1} - 3700$ &#8491; y $\Phi$ del método BCD. Esta herramienta permite realizar todo el proceso de medición de los parámetros _D_, $\lambda_{1}$, $\Phi$ de manera interactiva y, consecuentemente, determinar los parámetros fundamentales de una estrella (como fue descrito en la [Sec. 1](https://github.com/yaelaidelman/MIDE3700/wiki/_new#1-breve-introducci%C3%B3n-al-sistema-espectrofotom%C3%A9trico-bcd)).

El programa fue desarrollado originalmente en Python v.2.7.3 en 2014 como parte de mi tesis doctoral (escrita en español y disponible en el siguiente enlace: [http://sedici.unlp.edu.ar/handle/10915/54418](http://sedici.unlp.edu.ar/handle/10915/54418)). En 2024 fue actualizado a Python v.3.8 por Valentín Domé.

MIDE3700 trabaja de la siguiente manera. La entrada al programa es un espectro de baja resolución (aproximadamente $4.5$ &#8491; cada dos pixeles o $R \sim 900$) en formato ascii, es decir una tabla $\lambda$, $F_{\lambda}$. Cuando el código se ejecuta, se despliega dicho espectro en una terminal gráfica, sobre la cual se realizan los ajustes de los continuos de Paschen y Blamer, y las envolventes inferior y
superior de las líneas de Balmer. Los continuos se ajustan con una recta y las envolventes con una parábola como se muestra en la Fig. 7. Para realizar dichos ajustes se utiliza el método de mínimos cuadrados utilizando los puntos que el usuario ha seleccionado sobre el espectro.

|![HD-152706_1](https://github.com/user-attachments/assets/a7c5952c-42c7-413d-9f14-dd4ce54e598d)|
|:--:|
| *Figura 7: Ajuste de los continuos de Paschen y Balmer y de las envolventes inferior y superior de las líneas de Balmer. Primera estimación de los valores de _D_, &lambda;<sub>1</sub>, &Phi;<sub>uv</sub> y &Phi;<sub>bb</sub>.* |

Una vez realizados estos ajustes el programa calcula los valores de _D_, $\lambda_{1}$ y $\Phi$ como se describió anteriormente en la [Sec. 1](https://github.com/yaelaidelman/MIDE3700/wiki/_new#1-breve-introducci%C3%B3n-al-sistema-espectrofotom%C3%A9trico-bcd). Luego, calcula la temperatura efectiva, $T_{\rm eff}$ , interpolando entre las dos curvas de nivel entre las cuales se encuentra el punto ($\lambda_{1} − 3700$, _D_), utilizando la calibración dada por [Zorec et al. (2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...501..297Z/abstract), Fig. 3 panel izquierdo).

Posteriormente, se realiza un proceso para mejorar los valores de _D_ y $\lambda_{1}$. Para ello es necesario normalizar el espectro de la estrella dividiéndolo por el espectro de un cuerpo negro normalizado correspondiente al valor de $T_{\rm eff}$ estimado inicialmente. 

El espectro de cuerpo negro lo generamos calculando el flujo emitido por longitud de onda:

```math
B_{\lambda} = \dfrac{C_{1} / \lambda^{5}}{e^{C_{2}/\lambda T} - 1}
```

$C_{1}$ y $C_{2}$ son constantes definidas como:

```math
\begin{array}{l}
C_{1} = 2 \pi h c^{2}\\
C_{2} = hc/k\\
\end{array}
```

donde $k$ es la constante de Boltzmann, $c$ es la velocidad de la luz y $h$ es la constante de Planck. Luego normalizamos el espectro del cuerpo negro. Para ello buscamos el valor máximo del flujo utilizando la ley de Wien: $\lambda_{\rm max} T = 0.28978$ cm K. Entonces, con
el valor de $\lambda_{\rm max}$ se calcula el valor del flujo astrofísico correspondiente, $B_{\rm max}$, y así el flujo normalizado de cuerpo negro es: $B_{\lambda_{\rm nor}} = B_{\lambda} / B_{\rm max}$ . Finalmente dividimos el flujo del espectro de la estrella por el del cuerpo negro normalizado, esto es, $F_{\lambda_{\rm nor}} = F_{\lambda} / B_{\lambda_{\rm nor}}$.

Con el espectro normalizado se vuelven a ajustar los continuos de Paschen y Balmer y la envolvente inferior de la líneas de Balmer, como se muestra en la [Fig. 8](https://github.com/user-attachments/assets/eea9103b-c04d-479a-90da-0ff275b3afda). De este modo mejoramos el valor de _D_. Con el valor mejorado de _D_ volvemos al espectro inicial de la estrella y calculamos nuevamente el valor
de $\lambda_{1} − 3700$ &#8491; (ver [Fig. 9](https://github.com/user-attachments/assets/211e1ddd-9b77-48d9-b0d8-b23b03fecbd9)).

|![HD-152706_2](https://github.com/user-attachments/assets/eea9103b-c04d-479a-90da-0ff275b3afda)|
|:--:|
| *Figura 8: Ajuste de los continuos de Paschen y Balmer y de la envolvente inferior de las líneas de Balmer en el espectro normalizado. Se mejora la estimación del valor de _D_.* |

|![HD-152706_3](https://github.com/user-attachments/assets/211e1ddd-9b77-48d9-b0d8-b23b03fecbd9)|
|:--:|
| *Figura 9: Se mejora la estimación de &lambda;<sub>1</sub>.* |

Con estos valores de _D_ y $\lambda_{1}$ mejorados, el código calcula el tipo espectral, la clase de luminosidad, $T_{\rm eff}$ , $\log(g)$, $M_{\rm v}$, $M_{\rm bol}$ y $\Phi^{0}$ interpolando (o extrapolando en caso de ser necesario) entre las curvas de nivel adecuadas en las calibraciones respectivas.

En el caso de que la estrella tenga una segunda discontinuidad de Balmer, el código calcula el valor del segundo salto, _d_, y el valor del salto total $D = D^{\star} + d$ (ver Fig. 10), donde $D^{\star}$ es el salto producido por la fotosfera estelar. El segundo salto de Balmer puede aparecer en emisión ($d < 0$) o en absorción ($d > 0$), mientras que la primera componente del salto aparece siempre en absorción. Para más detalles sobre la segunda componente del salto de Balmer ver Aidelman et al. (2018) y las citas mencionadas allí.

|![HD2-164865_3](https://github.com/user-attachments/assets/168ccfbd-22d5-4d2d-9b52-ec4a6ab57954)|
|:--:|
| *Figura 10: Espectro con una segunda discontinuidad de Balmer en absorción.* |

## 2.1. Cálculo de errores

El método tiene errores de medición: $\epsilon (D) \lesssim 0.015$ dex, $\epsilon (\lambda_ {1}) \simeq 1$ &#8491; y $\epsilon (\Phi) \simeq 0.01$ $\mu {\rm m}$ (Chalonge & Divan, 1973; Zorec & Briot, 1991). Para calcular la propagación de estos errores en los parámetros fundamentales hacemos lo siguiente. Sea _X_ la magnitud a medir y $X_{0}$ su valor correspondiente al punto $(\lambda_{1} − 3700, D)$ medido, esto es $X_{0} = X(\lambda_{1} , D)$. Luego, calculamos cuatro valores más de _X_ del siguiente modo:

```math
\begin{array}{l}
X_{1} = X(\lambda_{1} + \epsilon (\lambda_{1}), D + \epsilon (D))\\
X_{2} = X(\lambda_{1} - \epsilon (\lambda_{1}), D + \epsilon (D))\\
X_{3} = X(\lambda_{1} + \epsilon (\lambda_{1}), D - \epsilon (D))\\
X_{4} = X(\lambda_{1} - \epsilon (\lambda_{1}), D - \epsilon (D))\\
\end{array}
```

Luego calculamos el apartamiento de estos cuatro valores con respecto al valor de $X_{0}$ , esto es:

```math
\begin{array}{l}
\epsilon (X_{1}) = | X_{1} - X_{0} |\\
\epsilon (X_{2}) = | X_{2} - X_{0} |\\
\epsilon (X_{3}) = | X_{3} - X_{0} |\\
\epsilon (X_{4}) = | X_{4} - X_{0} |\\
\end{array}
```

Finalmente el error en la magnitud, $\epsilon (X_{0})$, es igual a:

```math
\epsilon (X_{0}) = \dfrac{\epsilon(X_{1}) + \epsilon(X_{2}) + \epsilon(X_{3}) + \epsilon(X_{4})}{4}
```

De este modo calculamos $\epsilon (T_{\rm eff})$, $\epsilon (\log g)$, $\epsilon (M_{\rm V})$, $\epsilon (M_{\rm bol})$ y $\epsilon (\Phi_{0})$.
MIDE3700 también calcula el exceso de color, el módulo de distancia y la distancia con sus respectivos errores:

```math
\begin{array}{l}
\epsilon (E(B-V)) = a \sqrt{(\epsilon (\Phi))^{2} + (\epsilon (\Phi_{0}))^{2}}\\
\epsilon ((m_{\rm v} - M_{\rm v})_{0}) = \sqrt{ m_{\rm v}^{2} + [R_{\rm v}  \epsilon (E(B-V))]^{2}}\\
\epsilon (d) = d  \ln(10)\, \epsilon ((m_{\rm v} - M_{\rm v})_{0}) / 5\\
\end{array}
```

donde $a$ es igual a $0.75$, $0.68$ ó $0.54$ según el rango de longitud de onda en que calculamos $\Phi$.

# 3. Cómo usar MIDE3700

## 3.1 Descarga e Instalación

**Paso 1:** Descarga el repositorio.

```
git clone https://github.com/yaelaidelman/MIDE3700
```

Al clonar el repositorio se genera un directorio llamado MIDE3700, dentro del cual encontraremos varios directorios y archivos:

* Los directorios `Modulos`, `Matrices`, `Curvas`, `Curvas_Muestreadas` e `Input` contienen archivos de uso interno del programa.

* En el directorio `Estrellas` debe guardar los archivos ascii de los espectros de las estrellas que desea medir. El nombre del archivo ascii debe ser de la forma `star_id.dat`. Es importante tener en cuenta que los espectros deben estar en baja resolución, $R \sim 900$. Los valores de la altura (_D_) y la posición media ($\lambda_{1}$) del salto de Balmer cambian con la resolución espectral. Para utilizar las calibraciones realizadas por Barbier, Chalonge y Divan es necesario que la resolución espectral sea igual a la resolución con la que ellos trabajaron.

* El directorio `Ajustes` contiene los archivos de salida del programa relacionados con los ajustes realizados para cada estrella. Aquí se almacenan 4 archivos para cada estrella: `star_id.1.png`, `star_id.2.png`, `star_id.3.png` y `star_id.out`. Las extensiones 1, 2 y 3 de los archivos png corresponden a: el primer ajuste (con el que se estima $T_{\rm eff}$), el ajuste realizado en el espectro normalizado por el cuerpo negro y el ajuste final, respectivamente. En el archivo `star_id.out` se almacenan los puntos utilizados para realizar los ajustes y las expresiones de las rectas y parábolas correspondientes a cada ajuste.

* `estrellas.in` es el archivo de entrada al programa. En él se listan los nombres de los archivos ascii sin la extensión .dat (`star_id`) correspondientes a los espectros de las estrellas a medir y el valor de la magnitud visual aparente, $m_{\rm v}$. En el caso en que no se cuente con el dato de la magnitud visual aparente de la estrella, no hay que poner nada (y el programa no podrá calcular la distancia).
* Los archivos de salida del programa son: `BCD.out`, `ParFun.out` y `Dist.out`, que listan los parámetros BCD, los parámetros fundamentales y la distancia, respectivamente, medidos para cada espectro listado en el archivo de entrada `estrellas.in`.


**Paso 2** (opcional): Si es usuario de conda puedes generar un entorno.

```
conda create --name mide3700
conda activate mide3700
```

**Paso 3**: Dirígete al directorio creado.

```
cd MIDE3700
```

**Paso 4**: Instala las librerias de python requeridas.

```
pip install -r requirement.py
```

**Paso 5**: Ejecuta el programa con el siguiente comando:

```
python3 MIDE3700.py
```

Lo primero que hace el programa es cargar todas las curvas que necesita para calcular los parámetros fundamentales. Después despliega el espectro de la estrella para poder hacer todos los ajustes: continuos de Paschen y Balmer y envolventes inferior y superior de las líneas de Balmer. Por último, despliega el espectro con todos los ajustes realizados y pregunta, a través del terminal, si la estrella es más fría que una estrella de tipo A2. La respuesta debe teclearse en la misma terminal. En el siguiente link: [https://youtu.be/QZ2-Hz9hQL0](https://youtu.be/QZ2-Hz9hQL0), se puede ver un video donde se muestra como funciona la versión original de MIDE3700.


## 3.2 Cómo realizar los ajustes sobre el espectro

Cuando se muestra el espectro, el título de la ventana indica qué ajuste hay que hacer. Primero se ajusta el continuo de Paschen, luego el continuo de Balmer, después la envolvente inferior y finalmente la envolvente superior de las líneas de hidrógeno. Los continuos de Paschen y Balmer se ajustan con una línea recta mientras que las envolventes con una parábola. 

* Con el botón izquierdo del ratón se selecciona el punto sobre el espectro más cercano a la posición del cursor. Se graficarán en rojo sobre el espectro. Para realizar el ajuste es necesario seleccionar 3 o más puntos.

* Pulsando la tecla «p» del teclado se selecciona el punto correspondiente a la posición del cursor. Se graficarán en rojo sobre el espectro.

* Pulsando la tecla «a» del teclado realizamos el ajuste, que se representará inmediatamente en el espectro en color verde.

* Si el ajuste no es bueno, se pueden "desactivar" los puntos con el botón derecho del ratón y se graficarán en gris sobre el espectro. Se pueden eligir nuevos puntos con el botón izquierdo del ratón o con la presionando la letra «p». Cada vez que pulsemos la tecla «a» obtendremos un nuevo ajuste. Por cada ajuste realizado aparecerá un botón. Estos botones permitirán seleccionar el mejor ajuste. El ajuste seleccionado queda represando por el botón en color verde, como se muestra en la [Fig. 11](https://github.com/user-attachments/assets/80c587d5-a3e0-4e9e-83d0-26ca22ecb913).

* Una vez estemos satisfechos con el ajuste, pulsaremos la tecla «q» para guardar y pasar al siguiente ajuste.

|![MIDE3700_Ejemplo](https://github.com/user-attachments/assets/80c587d5-a3e0-4e9e-83d0-26ca22ecb913)|
|:--:|
| *Figura 11: Ejemplo del ajuste del continuo de Paschen.* |
