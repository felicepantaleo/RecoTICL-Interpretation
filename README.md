# Data for the CMSSW [RecoTICL/Interpretation](https://github.com/cms-sw/cmssw/tree/master/RecoTICL/Interpretation) package

The ONNX graph neural network models that `GNNInterpretationAlgo` reads. They link a track to the
tracksters it points to.

The files are copies of the models in [cms-data/RecoHGCal-TICL](https://github.com/cms-data/RecoHGCal-TICL)
V00-10-00. The TICL code moved from `RecoHGCal/TICL` to the `RecoTICL` subsystem. The model content does
not change. `RecoHGCal-TICL` keeps its files for the older release cycles.

## Models

| File | Read by | Role |
|---|---|---|
| `TrackLinking_GNN/FirstDiskPropGNN_v0.onnx` | `GNNInterpretationAlgo`, parameter `onnxTrkLinkingModelFirstDisk` | track propagation to the first disk |
| `TrackLinking_GNN/InterfaceDiskPropGNN_v0.onnx` | `GNNInterpretationAlgo`, parameter `onnxTrkLinkingModelInterfaceDisk` | track propagation to the interface disk |

The algorithm runs when the `ticlv5_TrackLinkingGNN` modifier is active, and in the Phase-2 HLT menu.

## TICLv6 interpretation and arbitration

`TICLInterpretationProducer` and `TICLCandidateArbitrationProducer` read these models. The feature order of
each input row is in `RecoTICL/Interpretation/interface/ModelFeatures.h`.

| File | Read by | Input | Output |
|---|---|---|---|
| `arbitration/hypothesis_mlp_v3.onnx` | `TICLInterpretationProducer`, the weight of each hypothesis | `features` [rows, 32] | `logit` [rows] |
| `arbitration/neutralSpecies_mlp_v3.onnx` | `TICLInterpretationProducer`, the species of a neutral | `features` [rows, 12] | `logits` [rows, 3] |
| `chargedEnergy/hadronicTracksterCalibration_v1.onnx` | `TICLCandidateArbitrationProducer`, the calorimeter energy of a charged hadron (default) | `input` [n, 10] | `quantiles` [n, 3] |
| `chargedEnergy/hadronicTracksterCalibration_v2.onnx` | `TICLCandidateArbitrationProducer`, the same, in the TICLv6 configuration | `input` [n, 10] | `quantiles` [n, 3] |
| `neutralEnergy/neutralShare_mlp_v2.onnx` | `TICLCandidateArbitrationProducer`, the energy share of a neutral | `features` [rows, 31] | `fraction` [rows] |
