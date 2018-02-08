The nextgen-solitaire repository contains the latest manifestation of applying Combinatory Logic Synthesis (CLS) to synthesize Java Solitaire variations in a product line.

# History

We have developed a number of prototype tools for applying CLS to synthesizing Solitaire Product Line members. The genesis of the idea occurred at a Dagstuhl Seminar [[Design and Synthesis from Components (June 2014)|http://www.dagstuhl.de/de/programm/kalender/semhp/?semnr=14232]].

Researchers [[Jakob Rehof|http://ls14-www.cs.tu-dortmund.de/cms/en/staff/profs/Rehof]], [[Boris Düdder|http://diku.dk/english/staff/?pure=en/persons/575423]] and [[George Heineman|http://www.cs.wpi.edu/~heineman]] put together two independent research streams:

1. [[Using Inhabitation in Bounded Combinatory Logic with Intersection Types for Composition Synthesis [Boris Düdder (Technical University of Dortmund), Oliver Garbe (Technical University of Dortmund), Moritz Martens (Technical University of Dortmund), Jakob Rehof (Technical University of Dortmund), Paweł Urzyczyn (University of Warsaw)]|https://arxiv.org/abs/1307.8203]]
2. [[An Instance-Oriented Approach to Constructing Product Lines from Layers [Heineman(WPI)]|ftp://ftp.cs.wpi.edu/pub/techreports/pdf/05-06.pdf]]

The Solitaire Product Line example is the result of this combined effort.

## V0.6 using synthesis tool developed by Boris Düdder
We started with a tool developed by Boris Düdder as part of his PhD dissertation **[[Automatic Synthesis of Component & Connector-Software Architectures with Bounded Combinatory Logic, 2014|https://eldorado.tu-dortmund.de/handle/2003/33659]]**.

The first working iteration (LaunchPad-v0.6) was completed in November 2014, using a standalone F# executable on a Windows platform which synthesized three different variations -- FreeCell, Narcotic and Klondike.

This was constructed from a library as follows:

* narcotic
> * [[narcotic.inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-narcotic-narcotic.inhab]]
> * [[narcotic.scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-narcotic-narcotic.scs]]
* solitaire
> * [[Solitaire.inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-Solitaire.inhab]]
> * [[Solitaire.scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-Solitaire.scs]]
> * moves
> > * DeckMove.{[[inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-moves-DeckMove.inhab]], [[scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-moves-DeckMove.scs]]}
> > * PileMove.{[[inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-moves-PileMove.inhab]], [[scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-moves-PileMove.scs]]}
> > * ResetDeckMove.{[[inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-moves-ResetDeckMove.inhab]], [[scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-moves-ResetDeckMove.scs]]}
> * controllers
> > * ColumnController.{[[inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-controllers-ColumnController.inhab]], [[scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-controllers-ColumnController.scs]]}
> > * DeckController.{[[inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-controllers-DeckController.inhab]], [[scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-controllers-DeckController.scs]]}
> > * PileController.{[[inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-controllers-PileController.inhab]], [[scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-solitaire-controllers-PileController.scs]]}

The above structure decompose the problem into a number of independent files, which are imported by [[narcotic.inhab|https://github.com/combinators/nextgen-solitaire/wiki/v06-narcotic-narcotic.inhab]] and [[narcotic.scs|https://github.com/combinators/nextgen-solitaire/wiki/v06-narcotic-narcotic.scs]].

## V1.0 using LaunchPad plugin in Eclipse 

The paper **[[Towards migrating object-oriented frameworks to enable synthesis of product line members|https://dl.acm.org/citation.cfm?id=2791076]]** describes the initial prototype of a tool developed to work with product lines.


