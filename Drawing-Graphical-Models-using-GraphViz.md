In RevBayes you can generate a file in the [DOT](http://en.wikipedia.org/wiki/DOT_(graph_description_language)) graph-description language. This file can then be opened and viewed in the program [GraphViz](http://www.graphviz.org/) or in an [online GraphViz viewer](http://www.webgraphviz.com/).

##Example

Let's create a model where our observed value is drawn from a gamma distribution, where the hyper parameters of the gamma distribution are each given exponential hyperpriors. In the Rev language we would specify our model:
```
> alpha ~ dnExponential(1)
> beta ~ dnExponential(0.5)
```
