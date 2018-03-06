# The BranchandBound Class

the class BranchandBound:
```cpp

private:
    //Time limit after which the solving should be interuppted
    //in seconds
    double limit;
    //the Solving status
    MBPSolvingStatus solvingStatus;
    //The solution status
    MBPSolutionStatus solutionStatus;
	//MBP Problem to solve
	MBP* problem;
	//Branch and Bound tree
	BandBTree* tree;
	//best feasible solution found(upper bound)
	double *upperBound;
	//The lower bound which is the minimum value of an solution to relaxation among
	//the actual nodes
	//double lowerBound;
	//lower bound
	double lowerBound;
	//State in the problem(are we finished solving)
	bool state;
	//the strategy thet will be used for choosing candidates
	//the standard being bfs
	Strategy strategy;
	//Candidates for branching
	//std::vector<Node> candidates;
	//The time of solving in seconds
	double duration;
```
The tree member is a pointer to the Branch and Bound tree which is a linked list of Nodes.

## The problem data
the problem data is contained in the member
```cpp
MBP* problem
```
## The copyLP() Method
It allows to get a new LP object with the same constraints variables etc to which we can then add a new constraint for branching.
## Branching 
One of the principal methods of this class.
We are given a Node.We first find the Variable that should be branched on with the following method.
```cpp
int BranchandBound::getVarToBranch(Node* n)

```
Since the variables are always branched in the same order we just find the number of variables that have been branched on the node.
<p>Which can be found by checking the number of constaints of the LP associated to the Node.
```cpp
                std::vector<double> temp;
		temp.resize(this->problem->getNvar());
		temp[i]=1.0;//i is the index of the variable we branch on
		//Create right subproblem with additional constraint that the given variable 
		//is equal to 1
		if(j==1)
		{
		    right = new Node(n, NULL,NULL);
		    n->setRightChild(right);
		    right->setLp(this->copyLP(n->getLp()));
		    right->getLp()->addConsToLP(EQUAL, 1.0,temp);
		}
```
## Bounding

