|Generator Level|Reconstruction Level
|-|-|
|`genBosonLV`|`svfitLV`, `simpleFitLV`|
|`genBosonTau1LV`|`svfitTau1LV`, `simpleFitTau1LV`|
|`genBosonTau2LV`|`svfitTau2LV`, `simpleFitTau2LV`|
|`genBosonTau2VisibleLV`|`lep1LV`|
|`genBosonTau2VisibleLV`|`lep2LV`|

In order to filter out events without matched 4-momentum found, you should add `(genMatched...LV.mass() < 9000)` as weight/cut (see https://github.com/artus-analysis/Artus/blob/master/Utility/src/DefaultValues.cc#L12).