# Lenguajes de Programación — Examen de práctica Tema 3

**Universidad de Valladolid – Departamento de Informática**
**Lenguajes de Programación, 3º curso del Grado en Ingeniería Informática. Mención IS**

---

| Apellidos | |
|---|---|
| Nombre | D.N.I. |

**Instrucciones**

1. El tiempo disponible es de **30 minutos**.
2. Cada problema debe resolverse en una hoja distinta.
3. El nombre del alumno debe aparecer en todas las hojas.
4. Todos los alumnos deben entregar esta hoja, aunque no realicen los ejercicios.

---

## Problema 1. **[5 ptos]**

Diseñar la tabla **TASP** (Tabla de Análisis Sintáctico Predictivo) para la siguiente gramática y determinar si es **LL(1)**.

$$
\begin{cases}
S \to A\,B \\
A \to a\,A\,b \mid \varepsilon \\
B \to c\,B \mid d
\end{cases}
$$

---

## Problema 2.

Dada la gramática:

$$
\begin{cases}
S \to A \mid A\,b \\
A \to a\,A \mid a
\end{cases}
$$

Sin llegar a diseñar ninguna de las tablas necesarias para su análisis sintáctico:

a) **[4 ptos]** Determinar si la gramática es **LR(0)**.

b) **[1 pto]** Determinar si la gramática es **SLR(1)**, evaluando **todos** los conflictos que hayan podido aparecer en el apartado anterior.

---
---

# Soluciones detalladas

A continuación se desarrollan las soluciones paso a paso, con las definiciones y algoritmos del Tema 3 aplicados explícitamente, de modo que sirvan a la vez como guion de repaso.

---

## Solución del Problema 1

### Paso 0. Recordatorio del procedimiento

Para construir la TASP y decidir si la gramática es LL(1) seguiremos los pasos habituales del Tema 3.2:

1. Calcular **CABECERAS** (`FIRST`) de cada no terminal.
2. Calcular **SIGUIENTES** (`FOLLOW`) de cada no terminal.
3. Rellenar la TASP aplicando las dos reglas de construcción.
4. Comprobar si hay **colisiones** (dos producciones en una misma celda) → si no las hay, la gramática es LL(1).

Numeramos las producciones para referirlas cómodamente:

| nº | producción |
|---|---|
| (1) | `S → A B` |
| (2) | `A → a A b` |
| (3) | `A → ε` |
| (4) | `B → c B` |
| (5) | `B → d` |

### Paso 1. Cálculo de CABECERAS (FIRST)

**Definición.** `FIRST(α) = { a ∈ Σ_T  /  α ⇒* a β } ∪ { ε } (si α ⇒* ε)`.

**Reglas útiles:**
- `FIRST(a) = {a}` para todo terminal.
- `FIRST(A) = ⋃_{A→α ∈ P} FIRST(α)`.
- `FIRST(X₁X₂…X_p) = (FIRST(X₁)−{ε}) ∪ … ∪ (FIRST(X_k)−{ε}) ∪ FIRST(X_{k+1})`, donde `X₁,…,X_k` son todos anulables y `X_{k+1}` no lo es. Si todos lo son, `ε ∈ FIRST(X₁…X_p)`.

**Símbolos anulables.** Aplicamos el algoritmo de marcado:
- Inicialmente se marca `A` porque existe `A → ε`.
- Ningún otro no terminal tiene un consecuente formado sólo por anulables, así que el algoritmo termina.

Anulables = { `A` }. En particular `S` **no** es anulable (porque `B` no lo es) y `B` **no** es anulable.

**Cálculo:**

| no terminal | razonamiento | `FIRST` |
|---|---|---|
| `B` | `FIRST(cB) ∪ FIRST(d) = {c} ∪ {d}` | `{c, d}` |
| `A` | `FIRST(aAb) ∪ FIRST(ε) = {a} ∪ {ε}` | `{a, ε}` |
| `S` | `FIRST(AB)`; `A` anulable ⇒ `(FIRST(A)−{ε}) ∪ FIRST(B) = {a} ∪ {c,d}` | `{a, c, d}` |

### Paso 2. Cálculo de SIGUIENTES (FOLLOW)

**Definición.** `FOLLOW(A) = { a ∈ Σ_T  /  S ⇒* α A a β } ∪ { $ si A puede aparecer al final }`.

**Algoritmo (dos reglas + paso 0):**

- **Paso 0.** `$ ∈ FOLLOW(S)`.
- **Regla 1.** Para cada regla `B → α A β` con `β ≠ ε`: `(FIRST(β) − {ε}) ⊆ FOLLOW(A)`.
- **Regla 2.** Para cada regla `B → α A` o `B → α A β` con `β ⇒* ε`: `FOLLOW(B) ⊆ FOLLOW(A)`.

Se itera hasta punto fijo.

**Trazado sobre las reglas de la gramática:**

| ocurrencia | aportación |
|---|---|
| *(paso 0)* | `FOLLOW(S) ⊇ {$}` |
| `S → A B` — `A` seguido por `B` (no anulable) | **Regla 1**: `FOLLOW(A) ⊇ FIRST(B) − {ε} = {c, d}` |
| `S → A B` — `B` al final | **Regla 2**: `FOLLOW(B) ⊇ FOLLOW(S) = {$}` |
| `A → a A b` — `A` seguido por `b` | **Regla 1**: `FOLLOW(A) ⊇ FIRST(b) = {b}` |
| `B → c B` — `B` al final | **Regla 2**: `FOLLOW(B) ⊇ FOLLOW(B)` (no aporta nada nuevo) |

**Resultado (punto fijo):**

| no terminal | `FOLLOW` |
|---|---|
| `S` | `{ $ }` |
| `A` | `{ b, c, d }` |
| `B` | `{ $ }` |

### Paso 3. Construcción de la TASP

**Reglas de construcción (Tema 3.2):**

- **R1** Para cada producción `A → α` con `α ≠ ε`:
  `∀ a ∈ FIRST(α) − {ε}:  TASP[A, a] ← A → α`.
- **R2** Para cada producción `A → α` con `α ⇒* ε`:
  `∀ a ∈ FOLLOW(A):  TASP[A, a] ← A → α`.

Aplicamos regla a regla:

- **(1) `S → AB`** ·  `FIRST(AB) = {a, c, d}`, ninguno ε. Por R1: `TASP[S,a] = TASP[S,c] = TASP[S,d] = S→AB`.
- **(2) `A → aAb`** ·  `FIRST(aAb) = {a}`. Por R1: `TASP[A,a] = A→aAb`.
- **(3) `A → ε`** ·  es anulable. Por R2, con `FOLLOW(A) = {b,c,d}`: `TASP[A,b] = TASP[A,c] = TASP[A,d] = A→ε`.
- **(4) `B → cB`** ·  `FIRST(cB) = {c}`. Por R1: `TASP[B,c] = B→cB`.
- **(5) `B → d`** ·  `FIRST(d) = {d}`. Por R1: `TASP[B,d] = B→d`.

**Tabla TASP resultante:**

|     |  **a**  |  **b**  |  **c**  |  **d**  | **$** |
|-----|---------|---------|---------|---------|-------|
| **S** | `S→AB`  |         | `S→AB`  | `S→AB`  |       |
| **A** | `A→aAb` | `A→ε`   | `A→ε`   | `A→ε`   |       |
| **B** |         |         | `B→cB`  | `B→d`   |       |

(Las celdas en blanco representan errores del analizador — entrada no válida.)

### Paso 4. ¿Es LL(1)?

**Criterio operacional.** *Una gramática es LL(1) si y sólo si su TASP no tiene colisiones.*

**Criterio formal.** Para todo par de producciones distintas `A → α` y `A → β`:

1. `FIRST(α) ∩ FIRST(β) = ∅`.
2. Si alguna de ellas es anulable, `FIRST(no-anul) ∩ FOLLOW(A) = ∅`.

**Verificación en nuestra tabla:** inspeccionando cada celda, ninguna contiene más de una producción. Equivalentemente:

- **Para `S`:** sólo hay una producción, no hay nada que comprobar.
- **Para `A`:** `A → aAb` y `A → ε`.
  - `FIRST(aAb) ∩ FIRST(ε) = {a} ∩ ({ε} − {ε}) = ∅`. ✓
  - Como `A → ε` es anulable: `FIRST(aAb) ∩ FOLLOW(A) = {a} ∩ {b,c,d} = ∅`. ✓
- **Para `B`:** `B → cB` y `B → d`.
  - `FIRST(cB) ∩ FIRST(d) = {c} ∩ {d} = ∅`. ✓
  - Ninguna es anulable, no hace falta el chequeo con `FOLLOW`.

> **Conclusión.** La gramática **es LL(1)**.

---

## Solución del Problema 2

### Paso 0. Recordatorio del procedimiento

Para decidir si la gramática es LR(0) / SLR(1) *sin* construir la tabla de análisis completa basta con:

1. Construir la **colección canónica de ítems LR(0)** (conjuntos `I_k`), usando las operaciones `cerr` e `ir_a`.
2. Examinar **cada** conjunto `I_k` buscando conflictos:
   - **Desplazamiento-Reducción (SR):** algún `[A → α ·]` convive con algún `[B → β · a γ]` con `a` terminal.
   - **Reducción-Reducción (RR):** dos ítems `[A → α ·]` y `[B → β ·]` distintos en el mismo conjunto.
3. Si no hay conflictos ⇒ **es LR(0)**. Si los hay ⇒ **no es LR(0)**; entonces se intenta resolverlos con los conjuntos SIGUIENTES (criterio SLR(1)).

### Paso 1. Gramática aumentada y numeración

| nº | producción |
|---|---|
| (0) | `S' → S` |
| (1) | `S → A` |
| (2) | `S → A b` |
| (3) | `A → a A` |
| (4) | `A → a` |

### Paso 2. Colección canónica de ítems LR(0)

Recordatorio de las dos operaciones fundamentales:

- **`cerr(I)`** · para cada `[A → α · B β] ∈ cerr(I)` y cada producción `B → γ`, añadir `[B → · γ]`. Repetir hasta estabilizar.
- **`ir_a(I, X)`** · `cerr( { [A → α X · β]  /  [A → α · X β] ∈ I } )`.

Comenzamos por el estado inicial `I₀ = cerr({[S' → · S]})`.

#### Estado I₀

$$
I_0 = \mathrm{cerr}\{[S' \to \cdot\, S]\}
$$

- `[S' → · S]` ⇒ expandir `S`: añadir `[S → · A]`, `[S → · A b]`.
- `[S → · A]` y `[S → · A b]` ⇒ expandir `A`: añadir `[A → · a A]`, `[A → · a]`.

$$
I_0 = \bigl\{\,[S' \to \cdot S],\ [S \to \cdot A],\ [S \to \cdot A\,b],\ [A \to \cdot a\,A],\ [A \to \cdot a]\,\bigr\}
$$

Transiciones desde `I₀`:

- `ir_a(I₀, S) = I₁ = { [S' → S ·] }` · (cerradura trivial).
- `ir_a(I₀, A) = I₂ = { [S → A ·],  [S → A · b] }`.
- `ir_a(I₀, a) = I₃ = cerr({ [A → a · A],  [A → a ·] })`
  - `[A → a · A]` ⇒ expandir `A`: `[A → · a A]`, `[A → · a]`.
  - $I_3 = \{\,[A \to a\cdot A],\ [A \to a\cdot],\ [A \to \cdot a A],\ [A \to \cdot a]\,\}$.

#### Estado I₁

$I_1 = \{\,[S' \to S\cdot]\,\}$. No tiene transiciones salientes; es el estado de **aceptación** (cuando lleguemos a él con lookahead `$`).

#### Estado I₂

$I_2 = \{\,[S \to A\cdot],\ [S \to A\cdot b]\,\}$.

Transiciones:
- `ir_a(I₂, b) = I₄ = { [S → A b ·] }`.

#### Estado I₃

$I_3 = \{\,[A \to a\cdot A],\ [A \to a\cdot],\ [A \to \cdot a A],\ [A \to \cdot a]\,\}$.

Transiciones:
- `ir_a(I₃, A) = I₅ = { [A → a A ·] }`.
- `ir_a(I₃, a) = cerr({[A → a · A], [A → a ·]}) = I₃` · (**autolazo**, mismo conjunto).

#### Estados I₄ e I₅

$I_4 = \{\,[S \to A\,b\cdot]\,\}$ · sólo contiene un ítem de reducción.
$I_5 = \{\,[A \to a\,A\cdot]\,\}$ · sólo contiene un ítem de reducción.

#### Resumen del autómata característico

| estado | ítems | transiciones |
|---|---|---|
| `I₀` | `S'→·S, S→·A, S→·Ab, A→·aA, A→·a` | `S→I₁, A→I₂, a→I₃` |
| `I₁` | `S'→S·` | — (aceptación en `$`) |
| `I₂` | `S→A·, S→A·b` | `b→I₄` |
| `I₃` | `A→a·A, A→a·, A→·aA, A→·a` | `A→I₅, a→I₃` |
| `I₄` | `S→Ab·` | — |
| `I₅` | `A→aA·` | — |

La colección canónica tiene **6 estados**.

### Paso 3. ¿Es LR(0)?

Recorremos los estados buscando conflictos.

- **`I₀`** · todos los ítems tienen el punto delante de un símbolo no terminal o terminal ⇒ son de **desplazamiento / goto**, ninguno de reducción. **Sin conflictos.**
- **`I₁`** · único ítem `[S' → S ·]`: es el ítem de **aceptación**, no cuenta como reducción contra nada. **Sin conflictos.**
- **`I₂`** · conviven:
  - `[S → A ·]` · **ítem de reducción** (usaría la producción (1)).
  - `[S → A · b]` · ítem de **desplazamiento** sobre `b`.
  ⇒ **Conflicto 1: desplazamiento-reducción (SR) en `I₂` sobre el terminal `b`.**
- **`I₃`** · conviven:
  - `[A → a ·]` · **ítem de reducción** (producción (4)).
  - `[A → · a A]`, `[A → · a]` · ítems de **desplazamiento** sobre `a`. (Además `[A → a · A]` es un goto sobre `A`, no entra en el conflicto.)
  ⇒ **Conflicto 2: desplazamiento-reducción (SR) en `I₃` sobre el terminal `a`.**
- **`I₄`, `I₅`** · un único ítem de reducción cada uno. **Sin conflictos.**

Hemos encontrado dos conflictos SR en la colección LR(0).

> **Conclusión del apartado (a).** La gramática **NO es LR(0)**.

### Paso 4. ¿Es SLR(1)? — resolución de los conflictos

**Criterio SLR(1).** Un conflicto SR (reduce `A → α` vs shift sobre `X`) se resuelve si `X ∉ FOLLOW(A)`. Un conflicto RR (reduce `A → α` vs reduce `B → β`) se resuelve si `FOLLOW(A) ∩ FOLLOW(B) = ∅`. Si todos los conflictos LR(0) se resuelven así, la gramática **es SLR(1)**.

**Cálculo de SIGUIENTES:**

- Paso 0: `FOLLOW(S) ⊇ {$}`.
- Regla 1 (algo a la derecha de un no terminal):
  - `S → A b` ⇒ `FOLLOW(A) ⊇ FIRST(b) = {b}`.
- Regla 2 (no terminal al final, o seguido de algo anulable):
  - `S → A` ⇒ `FOLLOW(A) ⊇ FOLLOW(S) = {$}`.
  - `A → a A` ⇒ `FOLLOW(A) ⊇ FOLLOW(A)` (no aporta).

Punto fijo:

| no terminal | `FOLLOW` |
|---|---|
| `S` | `{ $ }` |
| `A` | `{ $, b }` |

**Evaluación del Conflicto 1 (en `I₂`).**

- Ítem de reducción: `[S → A ·]`, producción (1), reduce a `S`.
- La reducción solamente se realizará para lookaheads en `FOLLOW(S) = { $ }`.
- El desplazamiento pendiente es sobre el terminal `b`.
- ¿Colisión? `{ $ } ∩ { b } = ∅`. ✓ **Resuelto.**

**Evaluación del Conflicto 2 (en `I₃`).**

- Ítem de reducción: `[A → a ·]`, producción (4), reduce a `A`.
- La reducción solamente se realizará para lookaheads en `FOLLOW(A) = { $, b }`.
- El desplazamiento pendiente es sobre el terminal `a`.
- ¿Colisión? `{ $, b } ∩ { a } = ∅`. ✓ **Resuelto.**

Ambos conflictos LR(0) desaparecen al restringir las casillas de reducción a `FOLLOW` del no terminal correspondiente.

> **Conclusión del apartado (b).** La gramática **SÍ es SLR(1)**.

---

## Apéndice teórico

Esta sección resume, con la notación exacta del Tema 3, los conceptos empleados en las soluciones anteriores.

### A. CABECERAS (FIRST)

`FIRST(α) = { a ∈ Σ_T  /  α ⇒* a β } ∪ { ε (si α ⇒* ε) }`.

Reglas de cálculo:

1. `FIRST(a) = {a}` para todo terminal `a`.
2. `FIRST(A) = ⋃_{A→α} FIRST(α)`.
3. Concatenación: `FIRST(X₁X₂…X_p)`:
   - Añadir `FIRST(X₁) − {ε}`.
   - Si `ε ∈ FIRST(X₁)`, añadir además `FIRST(X₂) − {ε}`; y así sucesivamente.
   - Si **todos** los `X_i` son anulables, añadir `ε`.

### B. SIGUIENTES (FOLLOW)

`FOLLOW(A) = { a ∈ Σ_T  /  S ⇒* α A a β } ∪ { $ si A puede terminar alguna forma sentencial }`.

Algoritmo:

0. `$ ∈ FOLLOW(S)`.
1. Para cada regla `B → α A β` con `β ≠ ε`: añadir `FIRST(β) − {ε}` a `FOLLOW(A)`.
2. Para cada regla `B → α A` o `B → α A β` con `β ⇒* ε`: añadir `FOLLOW(B)` a `FOLLOW(A)`.

Iterar hasta punto fijo.

### C. Construcción de la TASP

Filas: no terminales. Columnas: terminales `∪ {$}`. Para cada `A → α`:

- `α ≠ ε` ⇒ para cada `a ∈ FIRST(α) − {ε}`: `TASP[A, a] ← A → α`.
- `α ⇒* ε` ⇒ para cada `a ∈ FOLLOW(A)`: `TASP[A, a] ← A → α`.

Si alguna celda recibe más de una producción, hay una **colisión**: la gramática no es LL(1).

### D. Condición LL(1)

Una gramática es LL(1) si y sólo si para todo par de producciones distintas `A → α`, `A → β`:

- `FIRST(α) ∩ FIRST(β) = ∅`.
- Si `β ⇒* ε`, `FIRST(α) ∩ FOLLOW(A) = ∅`.

Equivalentemente: la TASP no tiene colisiones.

Las tres causas más frecuentes de no-LL(1):

1. Gramática ambigua.
2. Recursividad a la izquierda (directa o indirecta).
3. Falta de factorización por la izquierda.

### E. Ítems LR(0), cerradura e ir_a

- **Ítem LR(0):** `[A → α · β]`. El punto marca lo ya reconocido de la parte derecha.
- **Gramática aumentada:** se añade `S' → S` como producción (0).
- **`cerr(I)`**: para cada `[A → α · B β] ∈ cerr(I)` y cada producción `B → γ`, añadir `[B → · γ]`. Iterar hasta estabilizar.
- **`ir_a(I, X)`**: `cerr( { [A → α X · β]  /  [A → α · X β] ∈ I } )`.

### F. Colección canónica y conflictos

Se parte de `I₀ = cerr({[S' → · S]})` y se aplica `ir_a` sobre cada símbolo de la gramática hasta estabilizar. El conjunto resultante de estados es la **colección canónica**.

En un estado `I_k` puede haber:

- **Conflicto SR (desplazamiento-reducción):** coexisten un ítem `[B → β ·]` y un ítem `[A → α · a γ]` con `a` terminal.
- **Conflicto RR (reducción-reducción):** coexisten dos ítems distintos de la forma `[A → α ·]` y `[B → β ·]`.

### G. Criterios LR(0) y SLR(1)

- **LR(0):** la gramática es LR(0) ⇔ **ningún** `I_k` tiene conflictos SR ni RR.
- **SLR(1):** si hay conflictos, se intenta resolverlos con `FOLLOW`:
  - Conflicto SR `reduce A→α` vs `shift a`: se resuelve si `a ∉ FOLLOW(A)`.
  - Conflicto RR `reduce A→α` vs `reduce B→β`: se resuelve si `FOLLOW(A) ∩ FOLLOW(B) = ∅`.

  Si **todos** los conflictos LR(0) se resuelven de este modo, la gramática es SLR(1).

Las acciones de la tabla, una vez verificada la condición SLR(1), se anotan con:

- `s_j` · desplazar al estado `j`.
- `r_k` · reducir por la producción `k`.
- `√` (o `acc`) · aceptar (únicamente en `ACTION[i, $]` cuando `[S' → S ·] ∈ I_i`).
- Celda vacía · error.
