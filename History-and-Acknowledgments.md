## Some History and a Look Ahead

The RevBayes project was started in the summer of 2009 by Sebastian Höhna, John Huelsenbeck and Fred Ronquist. However, the history goes back all the way to 2005, when a group of Bayesian phylogeneticists met in San Diego to discuss the appropriate design of the next generation of Bayesian phylogenetics software, specifically the sequel to the widely used MrBayes 3. The group originally included Bret Larget, Donald Simon, John Huelsenbeck and Fred Ronquist. They were later joined by Marc Suchard. 

Eventually, the work led to the development of MrBayes 4, a pilot implementation of a computing environment for Bayesian phylogenetics. MrBayes 4 provided a simple computing language and had a sophisticated computational machinery for MCMC and Metropolis-coupled MCMC. Most of the programming on MrBayes 4 was done in 2005 to 2007 by Paul van der Mark, a postdoc in the Ronquist lab who had a computer science PhD from a compiler group in Leiden. Isabel Sanmartín and Ronquist used MrBayes 4 in some of the first Bayesian analyses of biogeography problems. 

In 2007, work started on a more stable, long-term code base. Huelsenbeck moved to Berkeley, met Michael Jordan, and discovered the graphical models formalism. Ronquist moved to Stockholm, where he developed the grammar for a more complete computing language. In 2009, when Höhna came to Stockholm as a PhD student in mathematical statistics under Tom Britton, more active work started on the new code base. It was decided to rename the project _RevBayes_ because it shared so little with MrBayes. An early version of the computing environment and a preview of the gui were presented at a workshop in Berkeley in the fall of 2011. Bastien Boussau, Tracy Heath, Michael Landis, and Nicolas Lartillot joined the development team in 2011-2014. 

A manuscript describing graphical model representation in phylogenetics was published in *Systematic Biology*. 

> Höhna, Heath, Boussau, Landis, Ronquist, Huelsenbeck. 2014. [Probabilistic graphical model representation in phylogenetics](http://sysbio.oxfordjournals.org/content/63/5/753). *Systematic Biology* 63:753–771. [(arXiv preprint arXiv:1312.2386)](http://arxiv.org/abs/1312.2386)

### Acknowledgments

Besides the developers, a large number of people have contributed ideas or input to the project. In particular, we would like to acknowledge Marc Suchard, Benjamin Redelings, Isabel Sanmartín, Brian Moore, Tanja Stadler, Chi Zhang, Johan Dunfalk, Laurent Guéguen, Daniel Ayres, Sibon Li, and Lars Arvestad. 

A [NESCent](http://nescent.org/) Academy Course called [**Phylogenetic Inference using RevBayes**](https://www.nescent.org/sites/academy/Phylogenetic_analysis_using_RevBayes) was held in August of 2014. We are extremely grateful for the enthusiasm and feedback we received from the 27 excellent workshop participants. Additionally, we would like to thank NESCent (and the US National Science Foundation) for funding and hosting our workshop. 

### Funding

Generous support has been provided by:
* Swedish Research Council Grant 2011-5622 (F.R.)
* US National Institutes of Health Grants GM-069801 and GM-086887 (J.P.H.)
* US National Science Foundation Grant DEB-1256993 (supporting T.A.H.)