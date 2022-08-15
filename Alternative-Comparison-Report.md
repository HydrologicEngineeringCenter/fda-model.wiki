An alternative comparison report consists of the results of the without-project alternative and the user-selected with-project alternatives. The main result of the alternative comparison report is the distribution of damage reduced. 

## Distribution of Damage Reduced
The distribution of damage reduced is computed using the results of an alternative for each with-project condition, impact area, damage category combination for the distribution of average annual equivalent and expected annual damage reduced. The distribution of damage reduced is calculated for the two damage measures at the previously described levels using the following steps:
1. Randomly and independently sample a damage realization from the histogram of damage for the with and without-project condition. 
2. The difference in damage (damage reduced) is calculated and stored in a ConsequenceDistributionResult histogram, with all the functionality of the fda-statistics histogram. 

## Accessing Results
Each alternative comparison report compute method returns a ConsequenceDistributionsResults object. Examples of accessing alternative comparison report results can be viewed [here.](https://github.com/HydrologicEngineeringCenter/fda-model/blob/main/fda-model-test/unittests/AlternativeComparisonReportTests.cs)