[Uncertain PairedData](https://github.com/HenryGeorgist/fda-model/blob/main/paireddata/UncertainPairedData.cs) is a simple relationship where the independent variable is deterministic, but the dependent variable is a distributed variable. This is used to define relationships which express knowledge uncertainty. An example might be a rating curve where the stage for a given flow is represented by a triangular distribution. The Uncertain PairedData relationship are used to express almost all relationships in FDA, and are sampled to produce a PairedData relationship inside the Monte Carlo simulation which is used to produce an estimate of EAD. This way the knowledge uncertainties from many relationships are sampled independently to produce a knowledge uncertainty distribution around key metrics like EAD and AEP.

An example uncertain PairedData instance is provided below using a Triangular distribution to describe the y values.

X Value | Min Y Value | Most Likely Y Value | Max Y Value
--- | --- | --- | --- 
1.0 | 1.0 | 1.0 | 1.0 
2.0 | 2.0 | 4.0 | 8.0 
3.0 | 3.0 | 9.0 | 27.0 
4.0 | 4.0 | 16.0 | 64.0 
5.0 | 5.0 | 25.0 | 125.0