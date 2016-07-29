The `DRAGON` project started in 2006. 

The main motivation was to investigate the problem of high-energy CR transport under more general conditions compared to those adopted in the other codes, in particular allowing for position-dependent and anisotropic diffusion. A first version of the code is exploited in [Evoli2007](http://adsabs.harvard.edu/abs/2007JCAP...06..003E).

Since the beginning, it has been possible to appreciate the generality of the diffusion equation solved by our code. In addition, we made profit of C++ advanced features, in order to have an efficient (in terms of memory management) and fast code.

In the following years we further developed this initial seed by exploring different technical solutions, discretization techniques, astrophysical ingredients, and physical effects.

In doing so, although the originality in the code design has been mantained, we included some routines from the *public* version of [Galprop](http://galprop.stanford.edu), and we built new ones as well (some of them developed in collaboration with the group led by Dr. Iris Gebauer at KIT).

Concerning the use of Galprop routines and data, we followed the rules of open source software (see the CREDITS page).

The final outcome of our efforts was a new package that allows to reproduce the results of other codes (in particular [GALPROP](http://galprop.stanford.edu)) under the same assumptions, but -- under less simplified ones -- produces very different results (not reproducible by the other codes). 

Most of these unique features are crucial to account for recent cosmic ray anomalies, as discussed in our publications (see e.g. [Evoli:2012](http://adsabs.harvard.edu/abs/2012PhRvL.108u1102E) and [Gaggero:2014](http://adsabs.harvard.edu/abs/2013PhRvL.111b1102G)).

In more detail, the unique features of the `DRAGON` code are:

* A more general diffusion equation both in 2D and in 3D mode (see e.g. [Gaggero:2013](http://adsabs.harvard.edu/abs/2013arXiv1306.6850G)) with respect to the conventional scenario.

* A spiral pattern applied to all relevant Galactic quantities (in particular gas, sources, ISRF). This feature has a crucial role in the modelization of the leptonic propagation (see [Gaggero:2013](http://adsabs.harvard.edu/abs/2013PhRvL.111b1102G)).

* Non-equidistant binning for the spatial grids, in order to model regions like the Local Bubble, as well as the Galactic Center, with high resolution.

* Moving and transient sources, in order to account for Dark Matter clumps or burst events. 

* An additional source population of leptons, needed to reproduce the PAMELA positron ratio [DiBernardo:2011](http://adsabs.harvard.edu/abs/2011APh....34..528D).   

We provide in the CREDITS a list of external routines and data taken from other public codes.

Concerning the spallation cross sections, we provided an alternative database computed with the [FLUKA](http://www.fluka.org/fluka.php) code as discussed in [Mazziotta:2015](http://adsabs.harvard.edu/abs/2015arXiv151004623M); these cross sections will be included in the next `DRAGON` version.

By making the code publicly available, we allow everyone to appreciate the originality of our approach and invite everyone to collaborate with our team helping us to provide even more innovative features.