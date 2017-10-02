# Welcome to the Winter wiki!

## What is Winter?

Winter is the new and updated version of [Storm][] from [Esteban][] . It is a  2D Game Framework Development using FFI with [Chipmunk2D Physics Engine][].

## Motivation
Start exploring an unexplored area for Smalltalk as is the game development. Smalltalk is being used in Desktop and Web system applications, but lacks in game development.

## Target
Grant the posibility to develop games easily and have fun using Smalltalk!


## Arquitecture
<img src="images/arquitecture.png"> 

## Some Use cases
<img src="images/useCases.png"> 

## Installation
Build Chipmunk2D project, for Linux and MacOS libs are in libs folder. Must put them in same folder as Pharo image.
  
  - Then open a Playground and evaluate:

```smalltalk
Metacello new
  baseline: 'Winter';
  repository: 'github://apiorno/Winter:master/source';
  load
```

[esteban]: https://github.com/estebanlm
[storm]: https://github.com/cdlm/pharo-storm
[chipmunk2d physics engine]:https://chipmunk-physics.net/
