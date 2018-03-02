### What needs to be checked?

Weights: Stitching weights, Pileup weights, generator weights

### What is included in the eventweight? Example is listed for etau final state
* Cross section
* Generator weight, set by CrossSectionWeightProducer in Artus.
* HLT Prescale weight, set by HltProducer in Artus.
* ID Iso weight (_1) for electron = 1 by default in the code
* Identification weight (_1) for electron 
* Number of generated events weight = 1/N_generated_events, set by NumberGeneratedEventsWeightProducer in Artus.
* Pileup weight, set by PUWeightProducer in Artus.
* Trigger weight (_1) for electron 

**Generator Weight**: In the normal cases the weight that needs to be applied is the weight_per_event/sum_of_weight, where sum_of_weights = N_pos - N_neg. 
The way how it is implemented in the framework is summarised as follows: 
* getGeneratorWeight.py is used to calculate an effective weight to take into account the negative and positive weights
* GeneratorWeightProducer.cc is used to to get the weight of a single event and normalise it to the effective weight
* Number of generated event weight, which is 1/Nevents, should be applied to finalise the generator weight calculation.