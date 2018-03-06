# Solving linear relaxation with SCIP
We wrote  a scip LP solver.
<p>We start with an empty LP then add the variables then the constraints.
<p>The class LP.

```cpp
private:


        
    //Number of continuous variables
    size_t n_vars;
    
    //Number of constraints of the LP
    size_t n_cons;
    
    //Variables of the LP
    std::vector<SCIP_VAR*> vars;
    
    //Constraints of the LP
    std::vector<SCIP_CONS*> constraints;
    
    //Objective Sense of the LP
    ObjSense objSense;
    
    //Solution of the LP with sol[i] being the value of the i.th variable 
    std::vector <double> sol;
    
    //pointer to scip structure
    SCIP* scip;
    
    //Objective value of the optimal solution
    double objectiveOpt;
    
    //Status of the solving
    LPSolvingStatus status;
    
    //Has the problem already been built
    //Constraints and objective function have been set to the existing variables
    bool built;
    
    //Matrix c of the LP
    std::vector< std::vector <double> > mat;
    //Constraints of the LP
    //Here we will store informations about the constraint
    //That we will be able to check 
    std::vector<Cons*> cons;
```
To use scip we have a pointer to scip.
```cpp
SCIP *scip
```
We have members to store the constraints and variables of the scip problem
```cpp
std::vector<SCIP_VAR*> vars;
std::vector<SCIP_CONS*> constraints;
```
# Adding Variable to the LP
```cpp
void LP::addVarToLP(VarType vType, double objective)
{
	SCIP_VAR* scip_var;
	
	switch(vType)
	{
		case BINARY:
		{
	        // create  the variable to the problem
            SCIP_CALL_EXC( SCIPcreateVar(scip, & scip_var,"", 0.0, 1.0, objective, SCIP_VARTYPE_BINARY, TRUE, 
               FALSE, NULL, NULL, NULL, NULL, NULL) );
            
           // add the variable to the problem
           SCIP_CALL_EXC( SCIPaddVar(scip, scip_var) );
           
           //Store the variable for later access
           vars.push_back(scip_var);
           //Create the new constraint
           
			}
			break;
		...
		case CONTINUOUS:
		{
			// create  the variable to the problem and suppose there are no supplementary conditions 
                        //to the variable
             SCIP_CALL_EXC( SCIPcreateVar(scip, & scip_var,"", 0, SCIPinfinity(scip), objective, 
                  SCIP_VARTYPE_CONTINUOUS, TRUE, FALSE, NULL, NULL, NULL, NULL, NULL) );
             
             // add the variable to the problem
             SCIP_CALL_EXC( SCIPaddVar(scip, scip_var) );
             
             //Store the variable for later access
             vars.push_back(scip_var);
			}
			break;		
		}
		//Update the number of variables of the problem
		n_vars++;
		//After adding the new variable constraint have yet to be defined
		built = false;	
		
	}
```
The scip methods  SCIPcreateVar() and SCIPaddVar() are used.
# Add Constraint to the scip problem
```cpp
SCIP_CONS* scip_cons;
	mat.resize(n_cons+1);
	for(size_t i=0;i<(n_cons+1);i++)
	    mat[i].resize(n_vars);
//Create constraint
		    SCIP_CALL_EXC( SCIPcreateConsLinear(scip, & scip_cons, "", 0, NULL, 
                NULL,val,SCIPinfinity(scip) ,TRUE, TRUE, TRUE, TRUE, TRUE, FALSE, FALSE, FALSE, FALSE, FALSE) );
		    //Add scip variable to the scip constraint
		    for(size_t i=0;i<coef.size();i++)
		    {
				SCIP_CALL_EXC( SCIPaddCoefLinear(scip, scip_cons, vars[i], coef[i]));
				mat[n_cons][i]=coef[i];
			}
			//add the constraint to the problem
			SCIP_CALL_EXC( SCIPaddCons(scip, scip_cons));
			// store the constraint for later access
                        constraints.push_back(scip_cons);	
			//Add new constraint to the constraint list
			Cons *temp = new Cons(GREATER_EQUAL, val, n_cons);
			cons.push_back(temp);
```
We create constraints with
```cpp
SCIPcreateConsLinear()
```
For each variable we add its coefficient in the line corresponding to this constraint.
```cpp
SCIPaddCoefLinear()
```
# Solving the SCIP problem
The solve method is called to this effect.
```cpp
void LP::solve()
```
It uses the scip methods
```cpp
SCIPsolve(scip);
SCIPgetBestSol(scip);
SCIPgetSolVal(scip, sol, vars[i]);
SCIPgetSolOrigObj(scip, sol);
```
To solve the scip problem and access to the value of the variables of the optimal solution and the optimal objective value.
# Display the solution
The method void LP::displaySol() is called to this effect.
<p>It displays the values computed in the LP::solve() method.