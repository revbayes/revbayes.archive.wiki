## Short Introduction

RevBayes is a computing environment for Bayesian analysis of evolutionary models. This document is the manual for the RevBayes-Core and not the RevBayes-GUI. The RevBayes-Core, hereafter only RevBayes, uses the Rev programming language to perform evolutionary analysis. 

Rev is an interpreted (interactive) language, like [R](http://www.r-project.org/) or [Python](http://python.org/). The syntax is similar to R, for instance in the syntax of loops and function calls, and to modern object-oriented languages like C++ and Java, for instance it provides an objecte oriented data structure. RevBayes also follows R in the naming of many built-in functions. In particular, RevBayes implements a set of assignment-like constructs defined by Rev to provide a natural way of specifying small components that can be used in building the complex probability models employed in evolutionary inference. Rev borrows ideas from R and [BUGS](http://www.mrc-bsu.cam.ac.uk/bugs/) and translates easily to graphical representations of the relationship between random variables in the model. 

Our [[Introduction to Rev]] section contains more information on how to use the language.

## Purpose

  * Bayesian inference using MCMC and other methods 
  * Stochastic models of genetic, genomic and morphologic evolution 
  * Extendable to complex and hierarchical models 
  * Flexible use for any combination of model and inference 
  * Additional tools for pre- and post-analysis 

  


## Variables

As in many interpreted software environments, you can create variables by assigning values to them: 
    
      a 
    
