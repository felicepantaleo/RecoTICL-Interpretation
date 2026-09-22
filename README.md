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
