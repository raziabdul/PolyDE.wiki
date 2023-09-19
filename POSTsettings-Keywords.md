Keyword-value pairs for various parameters for visualization.

## Keywords with character values

DATATYPE = GRID

DISPLAYDEVICE = /WX

DRAWINGTYPE = FULLPLOT

FIELDTYPE = POTENTIAL

INFO = NO

LINECOLOR = 000000000

LOGSCALE = NO_LOG

OUTPUT = NO

PALETTE = CS

PNUMBER = NO

REGION = ''

SHAPE = UNDEFORMED

VTK_FILE = DATA

## Keywords with integer values

DIVISION = 100

GRID1 = 20

GRID2 = 20

GRIDX = 20

GRIDY = 20

LINEWIDTH = 1

NATURE = 1

NUMCOLORS = -256

NUMLINES = -30

NX = 20

NY = 20

NZ = 1


## Keywords with floating points values

AMIN = -1._DP

AMAX = 1._DP

ENDX = 0._DP

ENDY = 0._DP

ENDZ = 0._DP

ORIGINX = 0._DP

ORIGINY = 0._DP


ORIGINZ = 0._DP

P1X = 1._DP

P1Y = 0._DP

P1Z = 0._DP

P2X = 0._DP

P2Y = 1._DP

P2Z = 0._DP

PHI = 0._DP

STARTX = 0._DP

STARTY = 0._DP

STARTZ = 0._DP

XMIN = 0._DP

XMAX = 1._DP

YMIN = 0._DP

YMAX = 1._DP

## Keywords for field quantities for all physics modes

1. ACOUSTIC: Acoustic wave propagation
        POTENTIAL
        VX
        VY
        V,


2. ELECTROSTATICS: Electrostatic problem
POTENTIAL
EX
EY
E
DX
DY
D
WE

MAXWELL STRESS (tensor)


3. FLOW_PROFILE: Steady-state flow
VZ

4. FLUIDINCOMPR: Steady-state flow of incompressible fluids
UX
UY
P

5. FLUIDELINCOMPR: Coupled electrostatics - Navier Stokes equations
UX
UY
P
POTENTIAL

USUM (vector)

6. FLUIDELMASSCON: Coupled electrostatics - Navier Stokes equations with molar mass concentration

UX
UY
P
POTENTIAL
MASSCON
USUM (vector)

7. FLUIDELMASSTEP: Coupled electrostatics - Navier Stokes - molar mass concentration - temperature

UX
UY
P
POTENTIAL
MASSCON
T
FLUID
UX
UY
USUM
P
T
STREAMLINE
STRESSXX
STRESSYY
SHEARSTRESS

8. HEATTR: Steady-state heat conduction in solid
T
QX
QY
Q


9. TRANHEATTRS: Transient heat conduction in solid
T
10. LAPLACE: General Poisson's equation

POTENTIAL
GRADUX
GRADUY
GRADU

11. MAGNETICVP: Magnetics with moving conductor

Z
BX
BY
B
HX
HY
H
WM

12. STATCURRENT: Electrostatics with internal and external current sources
POTENTIAL
EX
EY
E
JX
JY
J
IX
IY
I
P

CURRENT: Needs STARTX, STARTY, ENDX, ENDY


13. TEWAVE: TE-mode wave propogation

EZ
DZ
WE
HX
HY
H
BX
BY
B
WM
SX
SY
S


14. TMWAVE: TM-mode wave propogation

HZ
BZ
WM
EX
EY
E
DX
DY
D
WE
SX
SY
S


15. THERMOELECTRIC: Thermoelectric problem
T
POTENTIAL
QX
QY
JX
JY
Q (vector)
J (vector)

16. PLANE STRAIN: Static strain problem
DEL-X
DEL-Y
DISPLACEMENT (vector)
STRESS (tensor)

17. PLANE STRESS: Static stress problem
DEL-X
DEL-Y
VAN MISES STRESS,VON MISES STRESS
TRESCA STRESS
DISPLACEMENT (vector)
STRESS (tensor)

18. THERMOELASTIC: Static thermo-elasticity

DEL-X
DEL-Y
T
DISPLACEMENT (vector)

STRESS (tensor)


19. TRANPLSTRAIN: Plain strain from transverse forces
DISPLACEMENT (vector)

STRESS (tensor)


20. GRAVITOELASTIC: Coupled gravito-elasticity
DISPLACEMENT (vector)

DEL-X
DEL-Y
GPOTENTIAL

STRESS (tensor)



21. PIEZOELECTRIC: Piezoelectric problem

DEL-X
DEL-Y
POTENTIAL
DISPLACEMENT (vector)

STRESS (tensor)



22. PIEZOPYROELEC: Coupled piezo-pyroelectric
DEL-X
DEL-Y
POTENTIAL
T
DISPLACEMENT (vector)

STRESS (tensor)

23: STOKES
UX
UY
USUM
P
T
U (vector)

24: FLUID

STRESS (tensor. Stress in x-component)

## Keywords for plotting
      
ARROWPLOT      draws arrowplot for gradients, inplane-field and Poynting
                     vector (last two only available for TE-/TMWAVE mode)
      
END            plotting / postprocessorwill be stopped
      
EXPORTDATA     write values of quantity fieldtype for given grid to file
                     data.txt
      
FIELD          draws color plot of field distribution
                     (red is positive, blue is negative, green is zero)
                     (FIELDTYPE, DRAWINGTYPE, NUMCOLORS, AMIN, AMAX and PHI will
                     have to be specified before the call once. Else the standard
                     values will be chosen.)
      
LINEGRAPH      draws a graph of chosen field quantity along a line defined by
                     STARTX, STARTY, ENDX and ENDY
      
LOSSES         Computes total EM-losses in the domain and EM-losses along a given line.
      
MESH           draws the mesh
      
MESHQUALITY    draws the mesh's quality depending on the element's inner angles 
                     (blue is good, red is bad)
      
MOUSE          mouse input for two points can be obtained. use mouse cursor and
                     space key to select point under mouse cursor. first point is
                     (startx,starty), second (endx,endy)
      
OPEN           opens a new graphics window in post
                     (the extents will have to be specified first)
      
POINTVALUE     gives potential value of given point (startx/starty)
      
POLYORDER      draws the polynomial order of all elements
                     (blue is 1, red is 10)
      
RESIDUAL       draws the (composed) residual of all elements
                     (blue is low, red is the maximum residual)
      
SCALE          draws box around geometry with size of extends and tick marks.
                     unit is meters (SI-units)
      
SCATTER        scatter parameters (SWR, transmission and reflection
                     coefficient) along a line
      
STRUCT         draws the structure

## Keywords for electromagnetics computations

SCATTER: 

Report scattering parameters (SWR, transmission and reflection coefficients) along a line. Needs STARTX, STARTY, ENDX, ENDY.

LOSSES:

Needs STARTX, STARTY, ENDX, ENDY.



