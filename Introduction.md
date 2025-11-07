Field-II-Wrapper is a simple use ultrasound simulation software based on [Field-II](https://field-ii.dk/) which is an excellent ultrasound simulation tool.

This wrapper provides a group of API including special array aperture generator and RF data post processing tools.

# Simple usage of Field-II

Field-II is a powerful ultrasound simulation tools. This is a simple introduction to its basic function, that is calculating simulated scattering waves given a pair of transmission and reception array aperture, speed of sound, transmission delays of each array elements, and scatterers position. The full documentation can be downloaded at Field-II official site.

The general usage of Field-II contains X steps listed as follows:
- medium configuration
- array aperture configuration
- calculating scattering waves

## Medium configuration
The sampling rate and speed of sound are required to execute the simulation.
```Matlab
set_field('fs', fs);  % configure sampling rate, unit: [Hz]
set_field('c', c);    % configure speed of sound, unit: [m/s]
```
There are also some optional properties including attenuation and so on.

## Array aperture configuration
Array aperture is very important for the simulation.
