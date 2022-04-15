## Python and numpy

CMB maps are always stored as arrays and are accessed using tools that are generally developed with interfaces in Python. It is therefore extremely important to know how to use `numpy`, the main library for working with multi-dimensional arrays in Python.

Chapter 2 of this online book is a good way to learn `numpy`:  [ Python Data Science Handbook by Jake VanderPlas](https://jakevdp.github.io/PythonDataScienceHandbook/index.html )

The other chapters should be useful too!

## CMB analysis: background theory

You will want to get an overview of recent progress in measuring and interpreting the cosmic microwave background in the broader context of cosmology. I really like this report ["Recent discoveries from the cosmic microwave background: a review of recent progress"](https://iopscience.iop.org/article/10.1088/1361-6633/aa94d5) by Suzanne Staggs, Jo Dunkley and Lyman Page.

In parallel, you can start building intuition around core CMB analysis concepts by reading Chapter 11 on "Analysis" from the [First Edition of Scott Dodelson's "Modern Cosmology"](https://www.sciencedirect.com/book/9780122191411/modern-cosmology). The Second Edition co-authored with Fabian Schmidt is an excellent update with lots of great additions; however, it seems to have removed some of the material on Fisher matrices.  The other chapters of "Modern Cosmology" are important reading for graduate-level cosmology, but they aren't necessary for CMB analysis if you already have exposure to cosmology at the undergraduate level. Let me know if you want to borrow a copy of either book.

## CMB analysis: practice, from scratch

Once you're comfortable (1) using Python and numpy and (2) understand core concepts like CMB power spectra, it's time to learn some of the analysis techniques by building code that mainly only depends on `numpy`.

Jeff McMahon, Renee Hlozek and collaborators have set up a series of Python Jupyter notebooks ["CMB Analysis Summer School"](https://github.com/jeffmcm1977/CMBAnalysis_SummerSchool/) that walk you through various concepts in CMB analysis ranging from simulations of Gaussian random fields and point sources to power spectra, map-making and gravitational lensing. Work through the exercises at least once!

## CMB analysis: working with Planck and WMAP data using healpy

A good fraction of publicly available CMB data uses the [HEALPix](https://healpix.jpl.nasa.gov/) data format. The Python package that lets you work with HEALPix maps, `healpy`, is an essential tool for CMB analysts. See the [healpy tutorial here](https://healpy.readthedocs.io/en/latest/tutorial.html).

## CMB analysis: working with high-resolution ACT and SPT data

High-resolution CMB maps tend to be provided in various rectangular pixelization formats. The Python package that lets you work with such maps is [pixell](https://github.com/simonsobs/pixell).

Here are some resources to get started with `pixell`:
1. [Video tutorial on pixell](https://www.youtube.com/watch?v=Q90mUNB5-BU)
2. [pixell Usage Guide](https://pixell.readthedocs.io/en/latest/usage.html)
3. [pixell tutorial Python Jupyter notebooks](https://github.com/simonsobs/pixell_tutorials/)
4. [Analyzing real ACT data using pixell](https://github.com/ACTCollaboration/DR4_DR5_Notebooks)


