# Clase #6 — 28 abril 2026

Cubre cierre **Sesión 15** (Cap 02: Multiplicadores de Lagrange) + apertura **Sesión 16** (Cap 03: Funciones vectoriales de variable vectorial — transformaciones lineales y afines).

## Bloque A — Multiplicadores de Lagrange

1. **01–02_panoramica** — vistas generales del salón (contexto, contenido distante).
2. **03_Teorema_Lagrange_y_Lagrangiano** —
   - **Teorema**: $f\colon U\to\mathbb{R}$, $f\in C^1(U)$, $g_1,\ldots,g_m\colon U\to\mathbb{R}$ de clase $C^1$ ($m<n$). Hipersuperficie $M=\{x\in U:g_i(x)=0,\ i=1,\ldots,m\}$. Si $p\in M$ es extremo de $f|_M$ y $\det(\partial g_i/\partial x_j(p))\neq 0$, entonces existen multiplicadores $\lambda_1,\ldots,\lambda_m$ tq:
     $$\nabla f(p) + \sum_{k=1}^m \lambda_k\,\nabla g_k(p) = 0.$$
   - **Lagrangiano**: $F(x,\lambda_1,\ldots,\lambda_m) = f(x) + \sum_{k=1}^m \lambda_k\,g_k(x)$. Los extremos de $f|_M$ se buscan en los puntos críticos de $F$.
3. **04_Ejemplo_elipse_y_planteo_Ej1_Ej2** — Aplicación: maximizar $f(x,y)=x^2 y^2$ sobre la elipse $g(x,y)=(x-3)^2+(y-4)^2/4-1=0$. Lagrangiano $F(x,y,\lambda)$, sistema $\partial F/\partial x = \partial F/\partial y = \partial F/\partial \lambda = 0$. Resolución parcial: $x=3\lambda/(1+2\lambda)$, $y=4\lambda/(4+\lambda)$. Plantea **Ej (1)** plano tangente y **Ej (2)** maximizar volumen cilindro inscrito en esfera.

## Bloque B — Aplicación: plano tangente vía teorema de la función implícita

4. **05_Plano_tangente_via_funcion_implicita** —
   - Curva/superficie $x^2+y^2-(z-5)/3=0$, $z=f(x,y)$ definida implícitamente. Plano tangente en $(2,1,4)$.
   - $F(x,y,z)=x^2+y^2-(z-5)/3$. $F_x=2x$, $F_y=2y$, $F_z=-1/3$. $F_z(2,1,4)\neq 0\Rightarrow z=f(x,y)$ localmente $C^1$.
   - $f_x = -F_x/F_z$, $f_y=-F_y/F_z$. Plano tangente: $z = f(x_0,y_0) + f_x(x_0,y_0)(x-x_0) + f_y(x_0,y_0)(y-y_0)$.

## Bloque C — Cap 03: Transformaciones lineales y afines (Sesión 16)

5. **06_Cap03_Trans_lineales_y_afines_def** —
   - **Trans afín** $T\colon D\subset\mathbb{R}^n\to\mathbb{R}^n$: $T(v)=X+Av$ con $A=(a_{ij})_{n\times n}$, $b=(b_1,\ldots,b_n)$.
   - **Obs**: si parte traslación nula, $T$ es **lineal**.
   - **Ejemplo**: $T\colon[0,\pi]\times[0,\pi]\to\mathbb{R}^3$, $(u,v)\mapsto(\sin u,\sin v,\cos v)$. Movimiento fijando $v_0$ se obtiene curva en $T(D)$.
   - **Ejemplo lineal**: $T(u,v)=(4u+3v-2,\ 3u-2v-1)=u(4,3)+v(3,-2)+(-2,-1)=\begin{pmatrix}4&3\\3&-2\end{pmatrix}\binom{u}{v}+\binom{-2}{-1}$.

6. **07_Teoremas_trans_R2_R2_y_R2_R3** —
   - **Teorema** $T\colon\mathbb{R}^2\to\mathbb{R}^2$ afín, $T(u)=X+Au$:
     - $\det A\neq 0 \Leftrightarrow T$ inyectiva, $T(\mathbb{R}^2)=\mathbb{R}^2$.
     - $\det A=0$, $\operatorname{rank} A=1\Rightarrow T$ envía $\mathbb{R}^2$ a una recta.
     - $\operatorname{rank} A=0\Rightarrow T$ envía $\mathbb{R}^2$ a un punto.
   - **Teorema** $T\colon\mathbb{R}^2\to\mathbb{R}^3$: rango $\leq 2$. Ejemplo $T(u,v)=(4u+3v,\ 3u-2v,\ 2u-3v)$ con $\det=0$ envía $\mathbb{R}^2$ a una recta de $\mathbb{R}^3$ (la traza es $y=4-2x$ tras eliminación).

## Mapeo silabo

- **Sesión 15** (Semana 05): Multiplicadores de Lagrange — bloques A, B.
- **Sesión 16** (Semana 06): Cap 03 trans lineales/afines — bloques C.
- **Práctica dirigida**: PD05 (Sesiones 13-15) y PD06 (Sesiones 16-18).
- **Examen parcial**: 16 mayo, sesiones 01-21.
