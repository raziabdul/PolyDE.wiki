Keyword-value pairs for various parameters for visualization.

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





      integer (I4B)
100,                  &   !  1
20,                   &   !  2
20,                   &   !  3
20,                   &   !  4
20,                   &   !  5
1,                   &   !  6
1,                   &   !  7
-256,                 &   !  8
-30,                  &   !  9
20,                  &   ! 10
20,                  &   ! 11
1/)                     ! 12
!
      real (DP)                 :: param_f(n_f)=(/-1._DP,               &   !  1
     &                                            1._DP,                &   !  2
     &                                            0._DP,                &   !  3
     &                                            0._DP,                &   !  4
     &                                            0._DP,                &   !  5
     &                                            0._DP,                &   !  6
     &                                            0._DP,                &   !  7
     &                                            0._DP,                &   !  8
     &                                            1._DP,                &   !  9
     &                                            0._DP,                &   ! 10
     &                                            0._DP,                &   ! 11
     &                                            0._DP,                &   ! 12
     &                                            1._DP,                &   ! 13
     &                                            0._DP,                &   ! 14
     &                                            0._DP,                &   ! 15
     &                                            0._DP,                &   ! 16
     &                                            0._DP,                &   ! 17
     &                                            0._DP,                &   ! 18
     &                                            0._DP,                &   ! 19
     &                                            1._DP,                &   ! 20
     &                                            0._DP,                &   ! 21
     &                                            1._DP/)                   ! 22

!


DIVISION',        &   !  1
GRID1',           &   !  2
GRID2',           &   !  3
GRIDX',           &   !  4
GRIDY',           &   !  5
LINEWIDTH',       &   !  6
NATURE',          &   !  7
NUMCOLORS',       &   !  8
NUMLINES',        &   !  9
NX',              &   ! 10
NY',              &   ! 11
NZ'/)                 ! 12


AMIN',            &   !  1
AMAX',            &   !  2
ENDX',            &   !  3
ENDY',            &   !  4
ENDZ',            &   !  5
ORIGINX',         &   !  6
ORIGINY',         &   !  7
ORIGINZ',         &   !  8
P1X',             &   !  9
P1Y',             &   ! 10
P1Z',             &   ! 11
P2X',             &   ! 12
P2Y',             &   ! 13
P2Z',             &   ! 14
PHI',             &   ! 15
STARTX',          &   ! 16
STARTY',          &   ! 17
STARTZ',          &   ! 18
XMIN',            &   ! 19
XMAX',            &   ! 20
YMIN',            &   ! 21
YMAX'/)               ! 22
