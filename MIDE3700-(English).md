Adapted text from the article published by [Aidelman (2017)](https://ui.adsabs.harvard.edu/abs/2017BAAA...59...13A/abstract)

# 1. Brief Introduction to the BCD Spectrophotometric System

The construction of this spectral classification system took about 15 years of study. It began with the proposal to characterize the Balmer discontinuity (or jump) with observable parameters ([Barbier & Chalonge, 1939](https://ui.adsabs.harvard.edu/abs/1939ApJ....90..627B/abstract)), and it was only in 1952 that equivalence with the MK and Yerkes systems was achieved ([Chalonge & Divan, 1952](https://ui.adsabs.harvard.edu/abs/1952AnAp...15..201C/abstract)). From then on, the spectral type and luminosity class of a star hotter than G0 (and cooler than O9) were determined by the values of the height, _D_, and the mean position, $\lambda_{1}$, which characterize its Balmer discontinuity (as shown in Figure 1). Shortly after, a third parameter, also measurable, called the intrinsic color gradient $\Phi_{b}^{0}$, related to the color temperature of the stellar continuum in the violet-blue range $(4600 − 4000$ &#8491;, [Chalonge, 1956](https://ui.adsabs.harvard.edu/abs/1956AnAp...19..258C/abstract)$)$, was introduced. This system is now known as the _BCD Spectrophotometric Classification System_. The name "BCD" comes from the initials of its creators' last names: Barbier, Chalonge, and Divan.

|![BCD_Sigma_2](https://github.com/user-attachments/assets/d1aa4059-5202-4ad9-ad93-30fe263a3b13)|
|:--:| 
| *Figure 1: BCD Spectral Classification as a function of the parameters &lambda;<sub>1</sub> − 3700 &#8491;, _D_, and &Phi;<sub>b</sub><sup>0</sup>. Image taken from the page [http://laserstars.org/spectra/BalmerJump.html](http://laserstars.org/spectra/BalmerJump.html).* |

Once the equivalence of the BCD system with the traditional MK spectral classification system was achieved, calibration planes were constructed to determine the fundamental parameters of stars. These parameters are: effective temperature, $T_{\rm eff}$, surface gravity, $\log(g)$, and absolute visual and bolometric magnitudes, $M_{\rm v}$ and $M_{\rm bol}$, respectively ([Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract); [Zorec et al., 2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...501..297Z/abstract)). These calibrations consist of contour curves on the plane ($\lambda_{1} − 3700$, _D_) as shown in Figs. 2, 3, 4, and 5, respectively.

|![TeffyTE_Zorec_2009](https://github.com/user-attachments/assets/bc3371f4-167e-4007-be92-15138df6759d)|![Logg_Zorec_1986](https://github.com/user-attachments/assets/dc83dc1b-809c-4a56-bdcd-daecf3c309d9)|
|:--:|:--:|
| *Figure 2: Calibration for the effective temperature (left panel) and for the spectral type and luminosity class (right panel) given by [Zorec et al., 2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...501..297Z/abstract)* | *Figure 3: Calibration for the logarithm of surface gravity given by [Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract)* |
|![Mv_Zorec_1986](https://github.com/user-attachments/assets/1a5134aa-3cb4-4806-af0a-76a44e143eef)|![Mbol_Zorec_1986](https://github.com/user-attachments/assets/5c30aaff-cfe9-45e0-8990-27b875c1fe0a)|
| *Figure 4: Calibration for the absolute visual magnitude given by [Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract)* | *Figure 5: Calibration for the bolometric magnitude given by [Zorec, 1986](https://ui.adsabs.harvard.edu/abs/1986PhDT........35Z/abstract)* |
 
## 1.1. BCD Method Applied to Normal Stars

To determine the spectral type and fundamental parameters of a star hotter than G0 (and cooler than O9), the values of the three parameters _D_, $\lambda_{1}$, and $\Phi_{b}^{0}$ must first be determined.

### Measurement of _D_

The definition given by Barbier & Chalonge (1939) is as follows:

```math
D = \log(F_{+3700} / F_{−3700} )
```

where $F_{+3700}$ corresponds to the intersection point between the extrapolation of the Paschen continuum to $\lambda = 3700$ &#8491;, and $F_{-3700}$ is the point to which the lower envelope of the Balmer lines converges at $\lambda = 3700$ &#8491;, as shown in Fig. 6. In a normal star, the point where the lower envelope of the Balmer lines, the upper envelope of the same lines, and the Balmer continuum converge at $\lambda = 3700$ &#8491;, is the same and corresponds to the base of the discontinuity. For this reason, the envelopes of the lines allow the definition of the Balmer continuum in a normal star.

This parameter is related to the effective temperature of the star. The maximum height corresponds to spectral type A2 (Barbier & Chalonge, 1941): for cooler stars, the height decreases because they emit fewer photons capable of ionizing hydrogen, while for hotter stars, the height decreases because their photospheres have nearly all hydrogen ionized.

### Measurement of &lambda;<sub>1</sub>

A line parallel to the Paschen continuum is drawn through the point determined by $\lambda = 3700$ &#8491; and $\log(F) = \log(F_{-3700}) + D/2$. Then, a curve corresponding to the upper envelope of the Balmer lines is drawn. The value of $\lambda_{1}$ corresponds to the wavelength at the intersection point between the line and the envelope (see Fig. 6).

This parameter is related to the effective gravity of the star. Dwarf stars have broader Balmer lines than giants, and as a result, the intersection point that determines the value of $\lambda_{1}$ occurs at longer wavelengths in dwarf stars.

### Measurement of &Phi;

The value of the observed colour gradient is calculated using the following relationship:

```math
\Phi_{ab} = - \dfrac{\ln\left(\dfrac{\lambda^{5}_{a}\,F_{\lambda_{a}}}{\lambda^{5}_{b}\,F_{\lambda_{b}} } \right)}{\dfrac{1}{\lambda_{a}} - \dfrac{1}{\lambda_{b}}}
```

where $F_{{\lambda_{a}}}$ and $F_{{\lambda_{b}}}$ are the flux observed at wavelengths $\lambda_{a}$ and $\lambda_{b}$, respectively.
According to the observed spectral range the following notation is used:

```math
  \begin{array}{ll}
    \Phi_{\rm uv} & \text{for the spectral region}\; 3200-3700\, &#8491;\\
    \Phi_{\rm rb} & \text{for the spectral region}\; 4000-6700\, &#8491;\\
    \Phi_{\rm b} & \text{for the spectral region}\; 4000-4800\, &#8491;\\
    \Phi_{\rm bb} & \text{for the spectral region}\; 4000-4600\, &#8491;\\
  \end{array}
```

|![BCD_Bnormal](https://github.com/user-attachments/assets/ea053a7d-439d-4383-aee0-de952ea8f879)|
|:--:|
| *Figure 6: Measurement of the parameters _D_, &lambda;<sub>1</sub> and &Phi; in a spectrum of a normal star.* |

Once we have determined the values of _D_ and $\lambda_{1}$ we use the calibrations mentioned above to determine the spectral type and the fundamental parameters of the star. Furthermore, since the colour gradient is related to the absorption of the interstellar medium (as this absorption modifies the slope of the Paschen continuum) we can calculate the colour excess $E(B - V)$ and the absorption, $A_{\rm v}$ , using the theoretical relations described in Aidelman et al. (2012), taking a value of the selective absorption coefficient $R_{\rm v} = 3.1$:

```math
A_{\mathrm v} = 1.7\,(\Phi_{\mathrm{rb}}-\Phi_{\mathrm{rb}}^{0})
           = 2.1\,(\Phi_{\mathrm b}-\Phi_{\mathrm b}^{0})
           = 2.3\,(\Phi_{\mathrm{bb}}-\Phi_{\mathrm{bb}}^{0})
```

Finally, if we have some measurement of the apparent visual quantity, $m_{\rm v}$, we can calculate the distance modulus, $(m_{\rm v} - M_{\rm v})_{0}$.

# 2. Description of code MIDE3700

MIDE3700 is the acronym for _Interactive Measurement of Discontinuity In 3700_. It is a code that allows to measure interactively the parameters _D_, $\lambda_{1} - 3700$ &#8491; and $\Phi$ of the BCD method. This tool allows to perform the whole process of measuring the parameters _D_, $\lambda_{1}$, $$Phi$ in an interactive way and, consequently, to determine the fundamental parameters of a star (as described in [Sec. 1](https://github.com/yaelaidelman/MIDE3700/wiki/MIDE3700-%28English%29/_edit#1-brief-introduction-to-the-bcd-spectrophotometric-system)).

The program was originally developed in Python v.2.7.3 in 2014 as part of my PhD thesis (written in Spanish and available at the following link: [http://sedici.unlp.edu.ar/handle/10915/54418](http://sedici.unlp.edu.ar/handle/10915/54418)). In 2024 it was updated to Python v.3.8 by Valentín Domé.

MIDE3700 works as follows. The input to the program is a low-resolution spectrum (approximately $4.5$ &#8491; every two pixels or $R \sim 900$) in ascii format, i.e. a $\lambda$, $F_{\lambda}$ table. When the code is run, the spectrum is displayed on a graphical terminal, on which the Paschen and Blamer continuum settings are made, and the lower and upper envelopes of the Balmer lines are set, and the upper and lower envelopes of the Balmer lines are set.
upper envelopes of the Balmer lines. The continuums are fitted with a straight line and the envelopes with a parabola as shown in Fig. 7. The least squares method is used to make these fits using the user-selected points on the spectrum.

|![HD-152706_1](https://github.com/user-attachments/assets/a7c5952c-42c7-413d-9f14-dd4ce54e598d)|
|:--:|
| *Figure 7: Fitting of the Paschen and Balmer continua and of the lower and upper envelopes of the Balmer lines. First estimate of the values of _D_, &lambda;<sub>1</sub>, &Phi;<sub>uv</sub> and &Phi;<sub>bb</sub>.* |

Once these settings have been made, the program calculates the values of _D_, $\lambda_{1}$ and $\Phi$ as previously described in [Sec. 1](https://github.com/yaelaidelman/MIDE3700/wiki/MIDE3700-%28English%29/_edit#1-brief-introduction-to-the-bcd-spectrophotometric-system). It then calculates the effective temperature, $T_{\rm eff}$ , by interpolating between the two contour lines between which the point lies ($\lambda_{1} − 3700$, _D_), using the calibration given by [Zorec et al. (2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...501..297Z/abstract), Fig. 3 left panel).

Subsequently, a process is carried out to improve the values of _D_ and $\lambda_{1}$. This requires normalising the spectrum of the star by dividing it by the spectrum of a normalised blackbody corresponding to the initially estimated $T_{\rm eff}$ value. 

The blackbody spectrum is generated by calculating the flux emitted per wavelength:

```math
B_{\lambda} = \dfrac{C_{1} / \lambda^{5}}{e^{C_{2}/\lambda T} - 1}
```

$C_{1}$ and $C_{2}$ are constants defined as:

```math
\begin{array}{l}
C_{1} = 2 \pi h c^{2}\\
C_{2} = hc/k\\
\end{array}
```

where $k$ is Boltzmann's constant, $c$ is the speed of light and $h$ is Planck's constant. We then normalise the blackbody spectrum. To do so, we find the maximum value of the flux using Wien's law: $\lambda_{\rm max} T = 0.28978$ cm K. Then, with
the value of $\lambda_{\rm max}$ we calculate the value of the corresponding astrophysical flux, $B_{\rm max}$, and so the normalised black-body flux is: $B_{\lambda_{\rm nor}} = B_{\lambda} / B_{\rm max}$. Finally, we divide the flux of the star's spectrum by the normalised blackbody flux, i.e. $F_{\lambda_{\rm nor}} = F_{\lambda} / B_{\lambda_{\rm nor}}$.

With the normalised spectrum, the Paschen and Balmer continua and the lower envelope of the Balmer lines are refitted, as shown in [Fig. 8](https://github.com/user-attachments/assets/eea9103b-c04d-479a-90da-0ff275b3afda). In this way we improve the value of _D_. With the improved value of _D_ we return to the initial spectrum of the star and recalculate the value of $#8491; (see [Fig. 9](https://github.com/user-attachments/assets/211e1ddd-9b77-48d9-b0d8-b23b03fecbd9)).

|![HD-152706_2](https://github.com/user-attachments/assets/eea9103b-c04d-479a-90da-0ff275b3afda)|
|:--:|
| *Figure 8: Adjustment of the Paschen and Balmer continua and of the lower envelope of the Balmer lines in the normalised spectrum. Improved estimation of the _D_.* |

|![HD-152706_3](https://github.com/user-attachments/assets/211e1ddd-9b77-48d9-b0d8-b23b03fecbd9)|
|:--:|
| *Figure 9: Improved estimation of &lambda;<sub>1</sub>.* |

With these improved _D_ and $\lambda_{1}$ values, the code calculates the spectral type, luminosity class, $T_{\rm eff}$ , $\log(g)$, $M_{\rm v}$, $M_{\rm bol}$ and $\Phi^{0}$ by interpolating (or extrapolating if necessary) between the appropriate contour lines in the respective calibrations.

In case the star has a second Balmer discontinuity, the code calculates the value of the second jump, _d_, and the value of the total jump $D = D^{\star} + d$ (see Fig. 10), where $D^{\star}$ is the jump produced by the stellar photosphere. The second Balmer jump can appear in emission ($d < 0$) or absorption ($d > 0$), while the first component of the jump always appears in absorption. For more details on the second component of the Balmer jump see Aidelman et al. (2018) and the citations mentioned there.

|![HD2-164865_3](https://github.com/user-attachments/assets/168ccfbd-22d5-4d2d-9b52-ec4a6ab57954)|
|:--:|
| *Figure 10: Spectrum with a second Balmer discontinuity in absorption.* |

## 2.1. Calculation of errors

The method has measurement errors: $\epsilon (D) \lesssim 0.015$ dex, $\epsilon (\lambda_ {1}) \simeq 1$ &#8491; and $\epsilon (\Phi) \simeq 0.01$ $\mu {\rm m}$ (Chalonge & Divan, 1973; Zorec & Briot, 1991). To calculate the propagation of these errors in the fundamental parameters we do the following. Let _X_ be the magnitude to measure and $X_{0}$ be its value corresponding to the point $(\lambda_{1} - 3700, D)$ measured, that is $X_{0} = X(\lambda_{1}, D)$. Then, we calculate four more values of _X_ as follows:

```math
\begin{array}{l}
X_{1} = X(\lambda_{1} + \epsilon (\lambda_{1}), D + \epsilon (D))\\
X_{2} = X(\lambda_{1} - \epsilon (\lambda_{1}), D + \epsilon (D))\\
X_{3} = X(\lambda_{1} + \epsilon (\lambda_{1}), D - \epsilon (D))\\
X_{4} = X(\lambda_{1} - \epsilon (\lambda_{1}), D - \epsilon (D))\\
\end{array}
```

Then we calculate the deviation of these four values with respect to the value of $X_{0}$ , that is:

```math
\begin{array}{l}
\epsilon (X_{1}) = | X_{1} - X_{0} |\\
\epsilon (X_{2}) = | X_{2} - X_{0} |\\
\epsilon (X_{3}) = | X_{3} - X_{0} |\\
\epsilon (X_{4}) = | X_{4} - X_{0} |\\
\end{array}
```

Finally, the error in the magnitude, $\epsilon (X_{0})$, is equal to:

```math
\epsilon (X_{0}) = \dfrac{\epsilon(X_{1}) + \epsilon(X_{2}) + \epsilon(X_{3}) + \epsilon(X_{4})}{4}
```

In this way, we calculate \epsilon (T_{\rm eff})$, $\epsilon (\log g)$, $\epsilon (M_{\rm V})$, $\epsilon (M_{\rm bol})$ and $\epsilon (\Phi_{0})$.
MIDE3700 also calculates the colour excess, distance modulus and distance with their respective errors:

```math
\begin{array}{l}
\epsilon (E(B-V)) = a \sqrt{(\epsilon (\Phi))^{2} + (\epsilon (\Phi_{0}))^{2}}\\
\epsilon ((m_{\rm v} - M_{\rm v})_{0}) = \sqrt{ m_{\rm v}^{2} + [R_{\rm v}  \epsilon (E(B-V))]^{2}}\\
\epsilon (d) = d  \ln(10)\, \epsilon ((m_{\rm v} - M_{\rm v})_{0}) / 5\\
\end{array}
```

where $a$ equals $0.75$, $0.68$ or $0.54$ depending on the wavelength range in which we calculate $\Phi$.

# 3. How to use MIDE3700

## 3.1 Download and Installation

**Step 1**: Download the repository.

```
git clone https://github.com/yaelaidelman/MIDE3700
```

Cloning the repository generates a directory called MIDE3700, inside which you will find several directories and files:

* The `Modulos`, `Matrices`, `Curvas`, `Curvas_Muestreadas` and `Input` directories contain files for internal programme use.

* In the `Estrellas` directory you must store the ascii files of the spectra of the stars you want to measure. The name of the ascii file should be of the form `star_id.dat`. It is important to note that the spectra must be in low resolution, $R \sim 900$. The values of the height (_D_) and the mean position ($$1}) of the Balmer jump change with the spectral resolution. To use the calibrations made by Barbier, Chalonge and Divan it is necessary that the spectral resolution is equal to the resolution they worked with.

* The `Ajustes` directory contains the program output files related to the settings made for each star. Four files are stored here for each star: `star_id.1.png`, `star_id.2.png`, `star_id.3.png` and `star_id.out`. Extensions 1, 2 and 3 of the png files correspond to: the first fit (with which $T_{\rm eff}$ is estimated), the fit made to the blackbody-normalised spectrum and the final fit, respectively. The `star_id.out` file stores the points used to make the fits and the expressions of the straight lines and parabolas corresponding to each fit.

* `estrellas.in` is the input file to the program. It lists the names of the ascii files without the .dat extension (`star_id`) corresponding to the spectra of the stars to be measured and the value of the apparent visual magnitude, $m_{\rm v}$. In the case where the apparent visual magnitude of the star is not available, do not enter anything (and the program will not be able to calculate the distance).

* The output files of the program are `BCD.out`, `ParFun.out` and `Dist.out`, which list the BCD parameters, fundamental parameters and distance, respectively, measured for each spectrum listed in the input file `estrellas.in`.

**Step 2** (optional): If you are a conda user you can generate an environment.

```
conda create --name mide3700
conda activate mide3700
```

**Step 3**: Go to the created directory.

```
cd MIDE3700
```

**Step 4**: Install the required python libraries.

```
pip install -r requirement.py
```

You can change the screen resolution size in the file /Configuraciones/resolucion.txt

height,width (without spaces)

**Step 5**: Execute the program with the following command:

```
python3 MIDE3700.py
```

The first thing the program does is to load all the curves it needs to calculate the fundamental parameters. Then it displays the spectrum of the star in order to make all the adjustments: Paschen and Balmer continua and lower and upper envelopes of the Balmer lines. Finally, it displays the spectrum with all the adjustments made and asks, via the terminal, whether the star is cooler than a type A2 star. The answer must be typed in the same terminal. In the following link: [https://youtu.be/QZ2-Hz9hQL0](https://youtu.be/QZ2-Hz9hQL0), you can see a video showing how the original version of MIDE3700 works.

## 3.2 How to make spectrum adjustments

When the spectrum is displayed, the window title indicates which adjustment to make. First the Paschen continuum is fitted, then the Balmer continuum, then the lower envelope and finally the upper envelope of the hydrogen lines. The Paschen and Balmer continua are set with a straight line while the envelopes are set with a parabola.

* The left mouse button is used to select the point on the spectrum closest to the cursor position. It will be plotted in red on the spectrum. To make the adjustment it is necessary to select 3 or more points.

* Pressing the «p» key on the keyboard selects the point corresponding to the cursor position. They will be plotted in red on the spectrum.

* By pressing the «a» key on the keyboard, the setting is made, which is immediately displayed in green on the spectrum.

* If the setting is not good, the points can be "deactivated" with the right mouse button and will be plotted in grey on the spectrum. New points can be selected with the left mouse button or by pressing the letter «p». Each time the «a» key is pressed, a new adjustment is made. A button will appear for each adjustment made. These buttons allow you to select the best setting. The selected setting is represented by the green button, as shown in [Fig. 11](https://github.com/user-attachments/assets/80c587d5-a3e0-4e9e-83d0-26ca22ecb913).

* Once you are satisfied with the setting, press the ‘q’ key to save and move on to the next setting.

|![MIDE3700_Ejemplo](https://github.com/user-attachments/assets/80c587d5-a3e0-4e9e-83d0-26ca22ecb913)|
|:--:|
| *Figure 11: Example of the Paschen continuum setting.* |