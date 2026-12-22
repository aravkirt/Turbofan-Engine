This is a project to design a high-bypass turbofan engine and then create a 3D printable model of it. 

V1:
Include an initial design of the turbomachinery. It consists of a front fan and a compressor and turbine. 
There is no shaft or case to connect all of these as it is an early prototype.
This model make the following compressor assumptions:
- Compressor pressure ratio: 6
- Degree of reaction at mean radius: 0.5
- Atmospheric temperature: 288 K
- Atmospheric pressure: 101,300 Pa
- Aircraft forward Mach number: 0.85
- Compressor inlet mass flow rate (core flow): 182 kg/s
- Inner (hub) diameter at blade roots: 0.8 m
- Compressor polytropic efficiency: 90%
- Intake isentropic efficiency: 95%
- Shaft mechanical efficiency: 99%

And the following turbine assumptions:
- Turbine entry total temperature (TET): 1600 K
- Degree of reaction: 0.5
- Blade temperature-drop coefficient (ψ): 3.0
- Flow coefficient (φ): 0.8
- Nozzle loss coefficient: 0.05
- Rotor loss coefficient: 0.05
- Stage total-to-total efficiency: 90%
- Shaft bore diameter: 0.80 m
- Hub extension into the shaft bore: 0.02 m

CFD analysis on the blades is yet to be completed. These parts were designed and created with a simple python program with
some turbomachinery code that used a lot of assumptions to create a first pass design.
