Some examples of PolyDE are in the gallery.

Examples of 2D electromagnetic waves:

1. TE mode wave propagation in parallel plate waveguide

The width of the air gap is 1mm. The input wave is of length lambda = 1.8 mm

We created a 2D domain of the vacuum between the parallel plates of length 7 mm. To construct a terminating port, a PML layer of 1 mm is added. The complete CAD drawing is as below:

 
![parallelPlatesDxf](https://github.com/raziabdul/PolyDE/assets/4045792/bfd4fe77-634a-450e-8934-50783ee7e6a1)

PolyDE reads the data of the model based on the layers in the CAD drawing:

![parallelPlatesLayers](https://github.com/raziabdul/PolyDE/assets/4045792/7159333b-f9a0-40ed-8a0e-6c165898c022)

Mesh of 258 triangles:

![mesh258](https://github.com/raziabdul/PolyDE/assets/4045792/90ddb22f-aab4-42b3-8897-7c78d2f71594)

Solution with quadratic elements:

phi = 0T
![solnE258P2pi0](https://github.com/raziabdul/PolyDE/assets/4045792/4141f58f-9e55-4e87-b12d-353353dbc2d0)




