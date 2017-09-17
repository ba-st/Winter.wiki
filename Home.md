# Welcome to the Storm2 wiki!

## What is Storm2?

Storm2 is the second version of [Storm][] from [Esteban][] . It is a small 2D Game Framework Development using FFI with [Chipmunk2D Physics Engine][].

## Motivation
Start exploring an unexplored area for Smalltalk as is the game development. Smalltalk is being used in Desktop and Web system applications, but laks in game development.

## Target
Grant the posibility to develop games easily and have fun using Smalltalk!


## Arquitecture
<img src="images/arquitecture.png"> 

## Some Use cases
<img src="images/useCases.png"> 

## Installation
Build Chipmunk2D project, for Linux 64bits lib is in libs64 folder. Must put them in same folder as Pharo image.
  
  - Then open a Playground and evaluate:

```smalltalk
Metacello new
  baseline: 'Storm';
  repository: 'github://alvarop100/Storm2:master/source';
  load
```

[esteban]: https://github.com/estebanlm
[storm]: https://github.com/cdlm/pharo-storm
[chipmunk2d physics engine]:https://chipmunk-physics.net/
