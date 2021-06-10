# Introduction

text

# Methods

### Sorting & Shuffling:

The overall efficiency of the entire process is based not only on accuracy but also speed, and the speed of the overall process not only relates to the method of processing pre-selected pools & pairs, but also how those pools and pairs were ordered and created themselves. 

**Shuffling:**

Shuffled lists used in the Random Mating Pool, Semi-Random Mating Pool, etc use the computer-based, modern version of the Fisher-Yates shuffling algorithm which runs at a time complexity of _O(n)_, up from _O(n<sup>2</sup>)_ in the more naïve version.

**Sorting:**

The use of a sort was pre-selected. A **bubble sorting** algorithm was the first sorting implementation that came to mind, however upon looking into it it is immediately evident that bubble sorting is an inefficient sorting method and other sort options such as **mergesorts** and **timsorts** would likely suit as much more efficient options. 

![](https://i.imgur.com/ejgAzZt.png)

> **Bubble Sort** complexity

Timsorts use an insertion sorting method, making merge sorts asymptotically faster than timsort up to a certain threshold. Timsorts, being based on merge sorts, can prove to be faster when dealing with the right-sized data chunks. Real world examples seem to utilise a hybridised technique, using divide-and-conquer methods such as merge sort for large sets of data before sorting the smaller pieces with an insertion method. Sorting in this project utilising a C# port of the Python timsort by Tim Peters, ported by Josh Block.

![](https://i.imgur.com/pWYJsKY.png)

> **Merge Sort** complexity

![](https://i.imgur.com/b5wz4lw.png)

> **TimSort** complexity


### Crossover Operators:

_Crossover remains the core concept of Genetic Algorithms. The use of different Crossover Operators allows for different and tuned methods of approach to the reproductive recombination of the algorithm._

* **One Point Crossover:**
This Crossover Operator returns a list of children whose chromosomes have been crossed at a supplied or randomly chosen single point in their parent's chromosome.

* **_k_-Point Crossover:**
This Crossover Operator returns a list of children whose chromosomes have been crossed k-times at supplied or randomly chosen points in their parent's chromosome.

* **Uniform Crossover:**
Summary Pull: This Crossover Operator creates a list of children whose genes are randomly chosen from their parents' on a per-gene basis with a weighted rating.

* **Whole Arithmetic Crossover:**
This Crossover Operator creates a list of children whose genes are a weighted average of both parents from the breeding parents pair.
Child weighting should range between [0.0f, 1.0f], with the extremes fully favouring the genes of parent A or parent B respectively. If both children use the standard 0.5f weight, both children will be identical copies of one another and the perfect average of both parents.

* **Single Arithmetic Crossover:**
This Crossover Operator creates a list of children whose genes are identical to one parent of the breeding pair except at the crossover point where that gene is a weighted average of both parents.
Child weighting should range between [0.0f, 1.0f], with the extremes fully favouring the genes of parent A or parent B respectively. If both children use the standard 0.5f weight, both children will be identical copies of one another and the perfect average of both parents.

* **Simple Arithmetic Crossover:**
This Crossover Operator creates a list of children whose genes are identical to one parent of the breeding pair before the crossover point, and a weighted average of both parents after the crossover point.
Child weighting should range between [0.0f, 1.0f], with the extremes fully favouring the genes of parent A or parent B respectively. If both children use the standard 0.5f weight, both children will be identical copies of one another and the perfect average of both parents.

* **Davis’ Order (OX1) Crossover:**
Davis’ Order is intended to make permutation based crossovers more workable by recording data of the transmission. For child A a middle allele set is chosen from parent A, while parent B’s non-present remaining alleles are wrapped around the central set. The inverse operation is performed on the second child.


### Mating Pools:

_Evaluate the effect different methods for selecting a mating pool from the general population will have on the speed or number of generations needed in finding the optimal solution._

* **Fittest Selection:**
The mating pool is selected out of the fittest individuals in the last generation of the population.

* **Random Selection:**
The mating pool is selected out of random individuals from the last generation of the population.

* **Semi-Random Selection:**
The mating pool is selected out of the fittest individuals of the last generation of the population, with a f


### **Breeding Pairs:**

_Evaluate the effect of breeding pair selection methods from within a designated mating pool on the speed or number of generations needed in finding the optimal solution._

* **Fitness Pairing:**
Breeding pairs are chosen from the mating pool based on their fitness scores.

* **Sequential Pairing:**
Breeding pairs are chosen from the mating pool based solely on their index in the mating pool.

* **Narrow Random Pairing:**
Breeding pairs are selected randomly from the mating pool.

* **Broad Random Pairing:**
Breeding pairs are selected randomly from the full population.

* **Equity Pairing:**
Breeding pairs are selected from the mating pool by a combination of highest and lowest scores.

* **Alpha-A Pairing:**
Breeding pairs are created from a mating pool where one of the parents is always the entity with the highest scoring fitness score, including an asexually reproduced clone.

* **Equal Prince Pairing:**
This Breeding Pair Selector returns pairings where the even numbers alternate between the two fittest parents, while the odd numbers descend sequentially through the remaining fittest entities. The two fittest entities each become a parent, breeding with half of the remaining mating pool by alternating descending fitness scores.

* **Unequal Prince Pairing:**
This Breeding Pair Selector returns pairings where the first half of the even numbers contains the most fit parent, while the latter half contains the second most fit parent. The odd numbers descend sequentially through the remaining fittest entities. The two fittest entities each become a parent, breeding with half of the remaining mating pool where the remaining fittest breed with the Prince A, whilst the lowest half breed with Prince B.


### Testing

The provided tests were run on a Windows 10 PC with a Ryzen 5 2600 six-core CPU @ 3.40 GHz, an NVIDIA 1070 Ti GPU, and 16 GBs of DDR4 RAM running Unity 2019.3.14f1 in editor mode and so should be at best taken to be relatively indicative.


# Sources & Tutorials

* Serpa, Y.R., (2020) _Advanced Tools Lecture 004: Artificial Intelligence & Pac-Man_ [PDF] 

* Serpa, Y.R., (2020) _Advanced Tools Lecture 007: Machine Learning & Deep Learning_ [PDF]

* TutorialPoint. (n.d.) _Genetic Algorithms_
https://www.tutorialspoint.com/genetic_algorithms

* Wikipedia: Crossover:
https://en.wikipedia.org/wiki/Crossover_(genetic_algorithm)

* Dr Yaghini, M. (2009) _The Component of Genetic Algorithms_ [PDF] Retrieved from:
http://webpages.iust.ac.ir/yaghini/Courses/AOR_881/Genetic%20Algorithms_04.pdf

* Wagester, T., Glasener, K., Ohlhorst, S. (n.d.) _Urban Agriculture— Cultivating ‘Life’ in the City:
Building Blocks to Ensure Intended Impacts and Growth_ [PDF] Retrieved from:
https://www.soils.org/files/science-policy/caucus/briefings/urban-ag.pdf

* Dr Githinji, L. (n.d.) _Building Healthy Soils for Urban Farming_ [PDF] Retrieved from:
https://static1.squarespace.com/static/56bb6533c2ea51c6431244f6/t/5a09a4998165f515507d286d/1510581404253/Building+Healthy+Soil+for+Urban+Farming.pdf

* Kelly, W.T. & Boyhan, G.E. (2013, December 7) _Commercial Tomato Production Handbook_ University of Georgia Extension:
https://extension.uga.edu/publications/detail.html?number=B1312&title=Commercial%20Tomato%20Production%20Handbook#:~:text=Most%20cultivated%20tomatoes%20require%20around,70%20degrees%20F%20at%20night.

* Grow Appalachia (n.d.) _Feeding Your Plants_ 
https://growappalachia.berea.edu/2019/05/02/feeding-your-plants/

* Departament de matemàtiques - Universitat Autònoma de Barcelona (n.d.) _Order Crossover (OX)_ [PDF] Retrieved from:
http://mat.uab.cat/~alseda/MasterOpt/GeneticOperations.pdf

* Starkweather, T., McDaniel, S., Mathias, K. E., Whitley, L. D., & Whitley, C. (1991, July). _A Comparison of Genetic Sequencing Operators._ In _ICGA_ (pp. 69-76).

* The Sill. (n.d.) _Everything You Need To Know About Lighting_ 
https://www.thesill.com/blogs/plants-101/lighten-up
