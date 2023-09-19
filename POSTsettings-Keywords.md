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
        V

2. ELECTROSTATICS: Electrostatic problem
POTENTIAL
EX
EY
E
DX
DY
D
WE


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


6. FLUIDELMASSCON: Coupled electrostatics - Navier Stokes equations with molar mass concentration

UX
UY
P
POTENTIAL
MASSCON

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


16. PLANE STRAIN: Static strain problem
DEL-X
DEL-Y



17. PLANE STRESS: Static stress problem
DEL-X
DEL-Y
VAN MISES STRESS,VON MISES STRESS
TRESCA STRESS

18. THERMOELASTIC: Static thermo-elasticity

DEL-X
DEL-Y
T

19. TRANPLSTRAIN: Plain strain from transverse forces


20. GRAVITOELASTIC: Coupled gravito-elasticity

DEL-X
DEL-Y
GPOTENTIAL


21. PIEZOELECTRIC: Piezoelectric problem

DEL-X
DEL-Y
POTENTIAL


22. PIEZOPYROELEC: Coupled piezo-pyroelectric
DEL-X
DEL-Y
POTENTIAL
T

23: STOKES
UX
UY
USUM
P
T

## Keywords for electromagnetics computations

SCATTER: Scatter parameters (SWR, transmission and reflection coefficient) along a line

