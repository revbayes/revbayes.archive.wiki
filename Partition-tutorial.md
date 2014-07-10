[TOC]

# Model Selection &amp; Partitioning using Bayes Factors

Variation in the evolutionary process across the sites of nucleotide sequence alignments is well established, and is an increasingly pervasive feature of datasets composed of gene regions sampled from multiple loci and/or different genomes. Inference of phylogeny from these data demands that we adequately model the underlying process heterogeneity; failure to do so can lead to biased estimates of phylogeny and other parameters (Brown and Lemmon, 2007). To accommodate process heterogeneity within and/or between various gene(omic) regions, we will evaluate the support for various partition schemes using Bayes factors to compare the marginal likelihoods of the candidate partition schemes. 

Accounting for process heterogeneity involves adopting a ‘mixed-model’ approach, in which the sequence alignment is first parsed into a number of partitions that are intended to capture plausible process heterogeneity within the data (Ronquist and Huelsenbeck, 2003). The determination of the partitioning scheme is guided by biological considerations regarding the dataset at hand. For example, we might wish to evaluate possible variation in the evolutionary process within a single gene region (_e.g._, between stem and loop regions of ribosomal sequences), or among gene regions in a concatenated alignment (_e.g._, comprising multiple nuclear loci and/or gene regions sampled from different genomes). The choice of partitioning scheme is up to the investigator and many possible partitions might be considered for a typical dataset. 

Next, a substitution model is specified for each predefined process partition (using a given model-selection criterion, such as Bayes factors, the hierarchical likelihood ratio test, or the Akaike information criterion). This results in a composite model, in which all sites are assumed to share a common tree topology, denoted &lt;math&gt;\tau&lt;/math&gt;, and proportional branch lengths, &lt;math&gt;\nu&lt;/math&gt;, but subsets of sites (‘data partitions’) are assumed to have independent substitution model parameters (_e.g._, for the relative substitution rates, &lt;math&gt;\theta_{ij}&lt;/math&gt;, stationary frequencies, &lt;math&gt;\pi_{i}&lt;/math&gt;, degree of gamma-distributed among-site rate variation, &lt;math&gt;\alpha&lt;/math&gt;, etc.). This composite model is referred to as a _mixed model_. 

Finally, we perform a separate MCMC simulation to approximate the joint posterior probability density of the phylogeny and other parameters. Note that, in this approach, the mixed model is a fixed assumption of the inference (_i.e._, the parameter estimates are conditioned on the specified mixed model), and the parameters for each process partition are independently estimated. 

For most sequence alignments, several (possibly many) partition schemes of varying complexity are plausible _a priori_, which therefore requires a way to objectively identify the partition scheme that balances estimation bias and error variance associated with under- and over-parameterized mixed models, respectively. Increasingly, mixed-model selection is based on _Bayes factors_ (_e.g._, Suchard, Weiss and Sinsheimer, 2001), which involves first calculating the marginal likelihood under each candidate partition scheme and then comparing the ratio of the marginal likelihoods for the set of candidate partition schemes (Brandley, Schmitz and Reeder, 2005; Nylander et al., 2004; McGuire et al., 2007). The analysis pipeline that we will use in this tutorial is depicted in following figure. 

[[img src=Pipeline.gif]] 

Given two models, &lt;math&gt;M_0&lt;/math&gt; and &lt;math&gt;M_1&lt;/math&gt;, the Bayes factor comparison assessing the relative plausibility of each model as an explanation of the data, &lt;math&gt;BF(M_0,M_1)&lt;/math&gt;, is: 

&lt;math&gt; BF(M_0,M_1) = \frac{\mbox{posterior odds}}{\mbox{prior odds}}. &lt;/math&gt;

The posterior odds is the posterior probability of &lt;math&gt;M_0&lt;/math&gt; given the data, &lt;math&gt;\mathbf X&lt;/math&gt;, divided by the posterior odds of &lt;math&gt;M_1&lt;/math&gt; given the data: 

&lt;math&gt; \mbox{posterior odds} = \frac{\mathbb{P}(M_0 \mid \mathbf X)}{\mathbb{P}(M_1 \mid \mathbf X)}, &lt;/math&gt;

and the prior odds is the prior probability of &lt;math&gt;M_0&lt;/math&gt; divided by the prior probability of &lt;math&gt;M_1&lt;/math&gt;: 

&lt;math&gt; \mbox{prior odds} = \frac{\mathbb{P}(M_0)}{\mathbb{P}(M_1)}. &lt;/math&gt;

Thus, the Bayes factor measures the degree to which the data alter our belief regarding the support for &lt;math&gt;M_0&lt;/math&gt; relative to &lt;math&gt;M_1&lt;/math&gt; (Lavine and Schervish, 1999): 

&lt;math&gt; BF(M_0,M_1) = \frac{\mathbb{P}(M_0 \mid \mathbf X, \theta_0)}{\mathbb{P}(M_1 \mid \mathbf X, \theta_1)} \div \frac{\mathbb{P}(M_0)}{\mathbb{P}(M_1)}. &lt;/math&gt;

This, somewhat vague, definition does not lead to clear-cut identification of the “best” model. Instead, you must decide the degree of your belief in &lt;math&gt;M_0&lt;/math&gt; relative to &lt;math&gt;M_1&lt;/math&gt;. Despite the absence of any strict “rule-of-thumb”, you can refer to the scale (outlined by Jeffreys, 1961) for interpreting these measures in the table below. 

[[img src=BayesFactor_table.gif]] 

Unfortunately, direct calculation of the posterior odds to prior odds ratio is unfeasible for most phylogenetic models. However, we can further define the posterior odds ratio as: 

&lt;math&gt; \frac{\mathbb{P}(M_0 \mid \mathbf X)}{\mathbb{P}(M_1 \mid \mathbf X)} = \frac{\mathbb{P}(M_0)}{\mathbb{P}(M_1)} \frac{\mathbb{P}(\mathbf X \mid M_0)}{\mathbb{P}(\mathbf X \mid M_1)}, &lt;/math&gt;

where &lt;math&gt;\mathbb{P}(\mathbf X \mid M_i)&lt;/math&gt; is the _marginal likelihood_ of the data marginalized over all parameters for &lt;math&gt;M_i&lt;/math&gt;; it is also referred to as the _model evidence_ or _integrated likelihood_. More explicitly, the marginal likelihood is the probability of the set of observed data (&lt;math&gt;\mathbf X&lt;/math&gt;) under a given model (&lt;math&gt;M_i&lt;/math&gt;), while averaging over all possible values of the parameters of the model (&lt;math&gt;\theta_i&lt;/math&gt;) with respect to the prior density on &lt;math&gt;\theta_i&lt;/math&gt;

&lt;math&gt; \mathbb{P}(\mathbf X \mid M_i) = \int \mathbb{P}(\mathbf X \mid \theta_i) \mathbb{P}(\theta_i)dt. &lt;/math&gt;

If you refer back to equation [BFeq1], you can see that, with very little algebra, the ratio of marginal likelihoods is equal to the Bayes factor: 

&lt;math&gt; BF(M_0,M_1) = \frac{\mathbb{P}(\mathbf X \mid M_0)}{\mathbb{P}(\mathbf X \mid M_1)} = \frac{\mathbb{P}(M_0 \mid \mathbf X, \theta_0)}{\mathbb{P}(M_1 \mid \mathbf X, \theta_1)} \div \frac{\mathbb{P}(M_0)}{\mathbb{P}(M_1)}. &lt;/math&gt;

Therefore, we can perform a Bayes factor comparison of two models by calculating the marginal likelihood for each one. Alas, exact solutions for calculating marginal likelihoods are not known for phylogenetic models (see equation [margeLike]), thus we must resort to numerical integration methods to estimate or approximate these values. In this exercise, we will estimate the marginal likelihood for each partition scheme using both the harmonic-mean (unreliable) and stepping-stone (preferable) estimators. 

  * Open the file **conifer_dna.nex** in your text editor. This file contains the sequences for 2 different genes sampled from 9 species (Box 1). The elements of the **DATA** block indicate the type of data, number of taxa, and length of the sequences 

[[img src=DNA_table.gif]] 

  * Open the batch file, **conifer_partn.nex**, in a text editor. This file contains all of the commands required to perform the necessary analyses to explore various partition schemes (unpartitioned, partitioned by gene region, and partitioned by gene region+codon position). The details of each command are described in adjacent comments, surrounded in brackets; e.g., [this is a comment]. 

Typically, we would perform these analyses by simply executing this batch file. For the purposes of this exercise, however, we will walk through the different steps interactively in the command line. 

  


  


### Load the Sequences &amp; Specify the Outgroup

Execute the RevBayes binary. If this program is in your path, then you can simply type in your Unix terminal: 

  * &gt; rb

When you execute the program, you will see the program information, including the current version number and commands that will provide information about the history and main authors of the program (
    
    about

and 
    
    acknowledgments

) and a command reference 
    
    help

. Execute the 
    
    ls

function by typing: 

  * RevBayes&gt; ls() 

This displays a list of the different elements and commands available in RevBayes. The 
    
    help

command also provides more detailed information about each of these items. 

  * RevBayes&gt; help("function-name") 

For example, we can view the 
    
    help

information about the 
    
    readCharacterData

command: 

  * RevBayes&gt; help("readCharacterData") 

Alternatively, you can also type use the span&gt;
    
    ?

&lt;/span&gt; command to call the help: 

  * RevBayes&gt; ?readCharacterData 

The 
    
    readCharacterData

command allows you to reach in character data from nexus and fasta files. The 
    
    help

information for this function displays all of the required parameters, the return value and the information on the function. We are going to read in the data from the **conifer_dna.nex** file. 

  * RevBayes&gt; data 

Now RevBayes has read in our data. 

  


  


## An Unpartitioned Analysis

The first analysis in this exercise involves performing an analysis on our unpartitioned alignment. This corresponds to the assumption that the process that gave rise to our data was homogeneous across all sites of the alignment. Specifically, we will assume that both genes evolved under the same GTR&lt;math&gt;+\Gamma&lt;/math&gt; model (Fig. [pipeline]). The 
    
    lset

command is used to specify the details of our sequence model. This command specifies a substitution matrix with six relative substitution rates (GTR) with gamma-distributed rate variation across sites. Because models are specified this way, it is apparent that some types of DNA models are not available in MrBayes. Thus, with the 
    
    nst

element of the 
    
    lset

command, we can specify the JC69 or F81 models (
    
    nst=1

), the K2P or HKY models (
    
    nst=2

), or the GTR model (
    
    nst=6

). The Bayesian perspective views parameters as random variables, which requires that we specify a prior probability density that describes the precise nature of that random variation. Accordingly, we need to specify priors for all of the parameters of the specified nucleotide substitution model. The command for modifying priors is the 
    
    prset

command. Use the 
    
    help

command to view the list of priors available for modification: 

First, we will parameterize a flat Dirichlet prior on the 6 exchangeability parameters. 

The Dirichlet distribution assigns probability densities to grouped parameters: _e.g._, those that measure proportions and must sum to 1. Above, we specified a 6-parameter Dirichlet prior on the relative rates of the GTR model, where the placement of each value specified represents one of the 6 relative rates: (1) &lt;math&gt;A\leftrightarrows C&lt;/math&gt;, (2) &lt;math&gt;A\leftrightarrows G&lt;/math&gt;, (3) &lt;math&gt;A\leftrightarrows T&lt;/math&gt;, (4) &lt;math&gt;C\leftrightarrows G&lt;/math&gt;, (5) &lt;math&gt;C\leftrightarrows T&lt;/math&gt;, (6) &lt;math&gt;G\leftrightarrows T&lt;/math&gt;. The input parameters of a Dirichlet distribution are called shape parameters or concentration parameters and a value is specified for each of the 6 GTR rates. The expectation and variance for each variable are related to the sum of the shape parameters. The prior above is a ‘flat’ or symmetric Dirichlet since all of the shape parameters are equal (1,1,1,1,1,1), thus we are specifying a model that allows for equal rates of change between nucleotides, such that the expected rate for each is equal to &lt;math&gt;\frac{1}{6}&lt;/math&gt; . Figure [dirichletFig]a shows the probability density of each rate under this model. If we parameterized the Dirichlet distribution such that all of the parameters were equal to 100, this would also specify a prior with an expectation of equal exchangeability rates (Figure [dirichletFig]b). However, by increasing the shape parameters of the Dirichlet distribution, 
    
    dirichlet(100,100,100,100,100,100)

, would heavily restrict the MCMC from sampling sets of GTR rates in which the values were not equal or very nearly equal (_i.e._, this is a very _informative_ prior). We can consider a different Dirichlet parameterization if we had strong prior belief that transitions and transversions occurred at different rates. In this case, we could specify a more informative prior density: 
    
    dirichlet(4,8,4,4,8,4)

. Under this model, the expected rate for transversions would be &lt;math&gt;\frac{4}{32}&lt;/math&gt; and the expected rate for transitions would equal &lt;math&gt;\frac{8}{32}&lt;/math&gt;, and there would be greater prior probability on sets of GTR rates that matched this configuration (Figure [dirichletFig]c). An alternative informative prior would be one where we assumed that each of the 6 GTR rates had a different value conforming to a Dirichlet(2,4,6,8,10,12). This would lead to a different prior probability density for each rate parameter (Figure [dirichletFig]d). Without strong prior knowledge about the pattern of relative rates, however, we can better capture our statistical uncertainty with a vague prior on the GTR rates. Notably, all patterns of relative rates have the same probability under 
    
    dirichlet(1,1,1,1,1,1)

. 

[dirichletFig] 

We can use the same type of distribution as a prior on the 4 base frequencies (&lt;math&gt;\pi_A, \pi_C, \pi_G, \pi_T&lt;/math&gt;) since these parameters also represent proportions. Specify a flat Dirichlet prior density on the base frequencies: 

When we specified our model with the 
    
    lset

command, we also indicated that the substitution rates varied among sites according to a gamma distribution, which has two parameters: the shape parameter, &lt;math&gt;\alpha&lt;/math&gt;, and the scale parameter, &lt;math&gt;\beta&lt;/math&gt;. In order that we can interpret the branch lengths as the expected number of substitutions per site, this model assumes that the mean site rate is equal to 1. The mean of the gamma is equal to &lt;math&gt;\alpha/\beta&lt;/math&gt;, so a mean-one gamma is specified by setting the two parameters to be equal, &lt;math&gt;\alpha=\beta&lt;/math&gt;. Therefore, we need only consider the single shape parameter, &lt;math&gt;\alpha&lt;/math&gt; . The degree of among-site substitution rate variation (ASRV) is inversely proportional to the value of the shape parameter—as the value of &lt;math&gt;\alpha&lt;/math&gt;-shape parameter increases, the gamma distribution increasingly resembles a normal distribution with decreasing variance, which corresponds to decreasing levels of ASRV (Figure [asrhGammaFig]). If &lt;math&gt;\alpha = 1&lt;/math&gt;, then the gamma distribution collapses to an exponential distribution with a rate parameter equal to &lt;math&gt;\beta&lt;/math&gt;. By contrast, when the value of the &lt;math&gt;\alpha&lt;/math&gt;-shape parameter is &lt;math&gt;&lt;/math&gt;, the gamma distribution assumes a concave distribution that places most of the prior density on low rates but allows some prior mass on sites with very high rates, which corresponds to high levels of ASRV (Figure [asrhGammaFig]). Alternatively, we might not have good prior knowledge about the variance in site rates, thus we can place an uninformative, or diffuse prior on the shape parameter. For this analysis, we will use an exponential distribution with a rate parameter, &lt;math&gt;\lambda&lt;/math&gt;, equal to 
    
    0.05

. Under an exponential prior, we are placing non-zero probability on values of &lt;math&gt;\alpha&lt;/math&gt; ranging from 0 to &lt;math&gt;\infty&lt;/math&gt;. The rate parameter, &lt;math&gt;\lambda&lt;/math&gt;, of the exponential distribution controls both the mean and variance of this prior such that the expected (or mean) value of &lt;math&gt;\alpha&lt;/math&gt; is: &lt;math&gt;\mathbb{E}[\alpha] = \frac{1}{\lambda}.&lt;/math&gt; Thus, if we set &lt;math&gt;\lambda=0.05&lt;/math&gt;, then &lt;math&gt;\mathbb{E}[\alpha] = 20&lt;/math&gt;. The gamma shape parameter is called 
    
    shapepr

in the 
    
    prset

command. 

[asrhGammaFig] 

Now we have specified a simple, single-partition analysis—each parameter of the model will be estimated from every site in our alignment. We can review the various model settings and parameters that we have specified for this dataset using the 
    
    showmodel

command. This provides a summary of the parameters of your model and all of the priors and their hyperparameters that you have specified (in Bayesian inference the parameter characterizing a prior distribution is called a _hyperparameter_ to distinguish them from parameters directly involved in the likelihood function). Now we are ready to set up the details of the MCMC. In MrBayes, one can specify the details of the MCMC simulation using either the 
    
    mcmcp

or 
    
    mcmc

commands. The first command, 
    
    mcmcp

, reads in the settings—the number of iterations, file names, number of runs, number of chains, etc.—for the MCMC simulation, but does not initiate the MCMC analysis. By contrast, the 
    
    mcmc

command reads in the settings and then immediately initiates the run. Thus, when working interactively with MrBayes, it is recommended that you first set up the MCMC using 
    
    mcmcp

. Begin by setting the chain length (
    
    ngen

) and the frequency that states are saved to file (
    
    samplefreq

) and printed to screen (
    
    printfreq

). We will use Metropolis-coupled MCMC for our analysis and we can set the number of chains using the 
    
    nchains

option. Also, since we wish to monitor branch-length information as well as the topological states sampled by the chain, indicate this in the 
    
    mcmcp

settings. During our run, we can monitor statistics that will help us assess whether the independent runs have converged on the same stationary distribution. For this analysis, use the maximum standard deviation of split frequencies (
    
    maxstddev

) and perform that diagnostic every 
    
    diagnfreq=1000

steps. Finally, we can set the output file-name stem (it is the ‘base’ to which various suffixes will be appended for the various types of output files). Set the file-name prefix to 
    
    conifer-uniform

, so that the output files will be saved as 
    
    conifer-uniform.run1.p

, 
    
    conifer-uniform.run2.p

, 
    
    conifer-uniform.run2.t

, 
    
    conifer-uniform.run2.t

, etc. Once you have specified all of the MCMC settings, execute the Markov chain with the 
    
    mcmc

command. Depending on your computer, the runs should complete in a few minutes (it’s not strictly a race, but feel free to wager with your neighbors). When running interactively, MrBayes will give you the option to continue sampling once the chain has reached 
    
    ngen

iterations: 

This is the million-dollar question! In theory, a properly constructed MCMC algorithm is guaranteed to provide a precise description of the joint posterior probability density **IF** it is run for an _infinite_ number of cycles; and an adequate approximation of the posterior distribution can be generated after a _sufficient_ number of iterations. The question is whether the length of this particular analysis—to infer parameters of this particular phylogenetic model from this particular dataset—is sufficient or insufficient. 

We base this decision on diagnostic tools designed to detect when the MCMC simulation has failed to adequately approximate the joint posterior probability density. There are many diagnostics tools at our disposal, and you should use them judiciously if you are a good person . One such tool is the maximum standard deviation of split frequencies diagnostic. Let’s take a moment to understand how this diagnostic works. 

Convergence is an important aspect of MCMC performance: essentially, we wish to know whether the chain has targeted the stationary distribution (the joint posterior probability density of parameters that we are attempting to approximate). One approach for assessing convergence is to compare samples from multiple, independent chains that have been initiated from random starting points in the joint posterior probability density. Initially, samples from these chains will be quite disparate (because the chains were initiated from different points in parameter space), but are expected to become increasingly similar as the chains converge to the stationary distribution. This is the gist of the maximum standard deviation of split frequencies diagnostic: it monitors the topological similarity of trees sampled by two (or more) independent chains. The rationale of the 
    
    maxstddev

and ASDSF diagnostics is quite simple. A low standard deviation indicates that the data points (split frequencies) tend to be close to the mean, suggesting that the trees sampled by the independent chains are similar and presumably sampled from the same (stationary) distribution. By contrast, high values of the standard deviation indicates that the data points (split frequencies) tend to deviate greatly from the mean, suggesting that the trees sampled by the independent chains are quite different and presumably not sampled from the same (stationary) distribution. 

When running remote jobs, you can always specify very large chain lengths since it is far easier to intermittently monitor your runs and terminate those that are mixing well and have converged. Since we don’t have that much time, terminate the Markov chain after 300,000 iterations for this exercise. 

We are interested in comparing the marginal likelihood of the unpartitioned analysis to other partition configurations of our alignment using Bayes factors. This step requires a second analysis using stepping-stone sampling . Specify the parameters of the stepping-stone run using the 
    
    ssp

command. 

Now execute the stepping-stone analysis. 

MrBayes is now running an MCMC simulation that steps from the joint posterior probability density to the joint prior probability density of parameters in order to estimate the marginal likelihood, which we can use later to compare the unpartitioned mixed model to the alternative partition schemes. 

  


## Partitioning by Gene Region

The uniform model used in the previous section assumes that all sites in the alignment evolved under the same process described by a shared tree, branch length proportions, and parameters of the GTR+&lt;math&gt;\Gamma&lt;/math&gt; substitution model. However, our alignment contains two distinct gene regions—atpB and rbcL—so we may wish to explore the possibility that the substitution process differs between these two gene regions. This requires that we first specify the data partitions corresponding to these two genes, then define an independent substitution model for each data partition. 

In MrBayes, we can define the subset of sites belonging to each of the gene regions using the 
    
    charset

command. Indicate sites 1–1,394 belong to the atpB gene and sites 1,395–2,659 are from rbcL: In the next step, we can define our partition configuration using the 
    
    partition

command. Here, we have created a data partition called 
    
    partition-by-gene

that contains two subsets of sites within our alignment. Next, set the partition scheme to 
    
    partition-by-gene

. For these two genes, we are assuming that both evolved under a GTR&lt;math&gt;+\Gamma&lt;/math&gt; model. By separating them and partitioning by gene, we are specifying that the substitution-model parameters are independent for each gene. Thus, atpB evolved under a GTR&lt;math&gt;+\Gamma&lt;/math&gt; model with its own set of base frequencies, exchangeability rates, and gamma shape parameter; and rbcL evolved under another GTR&lt;math&gt;+\Gamma&lt;/math&gt; model with a different set of base frequencies, exchangeability rates, and gamma shape parameter. First, use the 
    
    lset

command to indicate the type of sequence model for each gene. The 
    
    applyto

option specifies that we are assuming the same model type for each gene. 

As in the first part of this exercise, we can also specify the priors. 

At this point, the parameters for each gene are linked, and if we ran the MCMC under these settings, we would be performing an unpartitioned analysis. We must now 
    
    unlink

the parameters for each gene so that they will be estimated independently. Now, each gene has a set of partition-specific parameters. Next, we must allow the overall substitution rate to vary across the subsets of our alignment. This is done using the 
    
    prset

command. We are now ready to set up the MCMC and run our chains. Start by using the 
    
    mcmcp

command to set the values of our MCMC options. (Notice that you can abbreviate commands, provided that they are still unique.) Execute the Markov chain with the 
    
    mcmc

command: 

Do not continue this Markov chain when it reaches 300,000 generations (for the sake of time). 

Since we will compare the partitioned analysis to the unpartitioned run, we need to approximate the marginal likelihood of this model specification. Set up and execute a stepping-stone analysis using the 
    
    ss

command. 

MrBayes will now run an MCMC simulation that steps from the joint posterior probability density to the joint prior probability density of parameters in order to estimate the marginal likelihood, which we can use later to compare the unpartitioned mixed model to the alternative partition schemes. 

## Partitioning by Codon Position and by Gene

Because of the genetic code, we often find that different positions within a codon (first, second, and third) evolve at different rates. Thus, using our knowledge of biological data, we can devise a third approach that further partitions our alignment. For this exercise, we will partition sites within the rbcL gene by codon position. The genes in our alignment each start at position 1 (_i.e._ they are in frame). When defining a 
    
    charset

we can specify the different positions using specific notation indicating that every third base-pair belongs in a given 
    
    charset

. 

Notice that each charset begins with a different character position in our alignment. This shifts the 3-base frame so that the proper sites are included in each character set. 

Now we will specify four different subsets of the alignment: the entire atpB gene, rbcL 1st positions, rbcL 2nd positions, and rbcL 3rd positions. 

For this exercise, we will again assume a GTR&lt;math&gt;+\Gamma&lt;/math&gt; model for every character set, but unlink the parameters across our subsets. 

We set up the MCMC and run our chains as described for the previous models. Start by using the 
    
    mcmcp

command to set the values of our MCMC parameters. Execute the Markov chain with the 
    
    mcmc

command: 

Do not continue this Markov chain when it reaches 300,000 generations (ideally, we would run this much longer). 

Although there is evidence that the MCMC has not yet provided an adequate sample of the joint posterior probability density of parameters, because time is short, we will terminate terminate the analysis. 

As for the previous mixed models, we will next approximate the marginal likelihood of this mixed model specification. Set up and execute a stepping-stone analysis using the 
    
    ss

command. 

## Summarize and Analyze

MrBayes has some built-in tools for summarizing MCMC samples of trees and other parameters. The commands for performing these analyses are 
    
    sumt

and 
    
    sump

. The 
    
    sumt

command summarizes the samples of the tree topology and branch lengths and 
    
    sump

summarizes all of the other model parameters (_e.g._ base frequencies, shape parameter, etc.). We will begin by assessing the scalar parameters sampled by MCMC for our 3 different analyses using the 
    
    sump

command. By default this command will discard the first 25% of the samples as ‘burn-in’. Begin with the uniform analysis: Upon completion of the 
    
    sump

command, you will see a table listing the estimated marginal likelihoods of these analyses. This table also give the 95% credible interval of each parameter. This statistic approximates the 95% highest posterior density (HPD) and is a measure of uncertainty while _accounting for the data_ (MrBayes labels this value as 

95% HPD). More specifically, the probability that the true value of the parameter lies within the credible interval is 0.95 _given the model and the data_. 

Now that we have estimates of the marginal likelihood under each of our different models, we can evaluate their relative plausibility using Bayes factors. Use Table [ssTable] to summarize the marginal log-likelihoods estimated using the harmonic mean and stepping-stone methods. 

l c c c c &amp; &amp;  
&amp; &amp; &amp; &amp;  
[secUnif] uniform (&lt;math&gt;M_1&lt;/math&gt;) &amp;

&amp; &amp;

&amp;  
[secByGene] moderate (&lt;math&gt;M_2&lt;/math&gt;) &amp;

&amp; &amp;

&amp;  
[secExtremeP] extreme (&lt;math&gt;M_3&lt;/math&gt;) &amp;

&amp; &amp;

&amp;  
  


[ssTable] 

Phylogenetics software programs log-transform the likelihood to avoid [underflow](http://en.wikipedia.org/wiki/Arithmetic_underflow), because multiplying likelihoods results in numbers that are too small to be held in computer memory. Thus, we must use a different form of equation [bfFormula] to calculate the ln-Bayes factor (we will denote this value &lt;math&gt;\mathcal{K}&lt;/math&gt;): 

&lt;math&gt;\begin{aligned} \label{LNbfFormula} \mathcal{K}=\ln[BF(M_0,M_1)] = \ln[\mathbb{P}(\mathbf X \mid M_0)]-\ln[\mathbb{P}(\mathbf X \mid M_1)],\end{aligned}&lt;/math&gt;

where &lt;math&gt;\ln[\mathbb{P}(\mathbf X \mid M_0)]&lt;/math&gt; is the _marginal lnL_ estimate for model &lt;math&gt;M_0&lt;/math&gt;. The value resulting from equation [LNbfFormula] can be converted to a raw Bayes factor by simply taking the exponent of &lt;math&gt;\cal{K}&lt;/math&gt;

&lt;math&gt;\begin{aligned} \label{LNbfFormula2} BF(M_0,M_1) = e^{\cal{K}}.\end{aligned}&lt;/math&gt;

Alternatively, you can interpret the strength of evidence in favor of &lt;math&gt;M_0&lt;/math&gt; using the &lt;math&gt;\cal{K}&lt;/math&gt; and skip equation [LNbfFormula2]. In this case, we evaluate the &lt;math&gt;\cal{K}&lt;/math&gt; in favor of model &lt;math&gt;M_0&lt;/math&gt; against model &lt;math&gt;M_1&lt;/math&gt; so that: 

if &lt;math&gt;\mathcal{K} &gt; 1&lt;/math&gt;, then model &lt;math&gt;M_0&lt;/math&gt; wins 

if &lt;math&gt;\mathcal{K} &lt;/math&gt;, then model &lt;math&gt;M_1&lt;/math&gt; wins. 

Thus, values of &lt;math&gt;\mathcal{K}&lt;/math&gt; around 0 indicate ambiguous support. 

Using the values you entered in Table [ssTable] and equation [LNbfFormula], calculate the ln-Bayes factors (using &lt;math&gt;\mathcal{K}&lt;/math&gt;) for the different model comparisons. Enter your answers in Table [bfTable] using the harmonic-mean and the stepping-stone estimates of the marginal log likelihoods. 

l c c c c &amp; &amp;  
&amp; &amp; &amp; &amp;  
&lt;math&gt;M_1,M_2&lt;/math&gt; &amp;

&amp; &amp;

&amp;  
&lt;math&gt;M_2,M_3&lt;/math&gt; &amp;

&amp; &amp;

&amp;  
&lt;math&gt;M_1,M_3&lt;/math&gt; &amp;

&amp; &amp;

&amp;  
Supported model? &amp;

&amp; &amp;

&amp;  
  


[bfTable] 

Once you complete Table [bfTable], you will notice that the Bayes factor comparison indicates strong evidence in support of the highly partitioned model using both the harmonic mean and stepping-stone estimates of the marginal likelihoods. However, this does not mean that model &lt;math&gt;M_3&lt;/math&gt; is the _true_ partition model. We only considered three out of the many, many possible partitions for 2,659 sites (the number of possible partitions can be viewed if you compute the &lt;[math&gt;2659^{th}&lt;/math&gt; Bell number](http://www.wolframalpha.com/input/?i=bell+number\(2659\))). Given the strength of support for the highly partitioned model, it is possible that further partitioning is warranted for these data. In particular, partitioning the dataset by codon position for both atpB _and_ rbcL is an important next step for this exercise (consider taking some time on your own to test this model). 

Because of the computational costs of computing marginal likelihoods and the vast number of possible partitioning strategies, it is not feasible to evaluate all of them. New methods based on nonparametric Bayesian models have recently been applied to address this problem . These approaches use an infinite mixture model that places non-zero probability on _all_ of the countably-infinite possible partitions for a set of sequences. Bayesian phylogenetic inference under these models is implemented in the program [PhyloBayes](http://megasun.bch.umontreal.ca/People/lartillot/www/index.htm) and the [subst-bma](https://code.google.com/p/subst-bma/) plug-in for [BEAST2](http://beast2.cs.auckland.ac.nz/index.php/Main_Page) . 

Note that Bayes factors based on comparison of HM-based marginal likelihoods often _strongly_ favor the most extremely partitioned mixed model. In fact, the harmonic mean estimator has been shown to provide unreliable estimates of marginal likelihoods, compared to more robust approaches . Based on these studies, it is recommended that you avoid using HM-derived marginal likelihoods for Bayes factor comparisons. (The Canadian Bayesian Radford Neal says the harmonic mean is the “[worst Monte Carlo method ever](http://radfordneal.wordpress.com/2008/08/17/the-harmonic-mean-of-the-likelihood-worst-monte-carlo-method-ever/)”.) 

Next, summarize the tree topologies and branch lengths sampled by MCMC for each of the different analyses. Begin with the uniform analysis: The primary summary performed by 
    
    sumt

calculates the clade credibility values (_i.e._, bipartition posterior probabilities). These values are reported on an ASCII cladogram upon completion of the 
    
    sumt

command. 

Continue summarizing the other two analyses: 

Then quit MrBayes: 

The 
    
    sumt

command also writes the majority-rule consensus tree to a NEXUS tree file with the file-name extension 
    
    *.con.tre

. The trees in these files are also annotated with various branch- or node-specific parameters or statistics in an extended Newick format called NHX. We can use FigTree to visualize these summary trees. 

[uniformFigTree] 

## Exercise 1 – Batch Mode

If you wish to run this exercise in batch mode, the files are provided for you. Open the file 
    
    conifer_partn.nex

in your text editor. This NEXUS-formatted file contains a 
    
    MrBayes

block with all of the commands you entered for exercise 1. The NEXUS command “
    
    BEGIN

” specifies the type of block and all of the commands within a 
    
    MrBayes

block are directions for the analysis. The 
    
    MrBayes

block is then terminated by “
    
    end;

”. When including commands in a NEXUS block, these lines must be terminated by a semicolon “
    
    ;

”. For example, the first command we give the program is to log the screen output to file: You will notice that several of the commands that you entered separately above are combined into a single command in the file: The options for a single command, such as 
    
    prset

can span multiple lines as long as the last element is followed by a “
    
    ;

”. Furthermore, we have annotated each element of the MrBayes commands with comments, which are contained within square braces: 
    
    [this is a comment]

. 

The batch file allows you to save all of the commands for a single analysis and execute each command in succession without typing them in the command line. When executed in MrBayes, this file will provide the commands and MrBayes will execute each step of this exercise. 

You can carry out these batch commands by providing the file name when you execute the 
    
    mb

binary in your unix terminal (this will overwrite all of your existing run files). 

  


## References

Brown JM, Lemmon AR. 2007. The importance of data partitioning and the utility of Bayes factors in Bayesian phylogenetics. Systematic Biology. 56:643–655. 
