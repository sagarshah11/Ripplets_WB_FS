
# Ripplets_WB_FS
Biophysically detailed NetPyNE model of ~400 Hz thalamocortical "ripplets"
recorded by Hu et al. (2023, eLife 12:e82412) in mouse barrel cortex.

## Mechanism modeled (Hu et al., 2023)
A thalamic volley drives regular-spiking (RS) and fast-spiking (FS) cells in
parallel. FS cells fire before RS cells, and FS inhibition (GABA_A) keeps RS
firing synchronized, producing RS spike packets ~2.4 ms apart.

## Model
- RS: Blue Brain Project L4 pyramidal cell (cADpyr_L4TPC), tuned to the paper's
  input resistance, firing rate and spike width by parameter grid sweeps
- FS: Wang–Buzsáki (1996) fast-spiking interneuron
- Synapses: AMPA / GABA_A, with Tsodyks–Markram short-term plasticity
  (Borges et al., 2022)
- Network: thalamically driven RS–FS synfire chain

## Key results
- Network LFP peak at ~391 Hz
- FS spikes lead RS spikes in each cycle
- [add 1–2 figures: raster + LFP spectrum]

## Status
Work in progress at the Dura-Bernal Lab, SUNY Downstate. FS single-cell
features are still being refined; a manuscript is in preparation.

## Running
Requires Python 3.10, NEURON 9.0, NetPyNE 1.1.1, NumPy 2.0.1.
[Describe where the cell model and .mod files come from.]
