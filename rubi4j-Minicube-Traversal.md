# Traversal

A 2x2x2 cube has three axes to move a side. We define a side move as a 90 degrees clockwise move of the side. Clockwise means if you look at the side to be moved it will be rotated clockwise. Of course each side can be moved in three different ways, 90, 180, 270 degrees. But this is covered, we simply note the permutation in between if we want to rotate e.g. 270 degrees.

The cube itself can be flipped around without changing the permutation in itself. To avoid permutations which represent each other by a different orientation the traversal will be done by keeping one corner in place all the time. The corner is the one holding the colors 0-1-2 which is stored in the notation on the positions 2-4-8.

To achieve this any given permutation has three valid side moves to reach other permutations. We obtain these permutations by doing a side move either UP, RIGHT or FRONT. Metacode for the traversal will look like this:

<pre>
start with unscrambled cube
queue unscrambled cube
as long as queue is not empty
    get father permutation from queue
    for the sides UP, RIGHT, FRONT
        do side move on father permutation, calling it son permutation
        check if we processed son permutation
            no: put son permutation in queue
        note way from father permutation via side to son permutation
</pre> 

Following this algorithm we will reach all possible permutations. As it is the plan to implement a graph database using permutations as nodes and side moves as edges this will do it.