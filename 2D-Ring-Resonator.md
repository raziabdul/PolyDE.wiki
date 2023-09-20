An optical ring resonator as in the COMSOL application files https://www.comsol.com/model/optical-ring-resonator-notch-filter-22221

Core width is 0.2 micron
Ring radius is 6.2 micron
Separation between couplers is 0.72 micron
  
dxf file:

<div style="text-align: center;">
<img src="https://github.com/raziabdul/PolyDE/assets/4045792/19895fbb-0890-4ceb-8eef-868a2f4c7437" width="500">
</div>

Solution for Ez with ~31k quadratic triangles:

![sol2-e130943p2](https://github.com/raziabdul/PolyDE/assets/4045792/a724a802-f10e-46ab-b3ad-c90b27788a5a)

# Benchmarking with MKL Pardiso

Hardware: AMD Ryzen 5 2600 6-core. 8GB DDR

395,498 triangles. 

For p = 1, DOF = 211,558 , nnzero = 1,474,368, Rel. err in energy norm = 17.9%
Pardiso solver time = 4.1 secs
Peak Memory 344 MB

For p = 2, DOF = 842,963, nnzero = 76,662,347, Rel. err = 5.6 %
Pardiso solver time = 5.5 secs
Peak Memory = 1.9 GB

Mem error for p = 3




