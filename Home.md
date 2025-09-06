Repository provides code and data related to the paper: Auestad, K.S., Mai, T.T., Spremic, M. and Eidsvik, J., 2024. A practical and efficient approach for Bayesian reservoir inversion: Insights from the Alvheim field data.

--- Paper abstract ----

Stochastic reservoir characterization relies on careful integration of geological modelling and geophysical data, enabling prediction and uncertainty quantification for reservoir decision-making. 
In this paper, we address some of the computational challenges associated with Bayesian reservoir characterization, focusing on key obstacles: demanding geophysical forward modelling, the high dimensionality of spatial variables and effective posterior sampling of reservoir variables given geophysical data and well information. 
Leveraging a pseudo-Bayesian approach, we replace the intricate forward model for seismic amplitude-versus-offset data with a computationally efficient multivariate adaptive regression splines method, resulting in a 34-times acceleration in computations. 
For handling high-dimensional variables modeled by Gaussian random fields, we employ a fast Fourier transform technique. 
We use a preconditioned Crank–Nicolson method for efficient Markov chain Monte Carlo sampling from the posterior of the reservoir variables. 
The approach is motivated by challenging reservoir conditions at the Alvheim field in the North Sea, where we demonstrate our approach for Bayesian posterior sampling of oil and gas saturation and clay content conditional on seismic amplitude data and well information. 
We also compare our results with those obtained from an approximate ensemble-based Kalman method for posterior sampling.

