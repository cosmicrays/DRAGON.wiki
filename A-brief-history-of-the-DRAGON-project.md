The DRAGON project started in 2006. 

The main motivation was to investigate the problem of high-energy CR transport under more general conditions compared to those adopted in the other codes, in particular allowing for position-dependent and anisotropic diffusion. A first version of the code is exploited in [Evoli et al., 2007](http://adsabs.harvard.edu/abs/2007JCAP...06..003E)

Since the beginning, it has been possible to appreciate the generality of the diffusion equation solved by our code. In addition, we made profit of C++ advanced features, in order to have an efficient (in terms of memory management) and fast code.

In the following years we further developed this initial seed by exploring different technical solutions, discretization techniques, astrophysical ingredients, and physical effects.

In doing so, although the originality in the code design has been mantained, we included some routines from the public version of [Galprop](http://galprop.stanford.edu), and we built new ones as well.

Concerning the use of [Galprop](http://galprop.stanford.edu) routines and data, we acknowledge in the README file. Concerning the new features of the DRAGON code (some of them developed in collaboration with the group led by Iris Gebauer at KIT). 

The final outcome of our efforts was a new package that allows to reproduce the results of other codes but, under less simplified assumptions, produces very different results (not reproducible by the other codes). 

Most of these unique features are crucial to account for recent CR anomalies, as discussed in our publications (see e.g. [Evoli et al., 2012](http://adsabs.harvard.edu/abs/2012PhRvL.108u1102E) and [Gaggero et al., 2015](http://adsabs.harvard.edu/abs/2015PhRvD..91h3012G).

In more detail, the unique features of the DRAGON code are:

* A more general diffusion equation both in 2D and in 3D mode [Gaggero et al, 2013a](http://adsabs.harvard.edu/abs/2013arXiv1306.6850G) with respect to the conventional scenario.

* A spiral pattern applied to all relevant Galactic quantities (in particular gas, sources, ISRF). This feature has a crucial role in the modelization of the leptonic propagation [Gaggero et al., 2013b](http://adsabs.harvard.edu/abs/2013PhRvL.111b1102G).

* Non-equidistant binning for the spatial grids, in order to model regions like the Local Bubble, as well as the Galactic Center, with high resolution.

* Moving and transient sources, in order to account for Dark Matter clumps or burst events. 

* An additional source population of leptons, needed to reproduce the PAMELA positron ratio [Di Bernardo et al., 2013](http://adsabs.harvard.edu/abs/2013JCAP...03..036D)

By making the code publicly available, we allow everyone to appreciate the originality of our approach and invite everyone to collaborate with our team helping us to provide even more innovative features.