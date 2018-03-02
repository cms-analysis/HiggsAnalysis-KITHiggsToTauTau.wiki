### What needs to be checked?

Weights: Stitching weights, Pileup weights, generator weights

### What is included in the eventweight? Example is listed for etau final state
* Cross section
* Generator weight
* HLT Prescale weight
* ID Iso weight (_1) for electron 
* Identification weight (_1) for electron 
* Number of generated events weight
* Pileup weight
* Trigger weight (_1) for electron 

**Generator Weight**: In the normal cases the weight that needs to be applied is the weight_per_event/sum_of_weight, where sum_of_weights = N_pos - N_neg. 
The way how it is implemented in the framework is summarised as follows: 
* getGeneratorWeight.py is used to calculate an effective weight to take into account the negative and positive weights
* GeneratorWeightProducer.cc is used to to get the weight of a single event and normalise it to the effective weight
* Number of generated event weight, which is 1/Nevents, should be applied to finialise the generator weight calculation.