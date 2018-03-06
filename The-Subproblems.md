# The Node class
Each subproblem is represented as a Node.
```cpp
class Node

private:
    //Value of the objective function of the subproblem associated to the node
    //Which is the solution of the relaxed problem
    double optObjFunct;
    //Subproblem associated to this node 
    LP* lp;
    //lower bound 
    double lowerBound;
    //Father of the node
    Node* father;
    //Left child
    Node *left;
    //Right child
    Node* right;
    //Is this node pruned
    bool pruned;
    //Has this node been solved and completely branched
    bool processed;
	
	//To store the Values of the variables in a solution
	std::vector<double> sol;
	//the status of the node
	NodeStatus status;
```
Each problem has a member LP* lp which is the relaxation associated to the subproblem.
# Branch and Bound Tree
It will be a linked list of nodes.
Each node is linked to its to Child Nodes which are the two subproblems built by branching on 0 and on 1 on a given binary variable.

