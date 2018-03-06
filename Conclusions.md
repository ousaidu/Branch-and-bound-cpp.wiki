# Can only solve small instances
This code finds in all cases an optimal solution just for small 0-1 Integer programming instances.
<p>When testing with a problem with 20 variables the solving process was interuppted after the time limit which was set to 100 seconds was reached.
<p>We observed in that case that the solution found with the BFS Strategy was not optimal but the one found with MLB strategy was the optimal one.But there is of course no garantee that it will be the case for each instance.

