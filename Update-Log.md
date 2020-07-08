### **Update Log:**

***

### Update 0.1.10
_Core Functionality_

* \+ Added new UI icons
* \+ Allowed all Genetic code to work with Generics of type GeneticEntity
* \+ Added a Decimal helper class for number formatting
* \+ Added new events
* \+ Added callback that allows the UI to update before an Evolve set is run
* \+ Added SunArgs
* o Fixed bugs in Garden where incorrect data was being loaded
* \+ Added IMutator, Mutator, and a set of subclasses for selectable Genetic Mutators
* \+ Added numerous public properties for data access
* \+ Added more methods to UIControl and Reflect to supply basic functionality to the program
* o Inversed the Compare function in GeneticEntityCompareable to sort highest values towards the front of the array
* \+ Added a TimeLogger for measuring the algorithm's speed
* o Fixed numerous errors and bugs which prevented a proper gen sim
* \+ Added the ability to specify how many times the sim is run, and a two UI buttons to select x1 and x1000 options

### Update 0.1.9

`Release/AssessmentBuild`

_Minor text formatting_

* o Fixed minor text errors

### Update 0.1.8

`Feature/UIExpansion`

_UI and event flow_

* o Fleshed out UI
* \+ Added more events
* \+ Added responses for UIReflect events

### Update 0.1.7

`Feature/GeneticTesting`

_Testing Operators_

* \+ Added TimeArgs
* \+ Added a logic flow for testing
* \+ Added numerous Properties to pull class data

### Update 0.1.6

`Feature/Dirt`

_App Framework_

* \+ Added Garden, Bed, Patch, Plant and Soil classes which govern how the garden works

### Update 0.1.5

`Feature/UserInterface`

_UI and EventQueue_

* \+ Added the Roboto Mono typeface
* \+ Created the application UI
* \+ Added classes for UI control and view
* \+ Imported a custom EventQueue
* \+ Created a custom EventArgs arg

### Update 0.1.4

`Feature/GeneticEvolution`

_Davis' Operator_

* \+ Added a currently unfinished start of the Davis' OX1 Crossover Operator. Returns null int[] as of now

* o Fixed a bug using incorrectly gene index variables in the Uniform Crossover Operator

### Update 0.1.3

`Feature/GeneticEvolution`

_Operator and Arithmetic base classes, and 2 new COs_

* \+ Added 2 new Crossover Operators in Single and Simple Arithmetic
* \+ Added a base class for all Crossover Operators to inherit from, reducing duplicate code in the crossover algorithm
* \+ Added an Arithmetic Crossover base class that allows all Arithmetic-styled Crossovers to inherit from, reducing duplicate code

### Update 0.1.2

`Feature/GeneticEvolution`

_New Operators and Selectors_

* \+ Added summaries to classes and methods
* \+ Added an interface for Crossover Operators
* \+ Added 4 new CrossoverOperators (One Point, K, Uniform, and Whole Artithmetic)
* \+ Added an Interface for BreedingPair selectors
* \+ Added 7 BreedingPair selectors (Unequal Prince, Equal Prince, AlphaA, Equity, Fittest, NarrowRandom, Sequential)
* \+ Added a new PoolSelectors (Full)
o Cleaned and commented code
o Renamed the namespace from VOSSK to VUSSK

### Update 0.1.1

`Feature/GeneticEvolution`

_Core Foundation_

* \+ Added GeneticEntity class to store entities processed by the genetic algorithm
* \+ Added an interface for mating pool selectors and two implementations of that interface; Random and Fitness
* \+ Added the TimSort library for efficient shuffling of elements