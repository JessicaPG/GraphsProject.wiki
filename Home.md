## Welcome to the GraphsProject wiki!
## Here you could find how to run the app step by step -- Let's begin!
***

1. Download graphs-jar-with-dependencies.jar and open a terminal app (console, shell ...).
2. Execute the .jar (and its main class) through the command -> 
    ``java -jar  graphs-jar-with-dependencies.jar org.AppPackage.App``
   What to expect?
`````
------------------------------
*     Choose an option       *
------------------------------

  1 - Dijkstra algorithm 

  2 - Kruskal algorithm  

  3 - Prim algorithm 

`````
3. Choose the algorithm you want to execute and follow the instructions. 
`````
1
Which is the source node (origin)?
A

Which is the destination node for computing the shortest path?
G

Is a directional graph? (true or false)
true

How many vertex have your graph?
7

Please, introduce each vertex's id as the example
A
B
C
----------
A
B
C
D
E
F
G

Introduce the weight of the edges as the example and press q to exit

A B 2
A D 1
B D 3
B E 10
C A 4
C F 5
D C 2
D F 8
D G 4
D E 2
E G 6
G F 1
q
`````
As a result of all the execution you would obtain (according in which option you choose) a table or tree and a new window with the graph introduced. For this example (Dijkstra), we could see: 

`````
____________________________________________________________________
| A     | B       | C       | D       | E       | F       | G       |
|===================================================================|
| (0,A) | (∞,A)   | (∞,A)   | (∞,A)   | (∞,A)   | (∞,A)   | (∞,A)   |
| (0,A)*| (2.0,A) | (∞,A)   | (1.0,A) | (∞,A)   | (∞,A)   | (∞,A)   |
| (0,A) | (2.0,A) | (3.0,D) | (1.0,A)*| (3.0,D) | (9.0,D) | (5.0,D) |
| (0,A) | (2.0,A)*| (3.0,D) | (1.0,A) | (3.0,D) | (9.0,D) | (5.0,D) |
| (0,A) | (2.0,A) | (3.0,D) | (1.0,A) | (3.0,D)*| (9.0,D) | (5.0,D) |
| (0,A) | (2.0,A) | (3.0,D)*| (1.0,A) | (3.0,D) | (8.0,C) | (5.0,D) |
| (0,A) | (2.0,A) | (3.0,D) | (1.0,A) | (3.0,D) | (6.0,G) | (5.0,D)*|
| (0,A) | (2.0,A) | (3.0,D) | (1.0,A) | (3.0,D) | (6.0,G)*| (5.0,D) |


A->A:      0.00
A->B:      2.00
A->C:      3.00
A->D:      1.00
A->E:      3.00
A->F:      6.00
A->G:      5.00

The shortest path from A to G is: 
[A, D, G]

`````
[This graph has been extracted from UOC's resources]