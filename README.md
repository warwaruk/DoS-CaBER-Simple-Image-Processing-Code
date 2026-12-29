This live script reads TIFF images of a liquid filament thinning under capillary stresses. 
It performs a simple edge detection using the Otsu method (which binarizes the images), and determines the minimum radius as a function of time. 
An option is provided to fit the time-varying minimum filament diameter with an exponential trend (to determine the extensional relaxation time).

The code is broken out into the following sections. 
At the beginning of each section, a GUI button "Run section" gives the user the ability to run each section individually before proceeding. 
The code is best run by selecting "Hide Code" in the MATLAB "View" panel.

This very simple (but useful) code was made in part during my time as a PhD student at the University of Alberta (in Edmonton AB, Canada) under the supervision of Prof. Sina Ghaemi. 
Our first implementation of this code was in the work: Warwaruk & Ghaemi 2023 Polymer and Surfactant Flows Through a Periodically Constricted Tube, J. Fluid Mech. 960, A19. with no particular focus on DoS or extensional rheology. 
An undergraduate researcher at UAlberta, Joel Fenske, was instrumental in designing and building the first DoS setup (and this code) used for that JFM investigation.

As a postdoc at MIT, under the supervision of Gareth McKinley, there was a need among other postdocs and graduate students for a method of analyzing DoS and CaBER measurements quickly, and this code proved rather useful. 
So much so, that Gareth and I ended up writing a manuscript detailing the best practices for DoS extensional rheometry: Warwaruk, Zinelis, Ewoldt, Macosko & McKinley 2026 Dripping onto Substrate (DoS): Dos and Don'ts, J. Rheol. 70(5), 1045-71.

I use this code as a quick way of processing and checking DoS measurements (in almost real time), but not necessarily as a way of generating "manuscript-ready" figures (live scripts are a bit finicky for figure generation). 
The code is best used by saving it locally onto the same machine used for image collection (i.e., the computer connected to the high-speed camera). 
As images are collected, I run this code to confirm the interface profile can be reliably traced and a min diameter can be reasonably extracted.
