A straight dielectric waveguide as in the COMSOL application files https://www.comsol.com/model/dielectric-slab-waveguide-14709

dxf file drawing:

<img src="https://github.com/raziabdul/PolyDE/assets/4045792/f646f701-90be-4bac-bdf7-21d9fc568146" width="400" />

The thickness of the waveguide is 1 um.

The cladding is 3 um above and below the core.

The length of the core and cladding domains is 5 um.

epsilon of waveguide is set so that n = 1.5.

The cladding is set for n = 1.

The outer boundaries with red lines are homogeneous Dirichlet. 

Input wavelength is 1.55 um


 

The mesh with  11,682 triangles

![meshE116882](https://github.com/raziabdul/PolyDE/assets/4045792/1563f03d-7089-4b22-8381-7660bd0acec9)

Solution at phi = 0T

![sol1](https://github.com/raziabdul/PolyDE/assets/4045792/f700a768-c9a6-45d7-b171-ccbba34f08e1)

Solution with PML all around the outer domain, phi = 0T. Elements are 14,330

![sol2-e14330p2](https://github.com/raziabdul/PolyDE/assets/4045792/2d48e84b-a682-4072-99d6-2e7371e5ff2d)
