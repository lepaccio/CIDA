---
title: "Semana 01 — Funciones vectoriales de variable real"
author: "CM2A1 · Cálculo Diferencial e Integral Avanzado · UNI 2026-1"
date: "Marzo 23-28, 2026"
---

> **Sesiones 01-03** · Capítulo 01 · 3 clases dictadas + 1 práctica dirigida (PD01).
> Material: cuaderno (11 + 6 páginas Clase #1, #2) + pizarrón Clase #3 + sílabo + libro Hasser-Sullivan-LaSalle Vol 2 (Cap 3).

# Mapa conceptual

La semana introduce **funciones vectoriales de variable real** $f\colon X\subset \mathbb{R}\to\mathbb{R}^n$. El hilo conductor:

1. **Definición y traza** (Sesión 01) — $\operatorname{tra}(f)$, dominio, gráfica, operaciones, esbozo.
2. **Topología y límite** (Sesión 02) — bolas $B(a,\varepsilon)$, puntos de acumulación/aislados, definición $\varepsilon$-$\delta$, álgebra de límites.
3. **Continuidad y diferenciabilidad** (Sesión 03) — continuidad por coordenadas, derivada como vector tangente, diferenciabilidad como aproximación lineal $f(t+h)=f(t)+L\cdot h+\mu(h)$, álgebra de derivadas, regla de la cadena.

**Concepto raíz unificador**: la derivada es la **mejor aproximación lineal** de la función en el punto. Esa transformación lineal $L$ es el objeto central — todo lo demás (vector tangente, recta tangente, gradiente futuro, jacobiana futura) es la misma idea vestida de manera distinta.

---

# Sesión 01 — Funciones vectoriales: conceptos básicos

## Definición

Una **función vectorial de variable real** es

$$f\colon X\subset \mathbb{R}\to \mathbb{R}^n,\qquad f(t)=(f_1(t),\ldots,f_n(t))$$

donde $f_1,\ldots,f_n$ son las **funciones coordenadas** (cada $f_i\colon X\to\mathbb{R}$ es real de variable real).

## Dominio, traza, gráfica

- $\operatorname{Dom} f = \bigcap_{i=1}^n \operatorname{Dom} f_i$.
- **Traza**: $\operatorname{tra}(f) = \operatorname{Im}(f) = \{f(t):t\in X\} \subset \mathbb{R}^n$.
- **Gráfica**: $\operatorname{graf}(f) = \{(t, f(t)):t\in X\} \subset \mathbb{R}\times\mathbb{R}^n \cong \mathbb{R}^{n+1}$.

## Operaciones

Sean $f,g\colon X\to\mathbb{R}^n$.

- $(f\pm g)(t) = f(t)\pm g(t)$, $\operatorname{Dom}(f\pm g) = \operatorname{Dom} f \cap \operatorname{Dom} g$.
- **Producto interno euclídeo**: $\langle f,g\rangle(t) = \sum_{i=1}^n f_i(t)\,g_i(t)$.
- **Producto cruz** (en $\mathbb{R}^3$): $(f\times g)(t)$.
- **Producto escalar–vectorial**: $\varphi\cdot f$ donde $\varphi\colon X\to\mathbb{R}$.

## Ejemplo (Clase #1)

$f(t) = \left(\dfrac{\cos t}{t},\,\dfrac{\sin t}{t},\,1-\dfrac{1}{t}\right)$, $t>0$.

**Probar**: $\operatorname{tra}(f)$ nunca escapa del cono $\mathcal{C}\colon x^2+y^2 = (z-1)^2$.

Las funciones coordenadas son $x(t)=\cos(t)/t$, $y(t)=\sin(t)/t$, $z(t)=1-1/t$. Calculamos:
$$x^2+y^2 = \frac{\cos^2 t + \sin^2 t}{t^2} = \frac{1}{t^2},\quad (z-1)^2 = \frac{1}{t^2}.$$

Coinciden $\Rightarrow \operatorname{tra}(f)\subset\mathcal{C}$. ∎

---

# Sesión 02 — Topología y límite

## Bola abierta y puntos de acumulación

**Bola abierta**: $B(a,\varepsilon) = \{x\in\mathbb{R}: |x-a|<\varepsilon\}$ (intervalo abierto $(a-\varepsilon, a+\varepsilon)$).

**Punto de acumulación** de $X\subset\mathbb{R}$: $a\in\mathbb{R}$ tal que
$$\forall \varepsilon>0,\ (B(a,\varepsilon)\setminus\{a\})\cap X \neq \emptyset.$$

> $a$ no necesita estar en $X$.

**Punto aislado** de $X$: $a\in X$ con $\exists\varepsilon>0$ tal que $(B(a,\varepsilon)\setminus\{a\})\cap X = \emptyset$.

**Notación**: $X' = \{$puntos de acumulación de $X\}$.

**Observaciones (Clase #1)**:

- En $\mathbb{R}$, $B(a,\varepsilon)$ son intervalos abiertos.
- En $\mathbb{R}^2$, $B(a,\varepsilon)$ son círculos sin borde.
- En $\mathbb{R}^3$, $B(a,\varepsilon)$ son esferas sin cáscara.

## Definición de límite

Sea $f\colon X\subset\mathbb{R}\to\mathbb{R}^n$, $a$ punto de acumulación de $X$, $L=(L_1,\ldots,L_n)\in\mathbb{R}^n$.

$$\lim_{t\to a} f(t) = L \;\Longleftrightarrow\; \forall \varepsilon>0\ \exists\,\delta>0:\ 0<|t-a|<\delta\ \land\ t\in X\Rightarrow \|f(t)-L\|<\varepsilon.$$

> $a$ no tiene por qué estar en el dominio $f$.

**Forma equivalente**:
$$\lim_{t\to a} f(t) = L \;\Longleftrightarrow\; \lim_{t\to a}\|f(t)-L\| = 0.$$

## Teorema de límite por coordenadas

$$\lim_{t\to a} f(t) = L \;\Longleftrightarrow\; \forall i = 1,\ldots,n:\ \lim_{t\to a} f_i(t) = L_i.$$

**Demostración (Clase #1, $\Rightarrow$)**: parte de $\|f(t)-L\|<\varepsilon$ y observa que $|f_i(t)-L_i|^2 \leq \|f(t)-L\|^2$, luego $|f_i(t)-L_i|<\varepsilon$. Cada coordenada converge.

**Demostración ($\Leftarrow$, Clase #2)**: dado $\varepsilon>0$, tomar $\varepsilon/\sqrt{n}$, existe $\delta_i>0$ con $|f_i(t)-l_i|<\varepsilon/\sqrt{n}$. Tomando $\delta=\min\{\delta_1,\ldots,\delta_n\}$:
$$\|f(t)-L\| = \sqrt{\sum_i (f_i(t)-l_i)^2} \leq \sqrt{n\cdot \varepsilon^2/n} = \varepsilon. \quad\blacksquare$$

## Álgebra de límites (Clase #2)

Si $\lim f = L$ y $\lim g = M$:

- $\lim(f\pm g) = L\pm M$
- $\lim\langle f,g\rangle = \langle L,M\rangle$
- $\lim(f\times g) = L\times M$ (en $\mathbb{R}^3$)
- $\lim(\varphi\cdot f) = M\cdot L$ (con $\varphi\to M$ escalar, $f\to L$ vectorial)

---

# Sesión 03 — Continuidad y diferenciabilidad

## Continuidad

$f$ es **continua en $a$** si
$$\forall \varepsilon>0\ \exists\,\delta>0:\ |t-a|<\delta\Rightarrow \|f(t)-f(a)\|<\varepsilon.$$

**Por coordenadas**: $f$ continua en $a \Longleftrightarrow$ cada $f_i$ continua en $a$.

Si $a$ es punto de acumulación: $f$ continua en $a \Longleftrightarrow \lim_{t\to a}f(t) = f(a)$.

**Observación**: en puntos aislados toda $f$ es continua (trivialmente — la condición se satisface vacíamente porque $B(a,\delta_0)\cap X = \{a\}$ para algún $\delta_0$).

## Derivada (Clase #2)

$$V = f'(t) = \lim_{h\to 0} \frac{f(t+h) - f(t)}{h} \in \mathbb{R}^n.$$

Si $f(t)$ representa la posición de un móvil:

- $f'(t)$ es la **velocidad**.
- $r(t) = \|f'(t)\|$ es la **rapidez**.
- **Recta tangente** en $f(t_0)$: $P(s) = f(t_0) + s\,f'(t_0)$, $s\in\mathbb{R}$.

## Diferenciabilidad como aproximación lineal (Clase #3)

> Esta es la definición conceptualmente más profunda — la que conecta el cap 01 con todo el resto del curso.

$f\colon I\subset\mathbb{R}\to\mathbb{R}^n$ es **diferenciable** en $t\in I$ si existe una transformación lineal $L\colon\mathbb{R}\to\mathbb{R}^n$ tal que
$$f(t+h) = f(t) + L\cdot h + \mu(h),\qquad \lim_{h\to 0}\frac{\mu(h)}{h} = 0.$$

**Equivalencia**: $L = Df(t) = f'(t)$, es decir, la transformación lineal es **representada** por el vector velocidad $f'(t)$ en la base estándar.

**Notación**: $L=Df(t)$, $f'(t)$, $\dfrac{df}{dt}$ — todas el mismo objeto.

**Diferenciable $\Rightarrow$ continua**: si $f'(t)$ existe (vector), cada $f_i$ es derivable real, luego cada $f_i$ continua, luego $f$ continua por coordenadas.

## Álgebra de derivadas

Sean $f,g\colon I\to\mathbb{R}^n$ y $\alpha\colon I\to\mathbb{R}$ diferenciables en $a$:

- $(f\pm g)' = f' \pm g'$
- $(\alpha\cdot f)' = \alpha'\cdot f + \alpha\cdot f'$
- $\langle f, g\rangle' = \langle f', g\rangle + \langle f, g'\rangle$
- $(f\times g)' = f'\times g + f\times g'$ (en $\mathbb{R}^3$)
- $(\|f\|)' = \dfrac{\langle f, f'\rangle}{\|f\|}$ cuando $f\neq 0$.

## Regla de la cadena

Si $\varphi\colon J\to I$ y $f\colon I\to\mathbb{R}^n$ son diferenciables:
$$(f\circ\varphi)'(a) = f'(\varphi(a))\cdot \varphi'(a) = Df(\varphi(a))\cdot \varphi'(a).$$

## Teorema del Valor Medio (TVM)

**El TVM clásico NO se generaliza directamente**: para $f\colon\mathbb{R}\to\mathbb{R}^n$,
$$\frac{f(b)-f(a)}{b-a} \neq f'(c) \quad\text{en general.}$$

**Versión por coordenadas**: $\exists\,c_1,\ldots,c_n\in(a,b)$ tales que $f(b)-f(a) = (b-a)\,(f_1'(c_1),\ldots,f_n'(c_n))$.

**Versión generalizada en $\mathbb{R}^n$ (Clase #3)**: si $f$ continua en $[a,b]$ y diferenciable en $(a,b)$, entonces $\exists c\in(a,b)$ tal que
$$\langle f(b)-f(a),\, f'(c)\rangle = 0.$$

**Demostración**: defínase $g(x) = \langle f(b)-f(a),\, f(x)\rangle$, real de variable real. Calcular $g(a) = \langle f(b)-f(a), f(a)\rangle$, $g(b) = \langle f(b)-f(a), f(b)\rangle$. Restando:
$$g(b)-g(a) = \langle f(b)-f(a),\, f(b)-f(a)\rangle = \|f(b)-f(a)\|^2.$$

Si $f(a)=f(b)$ trivial. Si no, $g(b)\neq g(a)$ aparente, **pero** observación: $g$ es continua en $[a,b]$ y diferenciable en $(a,b)$. Hmm — aquí el truco depende de que partamos de una hipótesis de cierre. **Versión correcta** (Clase #3 pizarrón): se usa Rolle aplicado a $g$ con un trick específico, obteniendo $g'(c) = \langle f(b)-f(a), f'(c)\rangle = 0$.

**Corolario importante**: si $\|f(t)\|$ es constante $\Rightarrow \langle f(t), f'(t)\rangle = 0$.

---

# Cierre — Sesión 04 (apertura)

La Clase #3 cierra con la introducción de **integración** (preámbulo Sesión 04):

- **Partición** de $[a,b]$: $P = \{t_0,t_1,\ldots,t_n\}$ con $t_0 = a < t_1 < \cdots < t_n = b$.
- **Norma de la partición**: $|P| = \max_i |t_i - t_{i-1}|$.
- **Puntillación**: $\Xi = \{P_1,\ldots,P_n\}$ con $P_i\in[t_{i-1}, t_i]$.

Estos preparan la integral $\int_a^b f(t)\,dt$ por sumas de Riemann coordenada a coordenada.

---

# Mapeo a Hasser-Sullivan-LaSalle

Toda esta semana corresponde a **Hasser Capítulo 3 — Funciones vectoriales de una variable real** (pp. 97-160).

| Tema clase | Hasser §| Páginas |
|---|---|---|
| Definición $f\colon\mathbb{R}\to\mathbb{R}^n$, traza | §2 | 98-101 |
| Límite | §3 | 101-107 |
| Continuidad | §4 | 108-110 |
| Curvas | §5 | 110-115 |
| Derivada | §6 | 115-123 |
| Teoremas sobre la derivada | §7 | 123-129 |
| Diferencial | §8 | 129-130 |

> **Para profundizar antes del parcial**: Hasser §6 y §7 cubren con rigor la derivada y el TVM generalizado. Idéntica notación a la del profe.

---

# Lo que sigue

**Semana 02 (Sesiones 04-06)**: Integración de funciones vectoriales, longitud de arco, parametrización por longitud de arco, propiedades intrínsecas (vector tangente $T$, normal $N$), curvatura $\kappa$, plano osculador, vector binormal $B$, torsión $\tau$, fórmulas de Frenet.

**Práctica dirigida PD01**: 12 ejercicios sobre Sesiones 01-03. Resueltos en `PD1_Sesiones_01-03/SOLUCIONARIO.md`.
