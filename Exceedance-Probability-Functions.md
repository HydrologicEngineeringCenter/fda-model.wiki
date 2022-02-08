An exceedance probability function is either a flow- or stage-exceexance probability function. There are two approaches: analytical or graphical. Analytical functions are defined by a distribution and describe flow-exceedance probability. Graphical functions can be either flow- or stage-exceedance probability. 


## Analytical 
Flow Frequency relationships are defined by a distribution. That distribution can be defined in two ways, as a LogPearsonIII distribution for unregulated headwater locations, or as an Empirical Distribution for areas where flow is regulated.

We use the log base 10 of the shifted gamma distribution to model the Log Pearson III distribution. Validated to the R Stats package provided by USGS.

## Graphical
A graphical relationship is defined by an empirical measure of exceedance probability and either flow or stage. The uncertainty about a graphical relationship is calculated using the less simple method. See the HEC-FDA Technical Reference CPD-72a to learn more about the less simple method. 

## Knowledge Uncertainty
In both cases, the knowledge uncertainty around the exceedance probability function is defined using the equivalent years of record. For LogPearsonIII distribution, the equivalent years of record is used as part of an analytical bootstrap. See the HEC-WAT User’s Manual to learn more about using the analytical bootstrap. The equivalent years of record is used in defining the asymptotic measure of variance of a normal distribution. 