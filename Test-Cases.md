Optical waveguide with a bend

<img src="https://github.com/raziabdul/PolyDE/assets/4045792/fded38ac-9d05-4221-8de8-214625fe8221" width="600"/>

Optical wave propagation along a silicon waveguide with a bend. The walls of the waveguide interface with an empty space.

The width of the straight portion is 1 micron.

The source has wavelength of 1.55 micron.

Relative permittivity of Silicon is 11.9025. 

The 2D model of the waveguide with other domains are constructed as below using a CAD app like LibreCAD:

![arcGeom](https://github.com/raziabdul/PolyDE/assets/4045792/6cedf064-60a9-475b-8305-c5509b8c0154)

A mesh with 11,758 triangles

![arcMesh11758](https://github.com/raziabdul/PolyDE/assets/4045792/4a532512-47de-4e98-8b8b-72c936408777)

Solution with quadratic triangles, phase phi=0T:

![solMesh11758p2](https://github.com/raziabdul/PolyDE/assets/4045792/5c7f3736-7bce-4937-9b73-65165fef0ca2)

Same geometry without surrounding domains. Walls of waveguide set as perfect conductor. No PML

![arc2dxf](https://github.com/raziabdul/PolyDE/assets/4045792/42d9da1b-6d26-4e69-ad3a-04f2eb774150)

Ez solution with 3002 quadratic triangles:

![solMesh3002p2phi0](https://github.com/raziabdul/PolyDE/assets/4045792/999f7eb7-9e09-4ce8-8df9-109ea1d2628d)


