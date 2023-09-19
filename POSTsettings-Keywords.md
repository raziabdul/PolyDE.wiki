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

3. FLOW_PROFILE: Steady-state flow

4. FLUIDINCOMPR: Steady-state flow of incompressible fluids

5. FLUIDELINCOMPR: Coupled electrostatics - Navier Stokes equations

6. FLUIDELMASSCON: Coupled electrostatics - Navier Stokes equations with molar mass concentration

7. FLUIDELMASSTEP: Coupled electrostatics - Navier Stokes - molar mass concentration - temperature

8. HEATTR: Steady-state heat conduction in solid

9. TRANHEATTRS: Transient heat conduction in solid

10. LAPLACE: General Poisson's equation

11. MAGNETICVP: Magnetics with moving conductor

12. STATCURRENT: Electrostatics with internal and external current sources

13. TEWAVE: TE-mode wave propogation

14. TMWAVE: TM-mode wave propogation

15. THERMOELECTRIC: Thermoelectric problem

16. PLANE STRAIN: Static strain problem

17. PLANE STRESS: Static stress problem

18. THERMOELASTIC: Static thermo-elasticity

19. TRANPLSTRAIN: Plain strain from transverse forces

20. GRAVITOELASTIC: Coupled gravito-elasticity

21. PIEZOELECTRIC: Piezoelectric problem

22. PIEZOPYROELEC: Coupled piezo-pyroelectric



      case ('ELECTROSTATICS')
        select case (fieldtype)
        case ('POTENTIAL')
        case ('EX')
        case ('EY')
        case ('E')
        case ('DX')
        case ('DY')
        case ('D')
        case ('WE')

      case ('FLOW_PROFILE')
        select case (fieldtype)
        case ('VZ')
        case default
      case ('FLUIDINCOMPR')
        select case (fieldtype)
        case ('UX')
        case ('UY')
        case ('P')
        case default
      case ('FLUIDELINCOMPR')
        select case (fieldtype)
        case ('UX')
        case ('UY')
        case ('P')
        case ('POTENTIAL')
        case default
      case ('FLUIDELMASSCON')
        select case (fieldtype)
        case ('UX')
        case ('UY')
        case ('P')
        case ('POTENTIAL')
        case ('MASSCON')
        case default
      case ('FLUIDELMASSTEP')
        select case (fieldtype)
        case ('UX')
        case ('UY')
        case ('P')
        case ('POTENTIAL')
        case ('MASSCON')
        case ('T')
        case default
      case ('FLUID')
        select case (fieldtype)
        case ('UX')
        case ('UY')
        case ('USUM')
        case ('P')
        case ('T')
        case ('STREAMLINE')
        case ('STRESSXX')
        case ('STRESSYY')
        case ('SHEARSTRESS')
        case default
      case ('HEATTR')
        select case (fieldtype)
        case ('T')
        case ('QX')
        case ('QY')
        case ('Q')
        case default
      case ('TRANHEATTR')
        select case (fieldtype)
        case ('T')
        case default
      case ('LAPLACE')
        select case (fieldtype)
        case ('POTENTIAL')
        case ('GRADUX')
        case ('GRADUY')
        case ('GRADU')
        case default
      case ('MAGNETICVP')
        select case (fieldtype)
        case ('AZ')
        case ('BX')
        case ('BY')
        case ('B')
        case ('HX')
        case ('HY')
        case ('H')
        case ('WM')
        case default
      case ('STOKES')
        select case (fieldtype)
        case ('UX')
        case ('UY')
        case ('USUM')
        case ('P')
        case ('T')
        case default
      case ('STATCURRENT')
        select case (fieldtype)
        case ('POTENTIAL')
        case ('EX')
        case ('EY')
        case ('E')
        case ('JX')
        case ('JY')
        case ('J')
        case ('IX')
        case ('IY')
        case ('I')
        case ('P')
        case default
      case ('TEWAVE')
        select case (fieldtype)
        case ('EZ')
        case ('DZ')
        case ('WE')
        case ('HX')
        case ('HY')
        case ('H')
        case ('BX')
        case ('BY')
        case ('B')
        case ('WM')
        case ('SX')
        case ('SY')
        case ('S')
        case default
      case ('TMWAVE')
        select case (fieldtype)
        case ('HZ')
        case ('BZ')
        case ('WM')
        case ('EX')
        case ('EY')
        case ('E')
        case ('DX')
        case ('DY')
        case ('D')
        case ('WE')
        case ('SX')
        case ('SY')
        case ('S')
        case default
      case ('THERMOELECTRIC')
        select case (fieldtype)
        case ('T')
        case ('POTENTIAL')
        case ('QX')
        case ('QY')
        case ('JX')
        case ('JY')
        case default
      case ('PLANE STRAIN')
        select case (fieldtype)
        case ('DEL-X')
        case ('DEL-Y')
        case default
      case ('PLANE STRESS')
        select case (fieldtype)
        case ('DEL-X')
        case ('DEL-Y')
        case ('VAN MISES STRESS','VON MISES STRESS')
        case ('TRESCA STRESS')
        case default
      case ('THERMOELASTIC')
        select case (fieldtype)
        case ('DEL-X')
        case ('DEL-Y')
         case ('T')
        case default
      case ('GRAVITOELASTIC')
        select case (fieldtype)
        case ('DEL-X')
        case ('DEL-Y')
         case ('GPOTENTIAL')
        case default
      case ('PIEZOELECTRIC')
        select case (fieldtype)
        case ('DEL-X')
        case ('DEL-Y')
         case ('POTENTIAL')
        case default
      case ('PIEZOPYROELEC')
        select case (fieldtype)
        case ('DEL-X')
        case ('DEL-Y')
        case ('POTENTIAL')
        case ('T')
        case default
      case default
      select case (physics)
      case ('ACOUSTIC')
        select case (fieldtype)
        case ('V')
        case default
      case ('ELECTROSTATICS')
        select case (fieldtype)
        case ('E')
        case ('D')
        case default
      case ('FLOW_PROFILE')
        select case (fieldtype)
        case default
      case ('FLUIDINCOMPR')
        select case (fieldtype)
        case ('USUM')
        case default
      case ('FLUIDELINCOMPR')
        select case (fieldtype)
        case ('USUM')
        case default
      case ('FLUIDELMASSCON')
        select case (fieldtype)
        case ('USUM')
        case default
      case ('FLUIDELMASSTEP')
        select case (fieldtype)
        case ('USUM')
        case default
      case ('FLUID')
        select case (fieldtype)
        case ('U')
        case default
      case ('HEATTR')
        select case (fieldtype)
        case ('QX')
        case ('Q')
        case default
      case ('LAPLACE')
        select case (fieldtype)
        case ('GRADU')
        case default
      case ('MAGNETICVP')
        select case (fieldtype)
        case ('B')
        case ('H')
        case default
      case ('STOKES')
        select case (fieldtype)
        case ('U')
        case default
      case ('STATCURRENT')
        select case (fieldtype)
        case ('E')
        case ('J')
        case ('I')
        case default
      case ('TEWAVE')
        select case (fieldtype)
        case ('H')
        case ('B')
        case ('S')
        case default
      case ('TMWAVE')
        select case (fieldtype)
        case ('E')
        case ('D')
        case ('S')
        case default
      case ('THERMOELECTRIC')
        select case (fieldtype)
        case ('Q')
        case ('J')
        case default
      case ('PLANE STRAIN')
        select case (fieldtype)
        case ('DISPLACEMENT')
        case default
      case ('PLANE STRESS')
        select case (fieldtype)
        case ('DISPLACEMENT')
        case default
      case ('THERMOELASTIC')
        select case (fieldtype)
        case ('DISPLACEMENT')
        case default
      case ('GRAVITOELASTIC')
        select case (fieldtype)
        case ('DISPLACEMENT')
        case default
      case ('PIEZOELECTRIC')
        select case (fieldtype)
        case ('DISPLACEMENT')
        case default
      case ('PIEZOPYROELEC')
        select case (fieldtype)
        case ('DISPLACEMENT')
        case default
      case default
      select case (physics)
      case ('ACOUSTIC')
        select case (fieldtype)
        case default
      case ('ELECTROSTATICS')
        select case (fieldtype)
        case ('MAXWELL STRESS')
        case default
      case ('FLOW_PROFILE')
        select case (fieldtype)
        case default
      case ('FLUIDINCOMPR')
        select case (fieldtype)
        case default
      case ('FLUIDELINCOMPR')
        select case (fieldtype)
        case default
      case ('FLUIDELMASSCON')
        select case (fieldtype)
        case default
      case ('FLUIDELMASSTEP')
        select case (fieldtype)
        case default
      case ('FLUID')
        select case (fieldtype)
        case ('STRESS')
        case default
      case ('HEATTR')
        select case (fieldtype)
        case default
      case ('LAPLACE')
        select case (fieldtype)
        case default
      case ('MAGNETICVP')
        select case (fieldtype)
        case default
      case ('STOKES')
        select case (fieldtype)
        case default
      case ('STATCURRENT')
        select case (fieldtype)
        case default
      case ('TEWAVE')
        select case (fieldtype)
        case default
      case ('TMWAVE')
        select case (fieldtype)
        case default
      case ('THERMOELECTRIC')
        select case (fieldtype)
        case default
      case ('PLANE STRAIN')
        select case (fieldtype)
        case ('STRESS')
        case default
      case ('PLANE STRESS')
        select case (fieldtype)
        case ('STRESS')
        case default
      case ('THERMOELASTIC')
        select case (fieldtype)
        case ('STRESS')
        case default
      case ('GRAVITOELASTIC')
        select case (fieldtype)
        case ('STRESS')
        case default
      case ('PIEZOELECTRIC')
        select case (fieldtype)
        case ('STRESS')
        case default
      case ('PIEZOPYROELEC')
        select case (fieldtype)
        case ('STRESS')
        case default
      case default

## Keywords for electromagnetics computations

SCATTER: Scatter parameters (SWR, transmission and reflection coefficient) along a line

