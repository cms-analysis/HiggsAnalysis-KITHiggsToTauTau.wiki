# Private sample production

2016 LFV samples are created following the private MC production explained https://github.com/CMSAachen3B/GeneratorTools/wiki/Private-MC-Production-Guide .
* An issue in the production related to the number of jets is observed during the analysis. The distribution of the number of jets was not the same as in the DY samples. As a temporary solution, the number of jets are reweighed to match the Njet distribution to the one in DY sample. Keep this in mind!

**Analysis Details**

# Plotting
Example of plotting script execution

`python HiggsAnalysis/KITHiggsToTauTau/scripts/FlavioPlots.py --channel em --parameter m_vis --data Blinded --weight "pt_1>50"`

# BDT training
Create background and signal ntuples

`python HiggsAnalysis/KITHiggsToTauTau/scripts/FlavioMVA.py --channel em --create-input-trees`

Training of the BDT

`python HiggsAnalysis/KITHiggsToTauTau/scripts/FlavioMVA.py --channel em --traning`

Show results of the training 

`python HiggsAnalysis/KITHiggsToTauTau/scripts/FlavioMVA.py --channel em --results`



