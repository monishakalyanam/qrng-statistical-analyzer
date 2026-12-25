# Quantum Random Number Generator Prototype and Statistical Quality Analyzer
A Hadamard-and-measure circuit on Qiskit Aer with entropy, Chi-square and Runs tests,
a readout noise experiment and a Von Neumann extractor.

## Run
Open QRNG_Statistical_Analyzer.ipynb in Google Colab and choose Runtime > Run all.
Dependencies: qiskit 2.6.3, qiskit-aer 0.18.4, pylatexenc, numpy, scipy, matplotlib.

## Results (10,000 shots, seed 42)
- Ideal: 4921 zeros, 5079 ones; Chi-square p = 0.1141
- Noisy: 5234 zeros, 4766 ones; Chi-square p = 2.87e-06
- Extracted: 2526 bits; Chi-square p = 0.1028

## Limitations
Aer output is pseudo-random and not suitable for cryptography.

AI assistance was used to draft code and documentation.
