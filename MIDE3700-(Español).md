Texto adaptado del artículo publicado por [Aidelman (2017)](https://ui.adsabs.harvard.edu/abs/2017BAAA...59...13A/abstract)

# 1. Breve introducción al sistema espectrofotométrico BCD

La construcción de este sistema de clasificación espectral llevó alrededor de 15 años de estudio. Comenzó con la propuesta de caracterizar la discontinuidad (o salto) de Balmer con parámetros observables ([Barbier & Chalonge, 1939](https://ui.adsabs.harvard.edu/abs/1939ApJ....90..627B/abstract)), y recién en 1952 se logró la equivalencia con
los sistemas MK y Yerkes ([Chalonge & Divan, 1952](https://ui.adsabs.harvard.edu/abs/1952AnAp...15..201C/abstract)). A partir de entonces, el tipo espectral y la clase de luminosidad de una estrella más caliente que G0 (y más fría que O9) quedan determinadas por los valores de la altura, _D_, y la posición media, $\lambda_{1}$, que caracterizan su discontinuidad de Balmer (como se muestra en la Figura 1). Poco después, se introdujo un tercer parámetro, también medible, llamado gradiente de color intrínseco $\Phi_{b}^{0}$, relacionado con la temperatura de color del continuo estelar en el rango violeta-azul ($4600 − 4000$ &#8491;, [Chalonge, 1956](https://ui.adsabs.harvard.edu/abs/1956AnAp...19..258C/abstract)). Actualmente este sistema se conoce con el nombre de _Sistema espectrofotométrico de clasificación BCD_. La denominación "BCD" viene de las iniciales de los apellidos de sus creadores: Barbier, Chalonge y Divan.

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
superior de las líneas de Balmer. Los continuos se ajustan con una recta y las envolventes con una parábola. Para realizar dichos ajustes se utiliza el método de mínimos cuadrados utilizando los puntos que el usuario ha seleccionado sobre el espectro.

 
