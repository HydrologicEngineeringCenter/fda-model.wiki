A [simulation](https://github.com/HydrologicEngineeringCenter/fda-model/blob/12ecd6242b9ed7077b86a7eac4f52b7e4cc9db4f/fda-model/compute/ImpactAreaScenarioSimulation.cs) combines a series of relationships to produce a distribution of expected annual damage estimates and project performance statistics. A simulation must have the first relationship describe the range of natural variability as a probability from 0 to 1. There must only be one relationship that is probability value, e.g. Flow Frequency or a Stage Frequency Relationship. The compute allows for optional relationships of Flow Transform (to describe the impact of Regulation on a flow frequency relationship), Flow Stage (to relate a flow to a stage value), an Interior Exterior function (to describe the difference in elevation in the river related to the overbank), and a Levee Fragility curve (to describe the geotechnical performance of a levee structure). 

# Input Functions
These curves are combined with the required relationships of Stage Damage to ultimately produce a Damage Frequency Relationship. The Damage Frequency relationship is then integrated.

## Flow Frequency
A statement of the range of annual maximum series flows across the range of natural variability. For more detail see the page dedicated to [Flow Frequency](https://github.com/HenryGeorgist/fda-model/wiki/Flow-Freqeuncy).

## Stage Frequency
An optional relationship, if Flow Frequency is not provided, that describes the range of annual maximum series stage across the range of natural variability.

## Flow Transform
A relationship that describes the impact of some regulation of the floodplain, it describes how inflow relates to outflow (outflow can be expressed with uncertainty) this is an optional relationship if Flow Frequency is provided, and not capable of being used if Stage Frequency is provided..

## Stage Flow 
A relationship that describes how flow relates to stage at a location. This relationship is required if Flow Frequency is provided, and not capable to be utilized if Stage Frequency is provided. The stage can be expressed with uncertainty for a given flow.

## Interior Exterior
An interior Exterior relationship is an optional relationship to show how the interior stage relates to overbank stage, it is useful in areas where the contributing volume of the channel is substantially less than the overbank or in areas where the channel is perched. The exterior stage can be expressed with uncertainty

## Levee Fragility
A levee fragility curve is an optional relationship that describes the performance of a levee. It is probability-probability, representing probability of loading, and probability of poor performance (water getting to the damageable area). This relationship allows the performance to be expressed with uncertainty and is multiplied against the resulting damages of the damage frequency relationship to reduce the damages by 1-probability of poor performance in the probability range of the levee's performance. 

## Stage Damage
The stage damage relationship describes the damage for a given stage, and damage can be expressed with uncertainty. There may be many stage damage relationships per simulation, each specified by a "damage category". All damage categories in a given simulation are summed into a total damage category. The total damage category is used for convergence testing on EAD.

# Accessing Results
A simulation Compute returns a Results object. The results are stored in the PerformanceByThresholds and ExpectedAnnualDamageResults properties of the Results object. 

## ExpectedAnnualDamageResults
Expected annual damage (EAD) results are stored in a dictionary of threadsafe inline histograms where the key is the (string) name of the damage category. There are two properties with which EAD results are obtained: MeanEAD and EADExceededWithProbabilityQ. Each require the string damage category name as an argument, EADExceededWithProbabilityQ also requires the exceedance probability. Examples of accessing expected annual damage results can be viewed [here.](https://github.com/HydrologicEngineeringCenter/fda-model/blob/main/fda-model-test/unittests/simulationShould.cs)

## PerformanceByThresholds 
PerformanceByThresholds stores results in a dictionary of thresholds where the (integer) key is the threshold ID. The purpose of this object is to collect all thresholds in one object. 

## Threshold
A threshold stores results in a ProjectPerformanceResults object for a given simulation. 

## ProjectPerformanceResults
ProjectPerformanceResults stores results as a histogram of AEPs and a dictionary of threadsafe inline histograms where the key is a (double) standard non-exceedance probability. The standard non-exceedance probabilities are .9, .98, .99, .996, and .998. The primary AEP results can be obtained using the MeanAEP, MedianAEP and AssuranceOfAEP methods. The AssuranceOfAEP method requires the (double) exceedance probability as an argument. Conditional non-exceedance probability results are obtained from the ConditionalNonExceedanceProbability method which accepts one of the above listed standard non-exceedance probabilities as an argument. 
Examples on accessing project performance results can be viewed [here.](https://github.com/HydrologicEngineeringCenter/fda-model/blob/main/fda-model-test/unittests/PerformanceTest.cs)
