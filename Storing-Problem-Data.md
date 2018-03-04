# The MBP Class
```cpp
class MBP
 private:
  
	//Number of variables 
	int n_var;
	//Objective function the vector c
	std::vector<double> objective;
	
	//The A matrix
	std::vector <std::vector<double> > mat;
	
	//The vector of the constraints, b
	std::vector<double> constr;
	
	//says if the variable x_i is binary 
	std::vector<bool> binary;
	
	//Indexes of binary variables
	std::vector<int> bin_vars;
```
The data of the MBP problem is stored inside this class.
<p>The constraints, the objective function, the matrix of the problem and the indexes of binary variables are stored in with this class.