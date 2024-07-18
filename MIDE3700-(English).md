# 1. A brief introduction to the BCD spectrophotometric system
# 2. MIDE3700 code description

M.I.D.E.3700 corresponds to the acronym in Spanish for _Medición Interactiva de la Discontinuidad En__3700_ (Interactive Measurement of Discontinuity At 3700). It is a code that allows interactively measuring the parameters D, &lambda;<sub>1</sub> − 3700 &#8491; and &Phi; of the BCD method ([Barbier & Chalonge, 1941](https://articles.adsabs.harvard.edu/pdf/1941AnAp....4...30B); [Chalonge & Divan, 1973](https://articles.adsabs.harvard.edu/pdf/1973A%26A....23...69C)). D and &lambda;<sub>1</sub> − 3700 &#8491; are the Balmer discontinuity's height and mean position, respectively, while &Phi; is the colour gradient.

The program was originally developed in Python v.2.7.3 in 2014. I developed it as part of my doctoral thesis, written in Spanish and available at the following link: [http://sedici.unlp.edu.ar/handle/10915/54418](http://sedici.unlp.edu.ar/handle/10915/54418). In 2024 it was updated to Python v.3.8 by Valentín Domé.
<!---
Its results were published in three articles by [Aidelman et al., 2012](https://www.aanda.org/articles/aa/pdf/2012/08/aa19069-12.pdf), [2015](https://www.aanda.org/articles/aa/pdf/2015/05/aa25085-14.pdf), [2018](https://www.aanda.org/articles/aa/pdf/2018/02/aa30995-17.pdf)).
-->

M.I.D.E.3700 works as follows: when it is run, after loading all the calibration tables, it displays, on the screen, the spectrum of the star to which you want to determine the parameters that describe its Balmer jump. The following fits must be made on this spectrum: Paschen and Balmer continua and the lower and upper envelopes of the Balmer lines. In a normal star, the point at which the lower envelope of the lines of Balmer, their upper envelope and the Balmer continuum at &lambda; = 3700 &#8491;, is the same and corresponds to the base of the discontinuity. For this reason, the envelopes of the lines allow the definition of the Balmer continuum in a normal star. The continua are fitted with straight lines and the envelopes with a parabola (see Fig. 1). To determine the optimal fit, the least squares method is employed, utilising the user-selected points on the spectrum.
 

