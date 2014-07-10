# Getting Started

The tutorials assume that you have already downloaded, compiled, and installed RevBayes v1.0 . We also recommend that—if you are working on a Unix machine—you put the **rb** binary in your path. 

For the exercises outlined in this tutorial, we will use RevBayes interactively by typing commands in the command-line program. The format of this exercise uses text bullets to delineate important steps. The various RevBayes commands are specified using <code>typewriter text</code>. And the specific commands that you should type (or copy/paste) into RevBayes are indicated by the text bullet and prompt. For example, after opening the RevBayes program, you can read your data file: 

  * RevBayes > data <- readCharacterData("my-datafile.nex") 

. **DO NOT** type in <code>RevBayes ></code>, the prompt is included simply included to replicate what you see on your screen. 

This tutorial also includes hyperlinks: bibliographic citations are <span style="color:#CC5500">burnt orange</span> and link to the full citation in the references, external URLs are <span style="color:#007BA7">cerulean</span>, and internal references to figures and equations are <span style="color:#660099">purple</span>. 

The various exercises in this tutorial take you through the steps required to perform phylogenetic analyses of the example datasets. In addition, we have provided the output files for every exercise so you can verify your results. (Note that since the MCMC runs you perform will start from different random seeds, the output files resulting from your analyses _will not_ be identical to the ones we provide you.) 

  * Download data and output files from: http://treethinkers.org/phylogenetic-inference-using-revbayes-v1-0/ 

# Tutorials

On this side we link you to some tutorials on RevBayes. It might be useful to have read the [Introduction] first. 

We have the following tutorials currently available. First, the simple tutorials giving a brief introduction to RevBayes: 

  * [Simple_RevBayes_language_Tutorial] 
  * A simple [tutorial](Normal-model) on how to create a model. 

Second, the phylogenetic model tutorials: 

  * [GTR model tutorial](GTR-model)
  * [Partition model tutorial](Partition-tutorial) 
  * other tutorials 