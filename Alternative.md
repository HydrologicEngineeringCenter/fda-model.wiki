An alternative consists of a period of analysis and two impact area scenarios: one impact area scenario for each analysis year of a given project condition. The project condition is tracked by the user. The primary result at the alternative level is average annual equivalent damage. 

## Average Annual Equivalent Damage
The distribution of average annual equivalent damage is calculated for a user-defined discount rate in the following steps for a user-defined number of iterations:
1. An EAD realization is sampled from the histogram of EADs for each analysis year. 
2. EAD is interpolated for each year between the two analysis years and held constant through to the end of the period of analysis to produce a series of EAD. 
3. The EAD series is then amortized to compute average annual equivalent damage. 