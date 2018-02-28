# Branch and Bound for 0-1 integer programming in C++
This advanced software practicals goal is implementing the Branch and Bound method in C++
using the SCIP library to solve the linear relaxation.
##  0-1 Integer Programming Problem

Minimize c<sup>T</sup>x

<p>under
     <p>Ax &ge; b
     <p>x &ge; 0
     <p>and x<sub>i</sub> in {0,1} for i = 1,...,p

## The Branch and Bound Method:
For more information on branch and bound please check the [slides](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/praktikum.pdf) of the presentation.
# The Implementation

## The Problem instance: the MBP class
The problem data is stored in the class [MBP](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/MBP.hpp).

## Solving the LP relaxation: the LP Class
To solve it we wrote an LP-Solver using the Scip library the [LP class](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/LP.hpp).

## Subproblems:The node class
The subproblems are represented with the class [Node](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/node.hpp).
<p>It has a member of the class LP which represents the relaxed LP associated to the subproblem.

## The branch and bound tree
It is implemented as a linked list of [Nodes](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/node.hpp).

## The solving process
The solving happens in the [BranchandBound class](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/branchandbound.hpp).
<p>This class has members of the class [MBP](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/MBP.hpp) in which the problem data is stored, [Tree](https://github.com/ousaidu/Branch-and-bound-cpp/blob/master/src/tree.hpp) for the branch and bound tree.
<p>A strategy for branching can also be specified default being breadth first search.
<p>A time limit can also be specified after which the solving is suspended and the best actual solution output

