## Introduction

RevBayes is a statistical phylogenetics software project. It exploits the graphical models framework in developing flexible inference and simulation software for statistical problems in evolutionary biology, phylogenetics, and comparative genomics. 

RevBayes provides the following: 

  * A C++ library for statistical phylogenetics (the **core**) 
  * ``Rev``, an interpreted language for specifying models and analyses. ``Rev`` is inspired by ``R`` and ``BUGS``.

The **core** library is intended for rapid development of statistical phylogenetics software. It provides a number of functions and objects for reading common formats of phylogenetic data, constructing complex phylogenetic graphical models, and using these models for simulation or inference. There is also a wide range of utility functions and functions for variable transformation. 

The **computing environment** uses its own language, _Rev_, to allow users to interactively build large and complex models based on graphical models concepts, and then run simulation or inference on those models. The language is similar to R and the BUGS language, but it is more of an object-oriented language than a functional language and it is more strongly typed than R. Nevertheless, it is sufficiently similar to R that most R users will find the language quite familiar. Perhaps the most powerful feature of the language is that it allows users to easily construct novel models by combining known model components, such as data types and distributions, into new configurations that have not been explored previously. 

Additionally, we are currently developing a **GUI** for interacting with RevBayes. It is an app for the Mac that provides a graphical environment for the construction of phylogenetic graphical models and for statistical phylogenetics workflows. By dragging and dropping symbols onto your model or workflow panes, you can easily build phylogenetic graphical models and use them in various types of analyses. The GUI is still under construction and will not be widely released quite yet.

## RevBayes Features
  * Bayesian inference using MCMC and other methods 
  * Stochastic models of molecular and morphological evolution 
  * Extendable to complex and hierarchical models 
  * Flexible use for any combination of model and inference 
  * Additional tools for pre- and post-analysis 



## Quick Guide to the Content

This wiki contains the documentation of RevBayes. Check out the following categories: 

  * If you are looking for a general **introduction** to RevBayes, we will soon have general user documentation on our main website. 
  * We have developed several **tutorials** each explicitly demonstrating how to perform different analyses in RevBayes. These will be curated on our main website, for now, please refer to our [Workshop](https://www.nescent.org/sites/academy/RevBayes_Workshop_Schedule) page.
  * If you are interested in **developing** for RevBayes, please read the [[Developers]] page. 

  


## Software executables and downloads

As usual there are different options for downloading the software. You can download a pre-compiled  [executable](https://github.com/revbayes/revbayes/releases) for some of the common operating systems, a cmake [compilable source version](https://github.com/revbayes/revbayes), or a [virtual machine] (Virtual machine to run RevBayes) where RevBayes is already installed along with tutorial files. If you are very eager you can also try to compile the latest sources from the [git repository](https://github.com/revbayes/revbayes). 

## Some History and a Look Ahead

The RevBayes project was started in the summer of 2009 by Sebastian Höhna, John Huelsenbeck and Fred Ronquist. However, the history goes back all the way to 2005, when a group of Bayesian phylogeneticists met in San Diego to discuss the appropriate design of the next generation of Bayesian phylogenetics software, specifically the sequel to the widely used MrBayes 3. The group originally included Bret Larget, Donald Simon, John Huelsenbeck and Fred Ronquist. They were later joined by Marc Suchard. 

Eventually, the work led to the development of MrBayes 4, a pilot implementation of a computing environment for Bayesian phylogenetics. MrBayes 4 provided a simple computing language and had a sophisticated computational machinery for MCMC and Metropolis-coupled MCMC. Most of the programming on MrBayes 4 was done in 2005 to 2007 by Paul van der Mark, a postdoc in the Ronquist lab who had a computer science PhD from a compiler group in Leiden. Isabel Sanmartín and Ronquist used MrBayes 4 in some of the first Bayesian analyses of biogeography problems. 

In 2007, work started on a more stable, long-term code base. Huelsenbeck moved to Berkeley, met Michael Jordan, and discovered the graphical models formalism. Ronquist moved to Stockholm, where he developed the grammar for a more complete computing language. In 2009, when Höhna came to Stockholm as a PhD student in mathematical statistics under Tom Britton, more active work started on the new code base. It was decided to rename the project _RevBayes_ because it shared so little with MrBayes. An early version of the computing environment and a preview of the gui were presented at a workshop in Berkeley in the fall of 2011. Bastien Boussau, Tracy Heath, Michael Landis, and Nicolas Lartillot joined the development team in 2011-2014. 

Besides the developers, a large number of people have contributed ideas or input to the project. In particular, we would like to acknowledge Marc Suchard, Benjamin Redelings, Isabel Sanmartín, Brian Moore, and Tanja Stadler. 

A manuscript describing graphical model representation in phylogenetics was published in *Systematic Biology*. 

...Höhna, Heath, Boussau, Landis, Ronquist, Huelsenbeck. 2014. [Probabilistic graphical model representation in phylogenetics](http://sysbio.oxfordjournals.org/content/63/5/753). Systematic Biology 63:753–771. [(arXiv preprint arXiv:1312.2386)](http://arxiv.org/abs/1312.2386)

A [NESCent](http://nescent.org/) Academy Course called [**Phylogenetic Inference using RevBayes**](https://www.nescent.org/sites/academy/Phylogenetic_analysis_using_RevBayes) was held in August of 2014. We are extremely grateful for the enthusiasm and feedback we received from the 27 excellent workshop participants. Additionally, we would like to thank NESCent (and the US National Science Foundation) for funding and hosting our workshop. 