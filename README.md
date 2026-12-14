# Monte Carlo Simulation of Electron Swarm Transport in Argon

## Project Overview
This project implements a simplified Monte Carlo simulation to study electron swarm transport in argon gas under an applied electric field using Python.

The simulation models electron acceleration and collisions with argon atoms using energy-dependent collision cross-section data.

## Objectives
- Study electron motion under an applied electric field.
- Model elastic, excitation and ionization collisions.
- Calculate collision frequencies and collision probabilities.
- Investigate the effect of reduced electric field (E/N) on electron transport.

## Methodology
1. Imported electron-argon collision cross-section data.
2. Calculated energy-dependent collision frequencies.
3. Applied electric-field acceleration to electrons.
4. Used Monte Carlo random sampling to select collision events.
5. Updated electron energies and velocities after collisions.
6. Analyzed electron population, mean energy and drift velocity.

## Simulation Parameters
- Gas: Argon
- Gas temperature: 300 K
- Pressure: 100 Pa
- Reduced electric fields: 100, 200 and 300 Td
- Initial electron population: 50
- Simulation time: 10 ns
- Time step: 1 ps

## Collision Processes
- Elastic scattering
- Excitation (11.55 eV, 13 eV and 14 eV)
- Ionization (15.7 eV threshold)

## Results
The simulation produces:
- Mean electron energy versus reduced electric field.
- Electron drift velocity versus reduced electric field.
- Electron population versus simulation time.

## Tools Used
- Python
- Google Colab
- NumPy
- Matplotlib
- Electron collision cross-section data

## Limitations
This is a simplified prototype. Isotropic scattering, approximate ionization energy sharing and simplified particle dynamics are used. The model has not yet been validated against experimental swarm transport data.

## Future Improvements
- Implement more realistic angular scattering models.
- Improve ionization energy-sharing distributions.
- Include electron boundary losses.
- Validate transport coefficients against published experimental data.
