= Thoughts =
My first try was to insert each found edge between two permutations when it was discoverd. Doing this the traversal would have taken 90+ hours. To avoid this I decided to store everything in a bulk file which will be loaded via the CSV module of Neo4j in a faster way.

I use a dictionary to note which permutation has been seen by a simple try/expect statement. I assign each permutation a number which is 0 if the permutation has occured but is not yet processed, 3 if the three sides UP, FRONT, RIGHT have been moved and if the permutation isn't a key inside the dictionary it is new. Python has no limitations for dictionaries so this looks quite suitable.

= Pitfalls =
== lists in Python ==
I struggled implementing the cube movements. Inside the minicube class the cube permutation is represented by a list. I learned the hard way that copying lists can be done in several ways and not all of them produce independent copies. Finally I used

 tmp = perm[:]

to copy the perm list representing the current cube permutation to a temporary list inside the subroutines. If you are a Python veteran you will probably laugh at me - but it took me some time to figure out my misunderstanding how Python handles list and how copies are produced.

== dynamic relations with LOAD CSV ==
It is not possible to do dynamic relation naming with neo4j Cypher command LOAD CSV. You need to use a workaround - apoc plugin in this case. apoc stands for Awesome Procedures on Cypher and I liked it very much.