# Java Framework Design
[Article](https://ac.els-cdn.com/S0167642305000900/1-s2.0-S0167642305000900-main.pdf?_tid=2fc7da94-0681-11e8-a851-00000aacb360&acdnat=1517401435_b0a603dd62df7cc862a946e8222b7c43)

## Notes
* frozen spot to denote a common (or shared) aspect of the family
* hot spot to denote a variable aspect of the family
* frozen spots
   * set of abstract and concrete base classes that collaborate in some structure
   * common behaviour
      * implemented by a fixed, concrete template method in a baseclass
* hot spots
   * represented by a group of abstract hook methods
   * template method calls a hook method to invoke a function that is specific to one family member
   * hot spot is realized in a framework as a hot spot subsystem
      * consists  of  an  abstract  base  class, concrete subclasses  of  that  base  class,  and perhaps other related classes
* two principles for framework construction