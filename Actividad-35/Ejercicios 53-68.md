# Actividad #32. Matrices: Regla de Cramer y Ecuaciones Matriciales
 
| DATOS | |
| :--- | :--- |
| **Alumno** | Rodrigo Barrera García |
| **Profesor** | Jorge Javier Pedrozo Romero |
| **Materia** | Fundamentos de Álgebra |
| **Fecha** | 03/12/2026 |
| **Lugar** | Mérida, Yucatán. México |

### NOTA: La organización y el diseño en html/markdown fueron utilizadas herramientas de inteligencia artificial como apoyo, los procedimientos de cada ejercicio fueron hechos de manera personal y de lo aprendido en clase.
---
 
## 1. Regla de Cramer · Ejercicios 53-60

 
#### Ejercicio 53
 
**Sistema:**
 
$$
\begin{aligned}
-3x-3y+3z &= -12 \\
5x+y-z &= 8 \\
2x &= 2
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
-3 & -3 & 3 \\
5 & 1 & -1 \\
2 & 0 & 0 \\
\hline
-3 & -3 & 3 \\
5 & 1 & -1
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-3)(1)(0)+(5)(0)(3)+(2)(-3)(-1) \\
&= 0+0+6 = 6 \\
D_{-} &= (3)(1)(2)+(-1)(0)(-3)+(0)(-3)(5) \\
&= 6+0+0 = 6 \\
\det A &= D_{+} - D_{-} = 6-(6) = 0
\end{aligned}
$$
 
Como $\det A = 0$, la regla de Cramer **no se puede aplicar**: el sistema no tiene solución única.
 
Para saber qué pasa, reduzco el sistema con Gauss-Jordan:
 
$$
\left[\begin{array}{ccc|c}
1 & 0 & 0 & 1 \\
0 & 1 & -1 & 3 \\
0 & 0 & 0 & 0
\end{array}\right]
$$
 
Quedó una fila de ceros: la variable sin pivote ($z$) es libre y las demás dependen de ella:
 
$$
\begin{aligned}
x &= 1 \\
y &= 3+z
\end{aligned}
$$
 
**Solución:** infinitas soluciones, con $z$ libre: $x=1$, $y=3+z$.
 
 
#### Ejercicio 54
 
**Sistema:**
 
$$
\begin{aligned}
5b-5c &= 10 \\
a-2c &= -13 \\
-4a+2b-6c &= 8
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
0 & 5 & -5 \\
1 & 0 & -2 \\
-4 & 2 & -6 \\
\hline
0 & 5 & -5 \\
1 & 0 & -2
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (0)(0)(-6)+(1)(2)(-5)+(-4)(5)(-2) \\
&= 0-10+40 = 30 \\
D_{-} &= (-5)(0)(-4)+(-2)(2)(0)+(-6)(5)(1) \\
&= 0+0-30 = -30 \\
\det A &= D_{+} - D_{-} = 30-(-30) = 60
\end{aligned}
$$
 
**Determinante de $A_{a}$** (la columna de $a$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
10 & 5 & -5 \\
-13 & 0 & -2 \\
8 & 2 & -6 \\
\hline
10 & 5 & -5 \\
-13 & 0 & -2
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (10)(0)(-6)+(-13)(2)(-5)+(8)(5)(-2) \\
&= 0+130-80 = 50 \\
D_{-} &= (-5)(0)(8)+(-2)(2)(10)+(-6)(5)(-13) \\
&= 0-40+390 = 350 \\
\det A_{a} &= D_{+} - D_{-} = 50-(350) = -300
\end{aligned}
$$
 
**Determinante de $A_{b}$** (la columna de $b$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
0 & 10 & -5 \\
1 & -13 & -2 \\
-4 & 8 & -6 \\
\hline
0 & 10 & -5 \\
1 & -13 & -2
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (0)(-13)(-6)+(1)(8)(-5)+(-4)(10)(-2) \\
&= 0-40+80 = 40 \\
D_{-} &= (-5)(-13)(-4)+(-2)(8)(0)+(-6)(10)(1) \\
&= -260+0-60 = -320 \\
\det A_{b} &= D_{+} - D_{-} = 40-(-320) = 360
\end{aligned}
$$
 
**Determinante de $A_{c}$** (la columna de $c$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
0 & 5 & 10 \\
1 & 0 & -13 \\
-4 & 2 & 8 \\
\hline
0 & 5 & 10 \\
1 & 0 & -13
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (0)(0)(8)+(1)(2)(10)+(-4)(5)(-13) \\
&= 0+20+260 = 280 \\
D_{-} &= (10)(0)(-4)+(-13)(2)(0)+(8)(5)(1) \\
&= 0+0+40 = 40 \\
\det A_{c} &= D_{+} - D_{-} = 280-(40) = 240
\end{aligned}
$$
 
**Solución:**
 
$$
\begin{aligned}
a &= \frac{\det A_{a}}{\det A} = \frac{-300}{60} = -5 \\
b &= \frac{\det A_{b}}{\det A} = \frac{360}{60} = 6 \\
c &= \frac{\det A_{c}}{\det A} = \frac{240}{60} = 4
\end{aligned}
$$
 
**Solución:** $a=-5$, $b=6$, $c=4$
 
 
#### Ejercicio 55
 
**Sistema:**
 
$$
\begin{aligned}
x-z &= 2 \\
-4x+6y &= -10 \\
-6x+5y-z &= -21
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
1 & 0 & -1 \\
-4 & 6 & 0 \\
-6 & 5 & -1 \\
\hline
1 & 0 & -1 \\
-4 & 6 & 0
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (1)(6)(-1)+(-4)(5)(-1)+(-6)(0)(0) \\
&= -6+20+0 = 14 \\
D_{-} &= (-1)(6)(-6)+(0)(5)(1)+(-1)(0)(-4) \\
&= 36+0+0 = 36 \\
\det A &= D_{+} - D_{-} = 14-(36) = -22
\end{aligned}
$$
 
**Determinante de $A_{x}$** (la columna de $x$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
2 & 0 & -1 \\
-10 & 6 & 0 \\
-21 & 5 & -1 \\
\hline
2 & 0 & -1 \\
-10 & 6 & 0
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (2)(6)(-1)+(-10)(5)(-1)+(-21)(0)(0) \\
&= -12+50+0 = 38 \\
D_{-} &= (-1)(6)(-21)+(0)(5)(2)+(-1)(0)(-10) \\
&= 126+0+0 = 126 \\
\det A_{x} &= D_{+} - D_{-} = 38-(126) = -88
\end{aligned}
$$
 
**Determinante de $A_{y}$** (la columna de $y$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
1 & 2 & -1 \\
-4 & -10 & 0 \\
-6 & -21 & -1 \\
\hline
1 & 2 & -1 \\
-4 & -10 & 0
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (1)(-10)(-1)+(-4)(-21)(-1)+(-6)(2)(0) \\
&= 10-84+0 = -74 \\
D_{-} &= (-1)(-10)(-6)+(0)(-21)(1)+(-1)(2)(-4) \\
&= -60+0+8 = -52 \\
\det A_{y} &= D_{+} - D_{-} = -74-(-52) = -22
\end{aligned}
$$
 
**Determinante de $A_{z}$** (la columna de $z$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
1 & 0 & 2 \\
-4 & 6 & -10 \\
-6 & 5 & -21 \\
\hline
1 & 0 & 2 \\
-4 & 6 & -10
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (1)(6)(-21)+(-4)(5)(2)+(-6)(0)(-10) \\
&= -126-40+0 = -166 \\
D_{-} &= (2)(6)(-6)+(-10)(5)(1)+(-21)(0)(-4) \\
&= -72-50+0 = -122 \\
\det A_{z} &= D_{+} - D_{-} = -166-(-122) = -44
\end{aligned}
$$
 
**Solución:**
 
$$
\begin{aligned}
x &= \frac{\det A_{x}}{\det A} = \frac{-88}{-22} = 4 \\
y &= \frac{\det A_{y}}{\det A} = \frac{-22}{-22} = 1 \\
z &= \frac{\det A_{z}}{\det A} = \frac{-44}{-22} = 2
\end{aligned}
$$
 
**Solución:** $x=4$, $y=1$, $z=2$
 
 
#### Ejercicio 56
 
**Sistema:**
 
$$
\begin{aligned}
4x-6y+z &= -3 \\
2x &= -6 \\
3x-4y-2z &= 5
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
4 & -6 & 1 \\
2 & 0 & 0 \\
3 & -4 & -2 \\
\hline
4 & -6 & 1 \\
2 & 0 & 0
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (4)(0)(-2)+(2)(-4)(1)+(3)(-6)(0) \\
&= 0-8+0 = -8 \\
D_{-} &= (1)(0)(3)+(0)(-4)(4)+(-2)(-6)(2) \\
&= 0+0+24 = 24 \\
\det A &= D_{+} - D_{-} = -8-(24) = -32
\end{aligned}
$$
 
**Determinante de $A_{x}$** (la columna de $x$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-3 & -6 & 1 \\
-6 & 0 & 0 \\
5 & -4 & -2 \\
\hline
-3 & -6 & 1 \\
-6 & 0 & 0
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-3)(0)(-2)+(-6)(-4)(1)+(5)(-6)(0) \\
&= 0+24+0 = 24 \\
D_{-} &= (1)(0)(5)+(0)(-4)(-3)+(-2)(-6)(-6) \\
&= 0+0-72 = -72 \\
\det A_{x} &= D_{+} - D_{-} = 24-(-72) = 96
\end{aligned}
$$
 
**Determinante de $A_{y}$** (la columna de $y$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
4 & -3 & 1 \\
2 & -6 & 0 \\
3 & 5 & -2 \\
\hline
4 & -3 & 1 \\
2 & -6 & 0
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (4)(-6)(-2)+(2)(5)(1)+(3)(-3)(0) \\
&= 48+10+0 = 58 \\
D_{-} &= (1)(-6)(3)+(0)(5)(4)+(-2)(-3)(2) \\
&= -18+0+12 = -6 \\
\det A_{y} &= D_{+} - D_{-} = 58-(-6) = 64
\end{aligned}
$$
 
**Determinante de $A_{z}$** (la columna de $z$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
4 & -6 & -3 \\
2 & 0 & -6 \\
3 & -4 & 5 \\
\hline
4 & -6 & -3 \\
2 & 0 & -6
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (4)(0)(5)+(2)(-4)(-3)+(3)(-6)(-6) \\
&= 0+24+108 = 132 \\
D_{-} &= (-3)(0)(3)+(-6)(-4)(4)+(5)(-6)(2) \\
&= 0+96-60 = 36 \\
\det A_{z} &= D_{+} - D_{-} = 132-(36) = 96
\end{aligned}
$$
 
**Solución:**
 
$$
\begin{aligned}
x &= \frac{\det A_{x}}{\det A} = \frac{96}{-32} = -3 \\
y &= \frac{\det A_{y}}{\det A} = \frac{64}{-32} = -2 \\
z &= \frac{\det A_{z}}{\det A} = \frac{96}{-32} = -3
\end{aligned}
$$
 
**Solución:** $x=-3$, $y=-2$, $z=-3$
 
 
#### Ejercicio 57
 
**Sistema:**
 
$$
\begin{aligned}
-x+2y-5z &= 26 \\
-x-4y+z &= -16 \\
-y+z &= -7
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
-1 & 2 & -5 \\
-1 & -4 & 1 \\
0 & -1 & 1 \\
\hline
-1 & 2 & -5 \\
-1 & -4 & 1
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-1)(-4)(1)+(-1)(-1)(-5)+(0)(2)(1) \\
&= 4-5+0 = -1 \\
D_{-} &= (-5)(-4)(0)+(1)(-1)(-1)+(1)(2)(-1) \\
&= 0+1-2 = -1 \\
\det A &= D_{+} - D_{-} = -1-(-1) = 0
\end{aligned}
$$
 
Como $\det A = 0$, la regla de Cramer **no se puede aplicar**: el sistema no tiene solución única.
 
Para saber qué pasa, reduzco el sistema con Gauss-Jordan:
 
$$
\left[\begin{array}{ccc|c}
1 & 0 & 3 & -12 \\
0 & 1 & -1 & 7 \\
0 & 0 & 0 & 0
\end{array}\right]
$$
 
Quedó una fila de ceros: la variable sin pivote ($z$) es libre y las demás dependen de ella:
 
$$
\begin{aligned}
x &= -12-3z \\
y &= 7+z
\end{aligned}
$$
 
**Solución:** infinitas soluciones, con $z$ libre: $x=-12-3z$, $y=7+z$.
 
 
#### Ejercicio 58
 
**Sistema:**
 
$$
\begin{aligned}
-3x-5y-z &= 11 \\
-4z &= -12 \\
5x-y+z &= 17
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
-3 & -5 & -1 \\
0 & 0 & -4 \\
5 & -1 & 1 \\
\hline
-3 & -5 & -1 \\
0 & 0 & -4
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-3)(0)(1)+(0)(-1)(-1)+(5)(-5)(-4) \\
&= 0+0+100 = 100 \\
D_{-} &= (-1)(0)(5)+(-4)(-1)(-3)+(1)(-5)(0) \\
&= 0-12+0 = -12 \\
\det A &= D_{+} - D_{-} = 100-(-12) = 112
\end{aligned}
$$
 
**Determinante de $A_{x}$** (la columna de $x$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
11 & -5 & -1 \\
-12 & 0 & -4 \\
17 & -1 & 1 \\
\hline
11 & -5 & -1 \\
-12 & 0 & -4
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (11)(0)(1)+(-12)(-1)(-1)+(17)(-5)(-4) \\
&= 0-12+340 = 328 \\
D_{-} &= (-1)(0)(17)+(-4)(-1)(11)+(1)(-5)(-12) \\
&= 0+44+60 = 104 \\
\det A_{x} &= D_{+} - D_{-} = 328-(104) = 224
\end{aligned}
$$
 
**Determinante de $A_{y}$** (la columna de $y$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-3 & 11 & -1 \\
0 & -12 & -4 \\
5 & 17 & 1 \\
\hline
-3 & 11 & -1 \\
0 & -12 & -4
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-3)(-12)(1)+(0)(17)(-1)+(5)(11)(-4) \\
&= 36+0-220 = -184 \\
D_{-} &= (-1)(-12)(5)+(-4)(17)(-3)+(1)(11)(0) \\
&= 60+204+0 = 264 \\
\det A_{y} &= D_{+} - D_{-} = -184-(264) = -448
\end{aligned}
$$
 
**Determinante de $A_{z}$** (la columna de $z$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-3 & -5 & 11 \\
0 & 0 & -12 \\
5 & -1 & 17 \\
\hline
-3 & -5 & 11 \\
0 & 0 & -12
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-3)(0)(17)+(0)(-1)(11)+(5)(-5)(-12) \\
&= 0+0+300 = 300 \\
D_{-} &= (11)(0)(5)+(-12)(-1)(-3)+(17)(-5)(0) \\
&= 0-36+0 = -36 \\
\det A_{z} &= D_{+} - D_{-} = 300-(-36) = 336
\end{aligned}
$$
 
**Solución:**
 
$$
\begin{aligned}
x &= \frac{\det A_{x}}{\det A} = \frac{224}{112} = 2 \\
y &= \frac{\det A_{y}}{\det A} = \frac{-448}{112} = -4 \\
z &= \frac{\det A_{z}}{\det A} = \frac{336}{112} = 3
\end{aligned}
$$
 
**Solución:** $x=2$, $y=-4$, $z=3$
 
 
#### Ejercicio 59
 
**Sistema:**
 
$$
\begin{aligned}
-6r+s-3t &= -2 \\
3r-t &= -15 \\
6r-5s &= -8
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
-6 & 1 & -3 \\
3 & 0 & -1 \\
6 & -5 & 0 \\
\hline
-6 & 1 & -3 \\
3 & 0 & -1
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-6)(0)(0)+(3)(-5)(-3)+(6)(1)(-1) \\
&= 0+45-6 = 39 \\
D_{-} &= (-3)(0)(6)+(-1)(-5)(-6)+(0)(1)(3) \\
&= 0-30+0 = -30 \\
\det A &= D_{+} - D_{-} = 39-(-30) = 69
\end{aligned}
$$
 
**Determinante de $A_{r}$** (la columna de $r$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-2 & 1 & -3 \\
-15 & 0 & -1 \\
-8 & -5 & 0 \\
\hline
-2 & 1 & -3 \\
-15 & 0 & -1
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-2)(0)(0)+(-15)(-5)(-3)+(-8)(1)(-1) \\
&= 0-225+8 = -217 \\
D_{-} &= (-3)(0)(-8)+(-1)(-5)(-2)+(0)(1)(-15) \\
&= 0-10+0 = -10 \\
\det A_{r} &= D_{+} - D_{-} = -217-(-10) = -207
\end{aligned}
$$
 
**Determinante de $A_{s}$** (la columna de $s$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-6 & -2 & -3 \\
3 & -15 & -1 \\
6 & -8 & 0 \\
\hline
-6 & -2 & -3 \\
3 & -15 & -1
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-6)(-15)(0)+(3)(-8)(-3)+(6)(-2)(-1) \\
&= 0+72+12 = 84 \\
D_{-} &= (-3)(-15)(6)+(-1)(-8)(-6)+(0)(-2)(3) \\
&= 270-48+0 = 222 \\
\det A_{s} &= D_{+} - D_{-} = 84-(222) = -138
\end{aligned}
$$
 
**Determinante de $A_{t}$** (la columna de $t$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-6 & 1 & -2 \\
3 & 0 & -15 \\
6 & -5 & -8 \\
\hline
-6 & 1 & -2 \\
3 & 0 & -15
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-6)(0)(-8)+(3)(-5)(-2)+(6)(1)(-15) \\
&= 0+30-90 = -60 \\
D_{-} &= (-2)(0)(6)+(-15)(-5)(-6)+(-8)(1)(3) \\
&= 0-450-24 = -474 \\
\det A_{t} &= D_{+} - D_{-} = -60-(-474) = 414
\end{aligned}
$$
 
**Solución:**
 
$$
\begin{aligned}
r &= \frac{\det A_{r}}{\det A} = \frac{-207}{69} = -3 \\
s &= \frac{\det A_{s}}{\det A} = \frac{-138}{69} = -2 \\
t &= \frac{\det A_{t}}{\det A} = \frac{414}{69} = 6
\end{aligned}
$$
 
**Solución:** $r=-3$, $s=-2$, $t=6$
 
 
#### Ejercicio 60
 
**Sistema:**
 
$$
\begin{aligned}
5a+4b &= -16 \\
2a+4b+4c &= -24 \\
6a+c &= -2
\end{aligned}
$$
 
**Determinante de $A$:**
 
$$
\left|\begin{array}{ccc}
5 & 4 & 0 \\
2 & 4 & 4 \\
6 & 0 & 1 \\
\hline
5 & 4 & 0 \\
2 & 4 & 4
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (5)(4)(1)+(2)(0)(0)+(6)(4)(4) \\
&= 20+0+96 = 116 \\
D_{-} &= (0)(4)(6)+(4)(0)(5)+(1)(4)(2) \\
&= 0+0+8 = 8 \\
\det A &= D_{+} - D_{-} = 116-(8) = 108
\end{aligned}
$$
 
**Determinante de $A_{a}$** (la columna de $a$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
-16 & 4 & 0 \\
-24 & 4 & 4 \\
-2 & 0 & 1 \\
\hline
-16 & 4 & 0 \\
-24 & 4 & 4
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (-16)(4)(1)+(-24)(0)(0)+(-2)(4)(4) \\
&= -64+0-32 = -96 \\
D_{-} &= (0)(4)(-2)+(4)(0)(-16)+(1)(4)(-24) \\
&= 0+0-96 = -96 \\
\det A_{a} &= D_{+} - D_{-} = -96-(-96) = 0
\end{aligned}
$$
 
**Determinante de $A_{b}$** (la columna de $b$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
5 & -16 & 0 \\
2 & -24 & 4 \\
6 & -2 & 1 \\
\hline
5 & -16 & 0 \\
2 & -24 & 4
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (5)(-24)(1)+(2)(-2)(0)+(6)(-16)(4) \\
&= -120+0-384 = -504 \\
D_{-} &= (0)(-24)(6)+(4)(-2)(5)+(1)(-16)(2) \\
&= 0-40-32 = -72 \\
\det A_{b} &= D_{+} - D_{-} = -504-(-72) = -432
\end{aligned}
$$
 
**Determinante de $A_{c}$** (la columna de $c$ se sustituye por los términos independientes):
 
$$
\left|\begin{array}{ccc}
5 & 4 & -16 \\
2 & 4 & -24 \\
6 & 0 & -2 \\
\hline
5 & 4 & -16 \\
2 & 4 & -24
\end{array}\right|
$$
 
$$
\begin{aligned}
D_{+} &= (5)(4)(-2)+(2)(0)(-16)+(6)(4)(-24) \\
&= -40+0-576 = -616 \\
D_{-} &= (-16)(4)(6)+(-24)(0)(5)+(-2)(4)(2) \\
&= -384+0-16 = -400 \\
\det A_{c} &= D_{+} - D_{-} = -616-(-400) = -216
\end{aligned}
$$
 
**Solución:**
 
$$
\begin{aligned}
a &= \frac{\det A_{a}}{\det A} = \frac{0}{108} = 0 \\
b &= \frac{\det A_{b}}{\det A} = \frac{-432}{108} = -4 \\
c &= \frac{\det A_{c}}{\det A} = \frac{-216}{108} = -2
\end{aligned}
$$
 
**Solución:** $a=0$, $b=-4$, $c=-2$
 
 
---
 
## 2. Ecuaciones matriciales · Ejercicios 61-68
 
> **Procedimiento:** en cada ecuación, $A$ es la matriz que multiplica a la incógnita, $B$ es la matriz que se suma o se resta y $R$ es el resultado.
>
> 1. Despejo el término con la incógnita (paso $B$ al otro lado sumando o restando matrices).
> 2. Calculo $\det A$. Para una matriz $2\times2$: $\det A=ad-bc$.
> 3. Calculo la inversa $A^{-1}$: $A^{-1}=\dfrac{1}{\det A}\,\text{adj}(A)$. En una matriz $2\times2$ la adjunta se obtiene intercambiando los elementos de la diagonal principal y cambiando el signo de los de la diagonal secundaria.
> 4. Multiplico por la inversa a la izquierda: si $AX = P$, entonces $X = A^{-1}P$.
>
> Si $\det A = 0$, no existe $A^{-1}$ y la ecuación se resuelve como un sistema de ecuaciones.
 
 
#### Ejercicio 61
 
$$
\begin{bmatrix}
0 & 0 \\
5 & -5
\end{bmatrix} X- \begin{bmatrix}
6 \\
2
\end{bmatrix} = \begin{bmatrix}
-6 \\
8
\end{bmatrix}
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
AX-B &= R \\
AX &= R+B
\end{aligned}
$$
 
$$
AX= \begin{bmatrix}
-6 \\
8
\end{bmatrix} + \begin{bmatrix}
6 \\
2
\end{bmatrix} = \begin{bmatrix}
-6+6 \\
8+2
\end{bmatrix} = \begin{bmatrix}
0 \\
10
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (0)(-5)-(0)(5) = 0
\end{aligned}
$$
 
Como $\det A = 0$, la matriz $A$ **no tiene inversa**. Planteo la ecuación como un sistema de ecuaciones con la incógnita formada por $x$ y $y$.
 
**Paso 3:** multiplico $A$ por la incógnita e igualo con el resultado.
 
$$
\begin{bmatrix}
0 & 0 \\
5 & -5
\end{bmatrix} \begin{bmatrix}
x \\
y
\end{bmatrix} = \begin{bmatrix}
0 \\
10
\end{bmatrix}
$$
 
$$
\begin{aligned}
0x+0y &= 0 \\
5x-5y &= 10 \\
x-y &= 2 \\
x &= y+2
\end{aligned}
$$
 
La primera ecuación ($0=0$) siempre se cumple y la segunda deja a $y$ libre.
 
**Solución:** infinitas soluciones, con $y$ libre:
 
$$
X= \begin{bmatrix}
y+2 \\
y
\end{bmatrix}
$$
 
 
#### Ejercicio 62
 
$$
\begin{bmatrix}
10 & 5 \\
2 & 0
\end{bmatrix} Z+ \begin{bmatrix}
-1 & 1 \\
-2 & -7
\end{bmatrix} = \begin{bmatrix}
29 & 16 \\
14 & -7
\end{bmatrix}
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
AZ+B &= R \\
AZ &= R-B
\end{aligned}
$$
 
$$
AZ= \begin{bmatrix}
29 & 16 \\
14 & -7
\end{bmatrix} - \begin{bmatrix}
-1 & 1 \\
-2 & -7
\end{bmatrix} = \begin{bmatrix}
29-(-1) & 16-1 \\
14-(-2) & -7-(-7)
\end{bmatrix} = \begin{bmatrix}
30 & 15 \\
16 & 0
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (10)(0)-(5)(2) = -10
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= -\frac{1}{10} \begin{bmatrix}
0 & -5 \\
-2 & 10
\end{bmatrix}
$$
 
**Paso 4:** Z se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= 0(30)+(-5)(16) = 0-80 = -80 \\
D_{12} &= 0(15)+(-5)(0) = 0+0 = 0 \\
D_{21} &= -2(30)+10(16) = -60+160 = 100 \\
D_{22} &= -2(15)+10(0) = -30+0 = -30
\end{aligned}
$$
 
$$
Z= -\frac{1}{10} \begin{bmatrix}
-80 & 0 \\
100 & -30
\end{bmatrix} = \begin{bmatrix}
8 & 0 \\
-10 & 3
\end{bmatrix}
$$
 
**Solución:**
 
$$
Z= \begin{bmatrix}
8 & 0 \\
-10 & 3
\end{bmatrix}
$$
 
 
#### Ejercicio 63
 
$$
\begin{bmatrix}
6 \\
0
\end{bmatrix} = \begin{bmatrix}
-3 & -2 \\
7 & 8
\end{bmatrix} C+ \begin{bmatrix}
5 \\
-11
\end{bmatrix}
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
R &= AC+B \\
AC &= R-B
\end{aligned}
$$
 
$$
AC= \begin{bmatrix}
6 \\
0
\end{bmatrix} - \begin{bmatrix}
5 \\
-11
\end{bmatrix} = \begin{bmatrix}
6-5 \\
0-(-11)
\end{bmatrix} = \begin{bmatrix}
1 \\
11
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (-3)(8)-(-2)(7) = -10
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= -\frac{1}{10} \begin{bmatrix}
8 & 2 \\
-7 & -3
\end{bmatrix}
$$
 
**Paso 4:** C se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= 8(1)+2(11) = 8+22 = 30 \\
D_{21} &= -7(1)+(-3)(11) = -7-33 = -40
\end{aligned}
$$
 
$$
C= -\frac{1}{10} \begin{bmatrix}
30 \\
-40
\end{bmatrix} = \begin{bmatrix}
-3 \\
4
\end{bmatrix}
$$
 
**Solución:**
 
$$
C= \begin{bmatrix}
-3 \\
4
\end{bmatrix}
$$
 
 
#### Ejercicio 64
 
$$
\begin{bmatrix}
6 & -37 \\
-4 & -47
\end{bmatrix} = \begin{bmatrix}
11 & -2 \\
5 & -2
\end{bmatrix} - \left( \begin{bmatrix}
-2 & 3 \\
-3 & 3
\end{bmatrix} Y \right)
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
R &= B-AY \\
AY &= B-R
\end{aligned}
$$
 
$$
AY= \begin{bmatrix}
11 & -2 \\
5 & -2
\end{bmatrix} - \begin{bmatrix}
6 & -37 \\
-4 & -47
\end{bmatrix} = \begin{bmatrix}
11-6 & -2-(-37) \\
5-(-4) & -2-(-47)
\end{bmatrix} = \begin{bmatrix}
5 & 35 \\
9 & 45
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (-2)(3)-(3)(-3) = 3
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= \frac{1}{3} \begin{bmatrix}
3 & -3 \\
3 & -2
\end{bmatrix}
$$
 
**Paso 4:** Y se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= 3(5)+(-3)(9) = 15-27 = -12 \\
D_{12} &= 3(35)+(-3)(45) = 105-135 = -30 \\
D_{21} &= 3(5)+(-2)(9) = 15-18 = -3 \\
D_{22} &= 3(35)+(-2)(45) = 105-90 = 15
\end{aligned}
$$
 
$$
Y= \frac{1}{3} \begin{bmatrix}
-12 & -30 \\
-3 & 15
\end{bmatrix} = \begin{bmatrix}
-4 & -10 \\
-1 & 5
\end{bmatrix}
$$
 
**Solución:**
 
$$
Y= \begin{bmatrix}
-4 & -10 \\
-1 & 5
\end{bmatrix}
$$
 
 
#### Ejercicio 65
 
$$
\begin{bmatrix}
-23 & -5 \\
31 & -5
\end{bmatrix} = \begin{bmatrix}
-2 & 5 \\
2 & -6
\end{bmatrix} C- \begin{bmatrix}
-3 & -2 \\
3 & 9
\end{bmatrix}
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
R &= AC-B \\
AC &= R+B
\end{aligned}
$$
 
$$
AC= \begin{bmatrix}
-23 & -5 \\
31 & -5
\end{bmatrix} + \begin{bmatrix}
-3 & -2 \\
3 & 9
\end{bmatrix} = \begin{bmatrix}
-23+(-3) & -5+(-2) \\
31+3 & -5+9
\end{bmatrix} = \begin{bmatrix}
-26 & -7 \\
34 & 4
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (-2)(-6)-(5)(2) = 2
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= \frac{1}{2} \begin{bmatrix}
-6 & -5 \\
-2 & -2
\end{bmatrix}
$$
 
**Paso 4:** C se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= -6(-26)+(-5)(34) = 156-170 = -14 \\
D_{12} &= -6(-7)+(-5)(4) = 42-20 = 22 \\
D_{21} &= -2(-26)+(-2)(34) = 52-68 = -16 \\
D_{22} &= -2(-7)+(-2)(4) = 14-8 = 6
\end{aligned}
$$
 
$$
C= \frac{1}{2} \begin{bmatrix}
-14 & 22 \\
-16 & 6
\end{bmatrix} = \begin{bmatrix}
-7 & 11 \\
-8 & 3
\end{bmatrix}
$$
 
**Solución:**
 
$$
C= \begin{bmatrix}
-7 & 11 \\
-8 & 3
\end{bmatrix}
$$
 
 
#### Ejercicio 66
 
$$
\begin{bmatrix}
11 & 9 \\
4 & -8
\end{bmatrix} + \begin{bmatrix}
2 & 6 \\
-1 & -1
\end{bmatrix} X= \begin{bmatrix}
1 & -13 \\
7 & -5
\end{bmatrix}
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
B+AX &= R \\
AX &= R-B
\end{aligned}
$$
 
$$
AX= \begin{bmatrix}
1 & -13 \\
7 & -5
\end{bmatrix} - \begin{bmatrix}
11 & 9 \\
4 & -8
\end{bmatrix} = \begin{bmatrix}
1-11 & -13-9 \\
7-4 & -5-(-8)
\end{bmatrix} = \begin{bmatrix}
-10 & -22 \\
3 & 3
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (2)(-1)-(6)(-1) = 4
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= \frac{1}{4} \begin{bmatrix}
-1 & -6 \\
1 & 2
\end{bmatrix}
$$
 
**Paso 4:** X se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= -1(-10)+(-6)(3) = 10-18 = -8 \\
D_{12} &= -1(-22)+(-6)(3) = 22-18 = 4 \\
D_{21} &= 1(-10)+2(3) = -10+6 = -4 \\
D_{22} &= 1(-22)+2(3) = -22+6 = -16
\end{aligned}
$$
 
$$
X= \frac{1}{4} \begin{bmatrix}
-8 & 4 \\
-4 & -16
\end{bmatrix} = \begin{bmatrix}
-2 & 1 \\
-1 & -4
\end{bmatrix}
$$
 
**Solución:**
 
$$
X= \begin{bmatrix}
-2 & 1 \\
-1 & -4
\end{bmatrix}
$$
 
 
#### Ejercicio 67
 
$$
\begin{bmatrix}
-25 \\
-9
\end{bmatrix} = \begin{bmatrix}
-2 \\
10
\end{bmatrix} + \begin{bmatrix}
-4 & -11 \\
-2 & -7
\end{bmatrix} Y
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
R &= B+AY \\
AY &= R-B
\end{aligned}
$$
 
$$
AY= \begin{bmatrix}
-25 \\
-9
\end{bmatrix} - \begin{bmatrix}
-2 \\
10
\end{bmatrix} = \begin{bmatrix}
-25-(-2) \\
-9-10
\end{bmatrix} = \begin{bmatrix}
-23 \\
-19
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (-4)(-7)-(-11)(-2) = 6
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= \frac{1}{6} \begin{bmatrix}
-7 & 11 \\
2 & -4
\end{bmatrix}
$$
 
**Paso 4:** Y se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= -7(-23)+11(-19) = 161-209 = -48 \\
D_{21} &= 2(-23)+(-4)(-19) = -46+76 = 30
\end{aligned}
$$
 
$$
Y= \frac{1}{6} \begin{bmatrix}
-48 \\
30
\end{bmatrix} = \begin{bmatrix}
-8 \\
5
\end{bmatrix}
$$
 
**Solución:**
 
$$
Y= \begin{bmatrix}
-8 \\
5
\end{bmatrix}
$$
 
 
#### Ejercicio 68
 
$$
\begin{bmatrix}
0 \\
-4
\end{bmatrix} - \left( \begin{bmatrix}
3 & 2 \\
1 & 3
\end{bmatrix} X \right) = \begin{bmatrix}
9 \\
6
\end{bmatrix}
$$
 
**Paso 1:** despejo el término con la incógnita.
 
$$
\begin{aligned}
B-AX &= R \\
AX &= B-R
\end{aligned}
$$
 
$$
AX= \begin{bmatrix}
0 \\
-4
\end{bmatrix} - \begin{bmatrix}
9 \\
6
\end{bmatrix} = \begin{bmatrix}
0-9 \\
-4-6
\end{bmatrix} = \begin{bmatrix}
-9 \\
-10
\end{bmatrix}
$$
 
**Paso 2:** determinante de $A$.
 
$$
\begin{aligned}
\det A &= (3)(3)-(2)(1) = 7
\end{aligned}
$$
 
**Paso 3:** inversa de $A$.
 
$$
A^{-1}= \frac{1}{7} \begin{bmatrix}
3 & -2 \\
-1 & 3
\end{bmatrix}
$$
 
**Paso 4:** X se obtiene multiplicando la adjunta por el resultado del paso 1 y dividiendo entre $\det A$.
 
$$
\begin{aligned}
D_{11} &= 3(-9)+(-2)(-10) = -27+20 = -7 \\
D_{21} &= -1(-9)+3(-10) = 9-30 = -21
\end{aligned}
$$
 
$$
X= \frac{1}{7} \begin{bmatrix}
-7 \\
-21
\end{bmatrix} = \begin{bmatrix}
-1 \\
-3
\end{bmatrix}
$$
 
**Solución:**
 
$$
X= \begin{bmatrix}
-1 \\
-3
\end{bmatrix}
$$
 