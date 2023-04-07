Heat conduction in L-shape

<img src="https://user-images.githubusercontent.com/4045792/203104290-e8df0565-1ab3-40cc-9b4e-c84ab4edfbb1.png" alt="drawing" width="300"/>


----

Heat conduction in L-shape with hp-adaptivity

<img src="https://user-images.githubusercontent.com/4045792/203105613-0dcfe397-b7bd-4c6e-b7c0-94d823ceff49.png" alt="drawing" width="300"/>


----

Heat conduction in a cut cube with hp-adaptivity

<img src="https://user-images.githubusercontent.com/4045792/203107742-ea5a1cc3-976e-4cbf-b73f-66850051dd29.png" alt="drawing" width="600"/>

----
Tranverse Electric mode in parallel plates

![fieldEz](https://user-images.githubusercontent.com/4045792/230057233-ca539c2c-b007-4909-8dd9-48e30cafb906.png)

----
Tranverse Electric mode in bend waveguide

Inital coarse mesh:

![bendCoarseMesh](https://user-images.githubusercontent.com/4045792/230257826-4601a2f6-afa0-48ce-b5c5-5e9009827230.png)

Solution with inital mesh:

![fieldEzBendCoarse](https://user-images.githubusercontent.com/4045792/230257965-048c5975-1e1c-45ce-8074-1cbef90b32af.png)

Solution after hp-adaptivity

![pgplot](https://user-images.githubusercontent.com/4045792/230261630-0c7b1788-6686-4381-a0eb-9d0c21115fec.gif)

-------------
Tranverse Electric mode in an etalon (Fabry-Perot Interferometer)

Inital coarse mesh:

![etalonCoarseMesh](https://user-images.githubusercontent.com/4045792/230275276-06e9d231-1c9e-41fb-88cd-c71dfbcac709.png)

Solution after hp-adaptivity

![fieldEzEtalon](https://user-images.githubusercontent.com/4045792/230275327-416024a3-a715-42f2-a44f-ac89bc033444.png)

-------------
Tranverse Electric mode in a Mach-Zender interferometer. Half model. Extreme length-height ratio.

Structure (half):
![einsauf3struct](https://user-images.githubusercontent.com/4045792/230278555-ecf1a31e-6a3c-4ecb-8c38-d5f7da5cea0d.png)


Initial mesh of almost 24k triangles:
![einsauf3InitMesh24k](https://user-images.githubusercontent.com/4045792/230278610-4d7be752-db53-4620-a623-da3774044f33.png)

Solution after hp-adaptivity

![einsauf3Ez](https://user-images.githubusercontent.com/4045792/230278671-fa94cf77-30ca-4b9b-942f-d917d8117716.png)

-------------
Tranverse Electric mode in a a Mach-Zender interferometer. Full model.

Structure:
![einsauf3fullStruc](https://user-images.githubusercontent.com/4045792/230282130-f858c1d4-458a-4007-a2b9-ddc763f76e0f.png)

Initial mesh of 991 triangles:
![einsauf3fullInitMesh1k](https://user-images.githubusercontent.com/4045792/230282164-9fcaafac-de74-4f15-8126-1cbfb5cde1e3.png)

Solution after hp-adaptivity with 5 iterations
![einsauf3fullEz5steps](https://user-images.githubusercontent.com/4045792/230282267-b1231841-2d49-4bc6-a16b-d19c1c523795.png)