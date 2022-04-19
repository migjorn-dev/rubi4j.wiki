# rubi4j

## The Project
Brute force analysis of so called Minicube aka Rubiks Cube 2x2x2 using Python and Neo4j.

## Motivation
I wanted to get some real python experience. Furthermore I want some real Neo4j experience. So I looked out for a reliable and already worked out dataset and came to the Minicube. I therefore planned to write an traversion routine for the minicube with python and load the results into a Neo4j database. After that I might be able to do some analysis on the dataset.

## Minicube Basics
The Rubiks Cube has been around for decades and therefore the very basics are easy to obtain. I got some information before I started from

 https://en.wikipedia.org/wiki/Pocket_Cube

If everything is going well we will have 3.674.160 nodes which is neither too big nor too small.

## Modelling Minicube
I started with some basic thoughts about how to store the Minicube in a given position. A position of the Minicube is called permutation or perm for short. A Minicube has six sides with four colours on each side and a total of six colors. Therefore a permutation can be represented by a 24 byte string with each byte representing a number between 0 and 5.

The sides will be named as on popular cube algorithm pages:
* F(Front)
* U(Up)
* R(Right)
* B(Back)
* L(Left)
* D(Down)

Imagine the mincube folded out on a flat surface. Each colored sticker can be numbered which can be done in various number of ways.
I decided to number the stickers the following way:

<pre>
#        DD                 00 01
#        DD                 02 03
#        BB                 04 05
#        BB                 06 07
#     LL UU RR       08 09  12 13 16 17
#     LL UU RR       10 11  14 15 18 19
#        FF                 20 21
#        FF                 22 23
#
# colors 0 1 2 3 4 5
</pre>

Threfore an unscrambled Minicube can be noted as the following string in Python:

 000011112222333344445555

## time needed
Inside the project is a routine which creates a bulk file. The bulk contains lines in the form of

 010113132222353544445050,U,010113222520335514344450

It has 11.022.480 lines and is around 550 MB of size. I used a core i7 to do the traversal. The code needed 3-4 seconds to process 100.000 cubes so the complete traversal was finished under three minutes of time which is fast enough for me.
