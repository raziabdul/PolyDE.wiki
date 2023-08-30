Some examples of PolyDE are in the gallery.

Examples of 2D electromagnetic waves:

1. TE mode wave propagation in parallel plate waveguide

The width of the air gap is 1mm. The input wave is of length lambda = 1.8 mm corresponding to 166.55 GHz input freq.

We created a 2D domain of the vacuum between the parallel plates of length 7 mm. To construct a terminating port, a PML layer of 1 mm is added. The complete CAD drawing is as below:

 
![parallelPlatesDxf](https://github.com/raziabdul/PolyDE/assets/4045792/bfd4fe77-634a-450e-8934-50783ee7e6a1)

PolyDE reads the data of the model based on the layers in the CAD drawing:

![parallelPlatesLayers](https://github.com/raziabdul/PolyDE/assets/4045792/7159333b-f9a0-40ed-8a0e-6c165898c022)

The red line for layer labeled 0 denotes Dirichlet BC, a = 0 means homogenous Dirichlet, in this problem corresponds to perfect conductor.

The black line for layer labeled KONTUR denotes line, no BC applied.

The cyan line for layer labeled NEUMANN denotes general Neumann BC. In this problem the normal gradient to the line has a complex value b.

The green line for layer labeled USER 1 denotes a user input port. In this problem it reads the parameter WAVELENGTH in the FEMsettings.txt file of the project directory.

Mesh of 258 triangles:

![mesh258](https://github.com/raziabdul/PolyDE/assets/4045792/90ddb22f-aab4-42b3-8897-7c78d2f71594)

Solution of E_z along x with quadratic elements. The wave is nicely truncated:

phi = 0T
![solnE258P2pi0](https://github.com/raziabdul/PolyDE/assets/4045792/4141f58f-9e55-4e87-b12d-353353dbc2d0)

phi = .25T
![solnE258P2pi90](https://github.com/raziabdul/PolyDE/assets/4045792/91f3aebd-d638-4252-a17b-a1c42c76e52c)

phi = .5T
![solnE258P2pi180](https://github.com/raziabdul/PolyDE/assets/4045792/46e5bc32-787a-4046-afce-1323a8206423)






