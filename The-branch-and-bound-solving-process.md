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
The tree attribute is a pointer to the Branch and Bound tree which is a linked list of Nodes.

## The problem data
the problem data is contained in the attribute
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
Since the variables are always branched in each path in the same order we just need the number of variables that have been branched on the node.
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
After the linear relaxation of a Node has been solved compare the optimal solution with the lower and upper bound and in the appropriate case prune the node  and set new upper bound if appropriate in this case.
Node* BranchandBound::bestNode is set to this Node.
```cpp
if(this->isFeasible(n))
             {
			      //if the optimal solution of the subproblem is feasible and less than the upper bound
			      //we prune the node.And its objective value is the new upper bound
			     
				  if(opt < *(this->upperBound))
				  {
					    delete upperBound; 
						upperBound = new double(opt);
						tree->setBestNode(n);
						n->getLp()->displaySol();
						...
						
				  }
				  n->prune();
				  
					    
			 }    
					        
						
		}
```
## The BranchandBound::solve() Method
The solving of the 0-1 Integer Programming problem happens inside this method.
First the original problem is relaxed then solved.
It is then added to a candidate List the next steps depend on the branching Strategy.
### BFS Branching strategy
In each step all the candidates in the List(which all have same level starting from root) are branched on and the subproblems we get are bounded then added to a new candidate list.
### MLB Branching strategy
In each step the problem with the lowest lower bound is chosen and branched on.
## Outputting the solution
This is done with:
```cpp
void BranchandBound::showOptSol()
```