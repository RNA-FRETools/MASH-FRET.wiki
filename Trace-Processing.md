# Trace Processing

[[/images/03_traces_processing.png|MASH-FRET]]

1. Load trajectories
2. Sub-images and background correction
Recenter molecule coordinates (always on the Cy3 channel)
Apply background correction
3. Dwell-time processing
Trajectory discretization, choose a method according to your system e.g. STaSi, one-state, tick bottom and select an appropriate number of maximum FRET states
4. Factor corrections 
Apply cross-talk and gamma correction
5. Photobleaching
here you can truncate trajectories upon photobleaching events
6. Export processed trajectories
7. Denoising
here the signal can be smoothed
8. Apply TM (trace manager) to generate an overview of all selected trajectories and for further trace selection
