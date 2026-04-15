# Guía comentada — Ejercicios para practicar (Tema 3, Análisis Sintáctico)

**Asignatura:** Lenguajes de Programación — 3º Grado en Ingeniería Informática (UVa)
**Preparación para:** Cuestionario 2 (30 min, 2 problemas)
**Fuentes:** `Ejercicios para  practicar.pdf` y `Cuestionario 2.pdf` (11 abr 2025)

> **Notación del curso que se usa a lo largo de la guía**
> - `CABECERAS(α)` — símbolos terminales que pueden aparecer al comienzo de alguna cadena derivada de α (equiv. FIRST).
> - `SIGUIENTES(A)` — terminales que pueden aparecer inmediatamente a la derecha de A en alguna forma sentencial (equiv. FOLLOW). `$` es el marcador de fin de entrada.
> - `TASP` — Tabla de Análisis Sintáctico Predictivo (LL(1)).
> - `cerr(I)` — cierre (closure) de un conjunto de ítems.
> - `ir_a(I, X)` — transición (goto) desde el conjunto I por el símbolo X.
> - Ítems: `[A → α · β]` (LR(0)) / `[A → α · β, a]` (LR(1)).
> - Acciones en la tabla LR: `s_j` (desplazar e ir al estado j), `r_k` (reducir por la producción k), `√` (aceptar).
> - Se usa S' como símbolo inicial aumentado cuando hace falta.

---

## ADVERTENCIA IMPORTANTE sobre el PDF "Ejercicios para practicar"

El propio encabezado del PDF dice **"Tema 1. Análisis Léxico y Sintáctico"**. Eso es un lapsus del documento: la asignatura trata el análisis léxico en el Tema 2 y el sintáctico en el Tema 3. Para tu **Cuestionario 2**, que es sobre **Tema 3 — análisis sintáctico**, sólo son directamente relevantes los ejercicios que hablan de gramáticas, CABECERAS/SIGUIENTES, TASP, LL(1), LR(0), SLR(1), LR(1).

Los ejercicios del PDF que son puramente de **análisis léxico** (AFN/AFD, minimización, expresiones regulares) corresponden al Tema 2 y los marco como "fuera del alcance del Cuestionario 2" — los resuelvo igualmente, pero de forma más breve y sin desviar tiempo de estudio de lo importante.

---

# PARTE A — Ejercicios del PDF "Ejercicios para practicar"

Hay 10 ejercicios en el PDF. Los numero por orden de aparición.

---

## Ejercicio 1 — Reconocedor Finito Determinista mínimo (léxico, Tema 2)

**Enunciado literal.**
*Elabore razonadamente un Reconocedor Finito Determinista en forma mínima para el lenguaje (cadenas que empiezan y acaban por el mismo símbolo sobre el alfabeto {a, b}).*

**Clasificación.** Tema 2 — análisis léxico. **No entra en el Cuestionario 2**, pero lo resuelvo porque te ayuda a recordar la diferencia entre "reconocer" y "analizar".

**Estrategia.**
1. Describir el lenguaje: L = { w ∈ {a,b}* : w = ε **no** cuenta; el primer símbolo coincide con el último }. Una cadena de longitud 1 sirve (empieza y acaba por sí misma).
2. Pensar en estados según "con qué letra empezó" y "con qué letra acaba ahora mismo".
3. Construir directamente el AFD y comprobar que es mínimo (ningún par de estados indistinguibles).

**Resolución.**

Estados:
- `q0` inicial, no acepta (aún no ha leído nada).
- `qa_a` empezó por `a`, último símbolo `a` → **final**.
- `qa_b` empezó por `a`, último símbolo `b` → no final.
- `qb_b` empezó por `b`, último símbolo `b` → **final**.
- `qb_a` empezó por `b`, último símbolo `a` → no final.

Transiciones:
```
       a        b
q0    qa_a     qb_b
qa_a  qa_a     qa_b
qa_b  qa_a     qa_b
qb_a  qb_a     qb_b
qb_b  qb_a     qb_b
```

Son 5 estados. Es mínimo porque:
- q0 se distingue de todos (de él salen cadenas aceptadas de longitud 1, por ejemplo `a`).
- {qa_a, qb_b} finales vs {qa_b, qb_a} no finales ⇒ particiones distintas.
- qa_a ≠ qb_b porque al leer `a` desde qa_a seguimos en final, pero desde qb_b caemos en qb_a (no final).
- Análogamente qa_b ≠ qb_a.

**Resultado y aprendizaje.** Cinco estados es el mínimo: hay que recordar "con qué letra empezó" (2 ramas) más el estado inicial.

**Variantes.** (i) Empieza y acaba por símbolo **distinto**; (ii) Alfabeto ternario {a,b,c}; (iii) Que el primer y el tercer símbolo coincidan.

---

## Ejercicio 2 — AFN a AFD (léxico, Tema 2)

**Enunciado literal.**
*Dado el reconocedor finito*

|        | a | b | ε |
|:------:|:-:|:-:|:-:|
| →1     | 2 |   | 3 |
| 2      | 2 |   | 3 |
| (3)    |   | 3 |   |

*1. Enumere todas las cadenas de longitud menor 3, especificando si son aceptadas o no.*
*2. Obtenga un reconocedor finito determinista equivalente.*

**Clasificación.** Tema 2. Fuera del Cuestionario 2 pero útil para soltura.

**Estrategia.** Cálculo de cierres-ε, subconjuntos, marcar finales.

**Resolución.**
- cerr(1) = {1, 3}; cerr(2) = {2, 3}; cerr(3) = {3}.
- Cadenas de longitud <3 (0, 1, 2):
  - ε: arrancamos en cerr(1)={1,3}, contiene el final 3 ⇒ **aceptada**.
  - `a`: desde {1,3} por a ⇒ {2} ∪ cerr = {2,3} ⇒ **aceptada**.
  - `b`: desde {1,3} por b ⇒ {3} ⇒ **aceptada**.
  - `aa`: {2,3} →a {2,3} ⇒ **aceptada**.
  - `ab`: {2,3} →b {3} ⇒ **aceptada**.
  - `ba`: {3} →a ∅ ⇒ **no aceptada** (y además bloqueada).
  - `bb`: {3} →b {3} ⇒ **aceptada**.

AFD equivalente (con estados A={1,3}, B={2,3}, C={3}):
```
         a    b
→A(F)    B    C
 B(F)    B    C
 C(F)          C
```
Todos son finales porque contienen el 3.

**Resultado.** El lenguaje es `(a* b*)` — cero o más a seguidas de cero o más b.

**Variantes.** Cambiar el estado final, añadir transiciones ε adicionales, pedir minimización tras subconjuntos.

---

## Ejercicio 3 — Gramática S → PQ, P → aPb | ε, Q → bQa | ε ★ (Tema 3, clave)

**Enunciado literal.**
*Considere la gramática   S → PQ    P → aPb | ε    Q → bQa | ε*
*1. Muestre árboles de derivación para las sentencias ab, ba y aabbba.*
*2. Escriba la secuencia de derivación más a la izquierda de la última cadena del apartado anterior.*
*3. Describa el lenguaje generado, de forma algebraica, o en castellano, con una frase que lo describa precisa e inequívocamente.*
*4. Construya los conjuntos FIRST y FOLLOW de cada auxiliar de la gramática.*
*5. Construya la tabla de análisis predictivo. Justifique si la gramática es LL(1).*

**Clasificación.** **Tema 3, muy relevante.** FIRST/FOLLOW, TASP, LL(1).

**Estrategia.**
1. Árboles por aplicación directa de las reglas.
2. Lenguaje: observar que P genera `a^n b^n` y Q genera `b^m a^m`. S genera la concatenación.
3. CABECERAS (FIRST) de abajo hacia arriba; SIGUIENTES con las reglas estándar.
4. TASP: para cada producción A → α, en fila A meter la producción en columnas CABECERAS(α); si α ⇒* ε, meter también en columnas SIGUIENTES(A).
5. LL(1) ⇔ no hay dos producciones en la misma celda.

**Resolución.**

**(1) Árboles:**
- `ab` = S → P Q → (aPb) Q → (a ε b) Q → ab · ε = ab. Árbol: S con hijos P(a, P(ε), b) y Q(ε).
- `ba` = S → P Q → ε · (bQa) → ε · (b ε a) = ba. Árbol: S con hijos P(ε) y Q(b, Q(ε), a).
- `aabbba` = P genera `aabb` (P → aPb → a(aPb)b → a(aεb)b = aabb) y Q genera `ba` (Q → bQa → b ε a = ba). Luego `aabb · ba = aabbba`. ✓

**(2) Derivación más a la izquierda de `aabbba`:**
```
S ⇒ PQ ⇒ aPbQ ⇒ aaPbbQ ⇒ aaεbbQ = aabbQ ⇒ aabbQa ... 
```
Mejor de forma sistemática (siempre el auxiliar más a la izquierda):
```
S
⇒ P Q
⇒ a P b Q       (P → aPb)
⇒ a a P b b Q   (P → aPb)
⇒ a a b b Q     (P → ε)
⇒ a a b b b Q a (Q → bQa)
⇒ a a b b b a   (Q → ε)
= aabbba
```

**(3) Lenguaje:** `L = { aⁿ bⁿ bᵐ aᵐ : n, m ≥ 0 }`. En castellano: *"cadenas formadas por un bloque de n aes seguidas de n bes, seguido de un bloque de m bes seguidas de m aes, con n y m independientes (posiblemente cero)"*.

**(4) CABECERAS y SIGUIENTES.**

CABECERAS:
- CABECERAS(P) = {a, ε} (porque P → aPb aporta `a`, y P → ε aporta ε).
- CABECERAS(Q) = {b, ε}.
- CABECERAS(S) = CABECERAS(PQ). Como P es anulable, añadimos CABECERAS(Q) sin ε, pero como Q también es anulable, añadimos ε. Resultado: **CABECERAS(S) = {a, b, ε}**.

SIGUIENTES (S es el símbolo inicial, por tanto `$` ∈ SIGUIENTES(S)):
- SIGUIENTES(S) = {$}.
- De S → PQ: tras P viene Q ⇒ SIGUIENTES(P) ⊇ CABECERAS(Q) \ {ε} = {b}. Como Q ⇒* ε, también SIGUIENTES(P) ⊇ SIGUIENTES(S) = {$}. De P → aPb: tras P viene `b` ⇒ SIGUIENTES(P) ⊇ {b}. Total **SIGUIENTES(P) = {b, $}**.
- De S → PQ: Q está al final ⇒ SIGUIENTES(Q) ⊇ SIGUIENTES(S) = {$}. De Q → bQa: tras Q viene `a` ⇒ SIGUIENTES(Q) ⊇ {a}. Total **SIGUIENTES(Q) = {a, $}**.

**(5) TASP.**

Terminales de la tabla: `a, b, $`. Producciones numeradas:
1. S → PQ
2. P → aPb
3. P → ε
4. Q → bQa
5. Q → ε

| | a | b | $ |
|:-:|:-:|:-:|:-:|
| **S** | S→PQ (por `a`∈CAB(PQ)) | S→PQ (por `b`∈CAB(PQ), porque P anulable) | S→PQ (por `$`∈SIG(S), P y Q anulables) |
| **P** | P→aPb | P→ε (porque `b`∈SIG(P)) | P→ε (porque `$`∈SIG(P)) |
| **Q** | Q→ε (porque `a`∈SIG(Q)) | Q→bQa | Q→ε (porque `$`∈SIG(Q)) |

En cada celda aparece **a lo sumo una** producción ⇒ **la gramática es LL(1)** ✓.

**Resultado y aprendizaje.** Patrón canónico "concatenación de dos lenguajes independientes tipo aⁿbⁿ". Enseña a usar la anulabilidad al propagar CABECERAS y a meter producciones por SIGUIENTES cuando α se anula.

**Variantes.** (i) Cambiar P → aPb por P → aPbb (ya no LL(1) salvo cuidado con SIG). (ii) Añadir S → ε. (iii) Dar una entrada y pedir la traza del analizador predictivo pila-cinta.

---

## Ejercicio 4 — AFN a AFD (léxico, Tema 2)

**Enunciado literal.**
*Dado el reconocedor finito*

|       | a   | b    | ε |
|:-----:|:---:|:----:|:-:|
| →1    | 2, 4 | 4   |   |
| 2     |     | 3, 4 | 3 |
| 3     | 4    |     |   |
| (4)   |     |     | 3 |

*1. Enumere todas las cadenas de longitud menor 3, especificando si son aceptadas o no.*
*2. Obtenga un reconocedor finito determinista equivalente.*

**Clasificación.** Tema 2. Fuera del Cuestionario 2.

**Estrategia.** Cierres-ε y subconjuntos. 4 es final; 4 tiene ε-transición a 3.

cerr(1)={1}; cerr(2)={2,3}; cerr(3)={3}; cerr(4)={4,3} ⇒ {3,4}.

Estados subconjuntos:
- A = cerr(1) = {1}.
- Desde A por `a`: cerr({2,4}) = {2,3,4} — **final**.
- Desde A por `b`: cerr({4}) = {3,4} — **final**.
- Llamemos B = {2,3,4}, C = {3,4}.
- B por `a`: desde 2 nada, desde 3 {4}, desde 4 nada ⇒ cerr({4}) = {3,4} = C. **final**.
- B por `b`: desde 2 {3,4}, desde 3 nada, desde 4 nada ⇒ cerr({3,4}) = {3,4} = C. **final**.
- C por `a`: desde 3 {4}, desde 4 nada ⇒ {3,4} = C. **final**.
- C por `b`: ∅ — muerto.

AFD:
```
      a    b
→A    B    C
 B(F) C    C
 C(F) C    ∅
```

Cadenas <3: ε (no, A no final); `a` (B, sí); `b` (C, sí); `aa` (C, sí); `ab` (C, sí); `ba` (C, sí); `bb` (∅, no).

**Variantes.** Ídem al Ejercicio 2.

---

## Ejercicio 5 — Gramática A → A − B | B, B → −B | n ★ (Tema 3, LR(1))

**Enunciado literal.**
*Considere la gramática A → A − B | B,   B → − B | n*
*1. Describa el lenguaje generado, de forma algebraica o en castellano, con una frase que lo describa precisa e inequívocamente.*
*2. Construya los conjuntos de ítems LR(1).*

**Clasificación.** **Tema 3.** Construcción de la colección canónica LR(1). Ejercicio **importante**, aunque el Cuestionario 2 de 2025 no pidió LR(1) sino LR(0)/SLR(1). El método es el mismo.

**Estrategia.**
1. Lenguaje: A encadena restas de "operandos", donde cada operando es un `n` precedido por cero o más signos menos (menos unarios).
2. Aumentar la gramática con A' → A.
3. Aplicar cerr y ir_a con ítems `[X → α·β, a]` y reglas: para `[X → α · Yβ, a]`, añadir `[Y → ·γ, b]` para todo `b ∈ CABECERAS(βa)`.

Primero necesitamos CABECERAS:
- CABECERAS(B) = {−, n}.
- CABECERAS(A) = CABECERAS(B) = {−, n}.

Producciones numeradas:
- (0) A' → A
- (1) A → A − B
- (2) A → B
- (3) B → − B
- (4) B → n

**Resolución — colección canónica LR(1).**

**I0 = cerr({[A' → ·A, $]})**
```
[A' → · A, $]
[A  → · A − B, $]         (por A' → ·A ·, lookahead $)
[A  → · B, $]              (ídem)
[A  → · A − B, −]          (por A → ·A−B, β=−B, CAB(−B $)={−})
[A  → · B, −]
[B  → · − B, $]            (por A → ·B, β=ε, lookahead $)
[B  → · n, $]
[B  → · − B, −]            (por A → ·B, después de A en A→A−B, lookahead −)
[B  → · n, −]
```
Simplifico combinando por lookaheads iguales:
```
I0:
[A' → ·A,   $]
[A  → ·A−B, $/−]
[A  → ·B,   $/−]
[B  → ·−B,  $/−]
[B  → ·n,   $/−]
```

**Transiciones desde I0:**
- por `A` → I1
- por `B` → I2
- por `−` → I3
- por `n` → I4

**I1 = ir_a(I0, A)**
```
[A' → A ·,   $]
[A  → A · −B, $/−]
```
(El punto avanza; como tras A en A→A·−B viene `−B`, no hay cierre nuevo.)

**I2 = ir_a(I0, B)**
```
[A → B ·, $/−]
```

**I3 = ir_a(I0, −)**  *(el `−` que proviene de B→·−B)*
```
[B → − · B, $/−]
[B → · − B, $/−]
[B → · n,   $/−]
```
Cierre: B se expande otra vez. Las nuevas transiciones llevan a nuevos estados.
- por `B` → I5
- por `−` → I3 (ciclo sobre sí mismo; mismos lookaheads, mismo estado)
- por `n` → I4 (misma observación)

**I4 = ir_a(I0, n)** *(el n que aparece directamente como primer símbolo de A)*
```
[B → n ·, $/−]
```

**I5 = ir_a(I3, B)**
```
[B → − B ·, $/−]
```

**Hasta aquí, desde I1 queda por explorar el `−` que separa operandos:**
**I6 = ir_a(I1, −)**
```
[A → A − · B, $/−]
[B → · − B,   $/−]
[B → · n,     $/−]
```
- por `B` → I7
- por `−` → I3  *(mismos ítems que generaría nuevo I3, mismo lookahead)*
- por `n` → I4

**I7 = ir_a(I6, B)**
```
[A → A − B ·, $/−]
```

**Colección canónica:** { I0, I1, I2, I3, I4, I5, I6, I7 } — **8 estados**.

**Resumen de transiciones (para comprobar que no falta nada):**
```
I0 --A--> I1     I0 --B--> I2     I0 -- - --> I3     I0 --n--> I4
I1 -- - --> I6
I3 --B--> I5     I3 -- - --> I3     I3 --n--> I4
I6 --B--> I7     I6 -- - --> I3     I6 --n--> I4
```
(El ciclo `I3 → I3` por `−` es correcto: al leer otro menos, el ítem `[B → −·B, $/−]` con cierre incluye exactamente los mismos ítems — los lookaheads no cambian.)

**Aceptación.** En I1 hay `[A' → A·, $]` ⇒ `√` con lookahead `$`.

**Resultado y aprendizaje.** Los "menos unarios" acumulados en B producen un bucle I3 → I3 por el propio `−`. Observa cómo la construcción LR(1) agrupa lookaheads `$/−` porque el contexto siempre es "se acabó la entrada" o "viene otro operando".

**Variantes.** Pedir LR(0) (quita lookaheads y sale la misma forma con 8 estados pero ítems puros), o pedir SLR(1) y discutir si las reducciones en I2, I4, I5, I7 tienen conflictos (no, tras estudio con SIG).

---

## Ejercicio 6 — Equivalencia de expresiones regulares (léxico, Tema 2)

**Enunciado literal.**
*¿Son las expresiones regulares a(a|ba)* y (aa*b)*aa* equivalentes? Justifique la respuesta.*

**Clasificación.** Tema 2. Fuera del Cuestionario 2.

**Resolución.** Ambas describen el mismo lenguaje: *"cadenas que empiezan y acaban por `a`, donde cada `b` va precedida de al menos una `a` y seguida de al menos una `a`"*, es decir `L = a(a + ba)* = (aa*b)*aa*`.

Comprobación rápida: la primera genera `a`, `aa`, `aba`, `abaa`, `aaba`, …; la segunda con 0 iteraciones externas da `aa*` que incluye `a, aa, aaa, ...`; con una iteración `(aa*b)aa*` da `ab·a*`, `aab·a*`, etc. Coinciden. **Sí, son equivalentes.**

Prueba más formal: construir AFN y minimizar los AFDs — deben ser isomorfos.

---

## Ejercicio 7 — Reconocedor finito para (a|b)*a|ε (léxico, Tema 2)

**Enunciado literal.**
*Construya un reconocedor finito para la expresión regular (a|b)*a|ε de forma razonada o mediante algún algoritmo, y obtenga un reconocedor finito determinista en forma mínima para esa expresión. (Justifique en cualquier caso que el obtenido es mínimo).*

**Clasificación.** Tema 2.

**Resolución (AFD mínimo).** L = ε ∪ (cadenas sobre {a,b} que acaban en `a`).
- `q0` inicial, **final** (por la ε).
- `qA` acaba de leer `a`, **final**.
- `qB` acaba de leer `b`, no final.

Transiciones: q0 -a→ qA, q0 -b→ qB, qA -a→ qA, qA -b→ qB, qB -a→ qA, qB -b→ qB. 3 estados.

Es mínimo: q0 y qA son distinguibles porque desde q0 con `b` vamos a qB (no final) y acabamos en un no-final aceptando sólo al recibir `a`, mientras que desde qA ya distinguimos por el camino vacío (ambos finales) — pero al leer `bb` desde q0 caemos en qB (no final); desde qA también caemos en qB (no final). Vaya, hay que afinar: *q0 y qA son indistinguibles por cualquier cadena no vacía*. Pero se distinguen por **ε** sólo si alguno fuera no final, y ambos son finales. Entonces **q0 y qA se pueden fusionar**, quedando 2 estados:
- `qF` (final) y `qB` (no final).
- qF -a→ qF, qF -b→ qB, qB -a→ qF, qB -b→ qB.

**AFD mínimo: 2 estados.** Distinguibles porque qF acepta ε y qB no.

**Variantes.** Sin el ε (ya no es final el inicial ⇒ 2 estados pero con marcado distinto). Con alfabeto ternario.

---

## Ejercicio 8 — AFN con ε a AFD (léxico, Tema 2)

**Enunciado literal.**
*Obtenga un reconocedor finito determinista equivalente a*

|     | a | b | c   | ε   |
|:---:|:-:|:-:|:---:|:---:|
| →1  |   | 2 | 3   | 2,3 |
| 2   | 1 | 3 | 1,2 |     |
| (3) |   |   |     |     |

**Clasificación.** Tema 2.

**Resolución (subconjuntos).** cerr(1)={1,2,3}; cerr(2)={2}; cerr(3)={3}.

A = cerr(1) = {1,2,3} — contiene 3 ⇒ **final**.
- A por `a`: desde 1 ∅, desde 2 {1} ⇒ cerr({1}) = {1,2,3} = A. **final**.
- A por `b`: desde 1 {2}, desde 2 {3}, desde 3 ∅ ⇒ {2,3} = B. **final**.
- A por `c`: desde 1 {3}, desde 2 {1,2}, desde 3 ∅ ⇒ cerr({1,2,3})={1,2,3}=A. **final**.

B = {2,3}.
- B por `a`: desde 2 {1} ⇒ cerr={1,2,3} = A. **final**.
- B por `b`: desde 2 {3}, desde 3 ∅ ⇒ {3} = C. **final**.
- B por `c`: desde 2 {1,2} ⇒ cerr={1,2,3} = A. **final**.

C = {3}.
- C por a/b/c: ∅.

```
      a   b   c
→A(F) A   B   A
 B(F) A   C   A
 C(F) ∅   ∅   ∅
```

---

## Ejercicio 9 — Gramática S→aSC|bC, C→BAcS|dB, A→aAb|ε, B→ε ★ (Tema 3, clave)

**Enunciado literal.**
*Construya la tabla de análisis sintáctico predictivo para la gramática siguiente,*
*S → aSC | bC*
*C → BAcS | dB*
*A → aAb | ε*
*B → ε*

**Clasificación.** **Tema 3, muy relevante.** TASP con auxiliares anulables encadenados (B anulable, A anulable). Pone a prueba el cálculo de CABECERAS cuando `B A c S` empieza por dos anulables.

**Estrategia.** CABECERAS de abajo (B, A) hacia arriba (C, S). SIGUIENTES propagando. Construir TASP.

**Resolución.**

**CABECERAS:**
- CABECERAS(B) = {ε}.
- CABECERAS(A) = {a, ε}.
- CABECERAS(C):
  - Rama `BAcS`: B anulable ⇒ añadir CAB(A) = {a, ε}. A también anulable ⇒ añadir CAB(c) = {c}. Ya no es anulable. Aporta {a, c}.
  - Rama `dB`: aporta {d}.
  - **CABECERAS(C) = {a, c, d}** (no ε).
- CABECERAS(S):
  - `aSC` ⇒ {a}.
  - `bC` ⇒ {b}.
  - **CABECERAS(S) = {a, b}**.

**SIGUIENTES.** S es inicial ⇒ $ ∈ SIG(S).
- S → aSC: tras S viene C ⇒ SIG(S) ⊇ CAB(C) \ {ε} = {a,c,d}. Como C **no** es anulable, no propaga más. **SIG(S) = {$, a, c, d}**.
- S → aSC: tras C (final) ⇒ SIG(C) ⊇ SIG(S) = {$, a, c, d}.
- C → BAcS: tras S al final ⇒ SIG(S) ⊇ SIG(C) — ya tenemos todo.
- **SIG(C) = {$, a, c, d}**.
- A: C → B A c S ⇒ tras A viene `c` ⇒ SIG(A) ⊇ {c}. A → aAb ⇒ tras A viene `b` ⇒ SIG(A) ⊇ {b}. **SIG(A) = {b, c}**.
- B: C → B A c S ⇒ tras B viene `A c S`, CAB(A) \ {ε} = {a}; A anulable ⇒ añade CAB(cS)={c}. No hay más anulables encadenados. SIG(B) ⊇ {a, c}. C → dB ⇒ tras B ⇒ SIG(B) ⊇ SIG(C) = {$, a, c, d}. **SIG(B) = {a, c, d, $}**.

**TASP.** Producciones:
1. S → aSC
2. S → bC
3. C → BAcS
4. C → dB
5. A → aAb
6. A → ε
7. B → ε

Terminales: a, b, c, d, $.

| | a | b | c | d | $ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **S** | S→aSC | S→bC |  |  |  |
| **C** | C→BAcS |  | C→BAcS | C→dB |  |
| **A** | A→aAb | A→ε (SIG) | A→ε (SIG) |  |  |
| **B** | B→ε (SIG) |  | B→ε (SIG) | B→ε (SIG) | B→ε (SIG) |

Ninguna celda tiene dos producciones ⇒ **LL(1)** ✓.

**Nota sobre B.** Para C → BAcS, en la columna `a` la entrada es C→BAcS (y efectivamente cuando arrancamos con esa producción, si viene `a`, expandiremos luego B→ε y A→aAb). En la fila **B**, como B siempre se anula, `B→ε` aparece en todas las columnas de SIG(B).

**Resultado y aprendizaje.** Lo delicado es propagar CABECERAS a través de dos auxiliares anulables consecutivos (B y A). Es exactamente el tipo de cosa que cae en el Cuestionario 2.

**Variantes.** Quitar B → ε (ya no anulable); añadir A → b y ver si sigue siendo LL(1); pedir trazar la entrada `bdε` o similar.

---

## Ejercicio 10 — Tuplas en Python, expresión regular y AFD (léxico, Tema 2)

**Enunciado literal.**
*Las "tuplas" en Python son esencialmente sucesiones de elementos separados por comas. Al menos debe haber una coma, que debe separar elementos o terminar la sucesión. La coma de terminación es imprescindible en las tuplas de un solo elemento. [...] Construya una expresión regular y un reconocedor finito determinista en forma mínima para la anterior descripción de tupla sobre un elemento e*

**Clasificación.** Tema 2 (descriptivo de expresiones regulares).

**Resolución corta.**

Alfabeto: { `e`, `,`, `(`, `)` }. Dos formas: con paréntesis o sin ellos. Con una sola coma obligada, y la coma debe separar elementos o terminar. Además existe la tupla vacía `()`.

**Expresión regular:** `() | e,(e,)* | e(,e)+,? | ( e,(e,)* ) | ( e(,e)+,? )`

Más compacto, separando "con o sin paréntesis" y el cuerpo interno C = `e,(e,)* | e,e(,e)*`:

`C = e,(e(,e)*)?,?` que incluye: `e,`, `e,e`, `e,e,`, `e,e,e`, `e,e,e,`, ...

Forma final: `( C ) | C | ()`  con `C = e,  | e,(e,?)(,e,?)*`.

**AFD (3 estados mínimo sin paréntesis, 5 con paréntesis).** Estados:
- q0 inicial.
- q1 tras leer `e`.
- q2 tras leer `,` después de un elemento — **final**.
- q3 tras leer `e` siendo éste no el primero — **final**.

Transiciones del cuerpo: q0 -e→ q1, q1 -,→ q2, q2 -e→ q3, q3 -,→ q2. Finales: q2, q3.

Se añaden dos estados para paréntesis abriendo/cerrando y uno para `()`.

---

## Ejercicio 11 — Gramática G₁ para subconjunto de DOT ★ (léxico + Tema 3)

**Enunciado literal.**
*La gramática siguiente genera un subconjunto del lenguaje de entrada para dot, que describe grafos a base de una lista (L) de caminos (C) entre nodos:*
*F → graph id { L }*
*L → L ; C | C*
*C → N | N E*
*N → id | longId*
*E → edge N E | edge N*

*a) Describa una expresión regular y un reconocedor finito determinista para los lexemas asociados al componente léxico longId. Suponga 4 símbolos en el alfabeto: " \ n (fin de línea) y a (resto).*
*a) Convierta la gramática en otra (G₂) adecuada para realizar un análisis sintáctico predictivo.*
*b) Calcule los conjuntos Primeros y Siguientes de los auxiliares y la Tabla de Análisis Sintáctico Predictivo para esta nueva gramática G₂*

**Clasificación.** Parte (a) léxica (Tema 2), partes (a') y (b) son **Tema 3 puro**: eliminar recursividad a la izquierda y factorizar por la izquierda, y después CABECERAS/SIGUIENTES/TASP. **Muy relevante**.

**Estrategia.**

1. **longId** = `"` seguido de 0 o más caracteres (donde `\` sólo aparece seguida de `"`), y `"` de cierre.
2. **G → G₂**: detectar recursividad izquierda en L → L;C | C y factorizar C → N | N E.
3. FIRST/FOLLOW y TASP sobre G₂.

**(a) longId — expresión regular y AFD.**

Alfabeto: `"`, `\`, `n` (fin de línea), `a` (cualquier otro).

Expresión: `" ( a | \" )* "`, donde `\"` es "barra invertida seguida de comilla". Importante: **ningún `n`** (fin de línea) dentro. Si se lee `\` sin que le siga `"`, la cadena no es un longId válido.

AFD mínimo (4 estados):
- q0 inicial. q0 -"→ q1. Resto: muerto.
- q1 cuerpo. q1 -a→ q1. q1 -"→ q2 (**final**). q1 -\→ q3. q1 -n→ muerto.
- q3 (tras barra invertida). q3 -"→ q1. Resto: muerto.
- q2 final. Cualquier símbolo ⇒ muerto.

**(a') Conversión G → G₂.**

Problemas de G:
- `L → L ; C | C` es **recursiva por la izquierda**.
- `C → N | N E` se puede **factorizar**.
- `E → edge N E | edge N` también se puede factorizar.

Eliminando recursividad izquierda en L: `L → C L'`, `L' → ; C L' | ε`.

Factorizando C: `C → N C'`, `C' → E | ε`.

Factorizando E: `E → edge N E'`, `E' → E | ε`.

**G₂:**
```
F  → graph id { L }
L  → C L'
L' → ; C L' | ε
C  → N C'
C' → E | ε
N  → id | longId
E  → edge N E'
E' → E | ε
```

**(b) CABECERAS y SIGUIENTES.**

Terminales: `graph, id, longId, {, }, ;, edge`, y `$`.

CABECERAS:
- CAB(N) = {id, longId}.
- CAB(E) = {edge}.
- CAB(E') = {edge, ε}.
- CAB(C') = CAB(E) ∪ {ε} = {edge, ε}.
- CAB(C) = CAB(N) = {id, longId}.
- CAB(L') = {; , ε}.
- CAB(L) = CAB(C) = {id, longId}.
- CAB(F) = {graph}.

SIGUIENTES:
- SIG(F) = {$}.
- SIG(L): F → graph id { L } ⇒ SIG(L) ⊇ {}}. **SIG(L) = { } }**.
- SIG(L'): L → C L' ⇒ SIG(L') ⊇ SIG(L) = {}}. L' → ;CL' ⇒ nada nuevo en esta producción porque tras L' al final sigue propagando. **SIG(L') = { } }**.
- SIG(C): L → C L' ⇒ SIG(C) ⊇ CAB(L') \ {ε} = {;}. L' anulable ⇒ SIG(C) ⊇ SIG(L) = {}}. L' → ; C L' ⇒ tras C viene L' ⇒ otra vez {;} ∪ {}}. **SIG(C) = {;, }}**.
- SIG(C'): C → N C' ⇒ SIG(C') ⊇ SIG(C) = {;, }}. **SIG(C') = {;, }}**.
- SIG(N): C → N C' ⇒ SIG(N) ⊇ CAB(C') \ {ε} = {edge}. C' anulable ⇒ SIG(N) ⊇ SIG(C) = {;, }}. E → edge N E' ⇒ SIG(N) ⊇ CAB(E') \ {ε} = {edge}. E' anulable ⇒ SIG(N) ⊇ SIG(E). **Hay que calcular SIG(E) antes.**
- SIG(E): C' → E ⇒ SIG(E) ⊇ SIG(C') = {;, }}. E' → E ⇒ SIG(E) ⊇ SIG(E'). Y SIG(E'): E → edge N E' ⇒ SIG(E') ⊇ SIG(E). Circular, se resuelve con SIG(E)=SIG(E')={;, }}.
- **SIG(E) = SIG(E') = {;, }}**.
- Volviendo: SIG(N) ⊇ {edge} ∪ {;, }} ∪ {edge} ∪ SIG(E)={;, }} ⇒ **SIG(N) = {edge, ;, }}**.

**TASP de G₂.** Producciones:
1. F → graph id { L }
2. L → C L'
3. L' → ; C L'
4. L' → ε
5. C → N C'
6. C' → E
7. C' → ε
8. N → id
9. N → longId
10. E → edge N E'
11. E' → E
12. E' → ε

| | graph | id | longId | { | } | ; | edge | $ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **F** | F→graph id {L} |  |  |  |  |  |  |  |
| **L** |  | L→CL' | L→CL' |  |  |  |  |  |
| **L'** |  |  |  |  | L'→ε | L'→;CL' |  |  |
| **C** |  | C→NC' | C→NC' |  |  |  |  |  |
| **C'** |  |  |  |  | C'→ε | C'→ε | C'→E |  |
| **N** |  | N→id | N→longId |  |  |  |  |  |
| **E** |  |  |  |  |  |  | E→edge N E' |  |
| **E'** |  |  |  |  | E'→ε | E'→ε | E'→E |  |

Todas las celdas con a lo sumo una producción ⇒ **G₂ es LL(1)** ✓.

**Resultado y aprendizaje.** Receta completa: (1) eliminar recursividad izquierda; (2) factorizar por la izquierda; (3) recalcular FIRST/FOLLOW; (4) TASP. Comprobar LL(1) ⇔ celdas unívocas.

**Variantes.** Cambiar E → edge N E | edge N por algo que no factorice trivialmente; pedir la traza de una entrada concreta.

---

# PARTE B — Cuestionario 2 (11 abril 2025) resuelto

**Formato del examen:** 30 minutos, 2 problemas en **hojas separadas**. Nombre en todas las hojas. 5 + 4 + 1 = 10 puntos.

---

## Problema 1 — TASP y LL(1) [5 ptos]

**Enunciado literal.**
*Diseñar la tabla TASP para la siguiente gramática y determinar si es LL(1):*
```
S → A
A → Bb | Cd
B → aB | ε
C → eC | ε
```

**Clasificación.** TASP, FIRST/FOLLOW, LL(1). Directo.

**Estrategia.** CABECERAS abajo-arriba (B, C, A, S), SIGUIENTES propagando, TASP.

**Resolución.**

**CABECERAS.**
- CAB(B) = {a, ε}.
- CAB(C) = {e, ε}.
- CAB(A):
  - Rama `Bb`: B anulable ⇒ añadir CAB(b) = {b}. Aporta {a, b}.
  - Rama `Cd`: C anulable ⇒ añadir CAB(d) = {d}. Aporta {e, d}.
  - **CAB(A) = {a, b, e, d}**. Ninguna rama aporta ε.
- CAB(S) = CAB(A) = {a, b, e, d}.

**SIGUIENTES.**
- SIG(S) = {$}.
- S → A ⇒ SIG(A) ⊇ SIG(S) = {$}. **SIG(A) = {$}**.
- A → B b ⇒ SIG(B) ⊇ {b}. **SIG(B) = {b}**.
- A → C d ⇒ SIG(C) ⊇ {d}. **SIG(C) = {d}**.

**TASP.** Producciones numeradas:
1. S → A
2. A → Bb
3. A → Cd
4. B → aB
5. B → ε
6. C → eC
7. C → ε

Terminales: a, b, d, e, $.

| | a | b | d | e | $ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **S** | S→A | S→A | S→A | S→A |  |
| **A** | A→Bb | A→Bb | A→Cd | A→Cd |  |
| **B** | B→aB | B→ε (por SIG(B)={b}) |  |  |  |
| **C** |  |  | C→ε (por SIG(C)={d}) | C→eC |  |

Detalle de por qué `A→Bb` cae en las columnas `a` y `b`:
- `a ∈ CAB(Bb)` porque `a ∈ CAB(B)`.
- `b ∈ CAB(Bb)` porque B es anulable y `b ∈ CAB(b)`.

Detalle de por qué `A→Cd` cae en `e` y `d`:
- `e ∈ CAB(Cd)` porque `e ∈ CAB(C)`.
- `d ∈ CAB(Cd)` porque C es anulable.

Ninguna celda tiene conflicto (dos producciones).

**¿Es LL(1)?** **Sí**. Todas las celdas tienen a lo sumo una producción. ✓

---

## Problema 2 — LR(0) y SLR(1) [4 + 1 ptos]

**Enunciado literal.**
*Dada la gramática:*
```
S → Aa | bAc | dc | bda
A → d
```
*Sin llegar a diseñar ninguna de las tablas necesarias para su análisis sintáctico:*
*a) [4 ptos] Determinar si la gramática es LR(0).*
*b) [1 pto] Determinar si la gramática es SLR(1), evaluando todos los conflictos que hayan podido aparecer en el apartado anterior.*

**Clasificación.** Construcción de la colección canónica **LR(0)**; detección de conflictos desplazar/reducir (s/r) y reducir/reducir (r/r); resolución con SLR(1) vía SIGUIENTES.

**Estrategia.**
1. Aumentar S' → S.
2. Numerar producciones.
3. Construir I0 y todas las ir_a hasta cerrar la colección.
4. Revisar en cada estado si hay conflictos.
5. Para cada conflicto, intersectar con SIG(A) para ver si SLR(1) los resuelve.

**Producciones numeradas.**
- (0) S' → S
- (1) S → A a
- (2) S → b A c
- (3) S → d c
- (4) S → b d a
- (5) A → d

**SIGUIENTES (los necesitaremos en la parte (b), los calculo ya).**
- SIG(S') = SIG(S) = {$}.
- Miramos dónde aparece A a la derecha:
  - S → A a ⇒ SIG(A) ⊇ {a}.
  - S → b A c ⇒ SIG(A) ⊇ {c}.
  - **SIG(A) = {a, c}**.

**Colección canónica LR(0).**

**I0 = cerr({[S' → ·S]})**
```
[S' → · S]
[S  → · A a]
[S  → · b A c]
[S  → · d c]
[S  → · b d a]
[A  → · d]      (por S → ·Aa)
```
Transiciones desde I0:
- `S` → I1
- `A` → I2
- `b` → I3
- `d` → I4

**I1 = ir_a(I0, S)** = `{[S' → S ·]}`
**Reducción:** `[S' → S·]` ⇒ ACEPTAR cuando lookahead = $.

**I2 = ir_a(I0, A)** = `{[S → A · a]}`
- por `a` → I5
Sin reducciones aún.

**I3 = ir_a(I0, b)** = cerr({[S → b · A c], [S → b · d a]})
Cierre: [S → b·Ac] expande A: `[A → ·d]`.
```
I3:
[S → b · A c]
[S → b · d a]
[A → · d]
```
- `A` → I6
- `d` → I7

**I4 = ir_a(I0, d)** = `{[S → d · c], [A → d ·]}`
```
I4:
[S → d · c]
[A → d ·]       ← REDUCIR por A → d
```
- por `c` → I8
**Estado con un ítem de reducción.**

**I5 = ir_a(I2, a)** = `{[S → A a ·]}`
**Reducción** por S → A a.

**I6 = ir_a(I3, A)** = `{[S → b A · c]}`
- por `c` → I9

**I7 = ir_a(I3, d)** = `{[S → b d · a], [A → d ·]}`
```
I7:
[S → b d · a]
[A → d ·]       ← REDUCIR por A → d
```
- por `a` → I10
**Estado con un ítem de reducción.**

**I8 = ir_a(I4, c)** = `{[S → d c ·]}` — **Reducción** por S → d c.

**I9 = ir_a(I6, c)** = `{[S → b A c ·]}` — **Reducción** por S → b A c.

**I10 = ir_a(I7, a)** = `{[S → b d a ·]}` — **Reducción** por S → b d a.

**Colección completa: I0, I1, …, I10 — 11 estados.**

### (a) ¿Es LR(0)?

Regla: en LR(0), **ningún estado puede contener un ítem de reducción [A→α·] junto con**: (i) otro ítem de reducción distinto (conflicto r/r), o (ii) un ítem con el punto delante de un terminal (conflicto s/r).

Reviso los estados que contienen ítems de reducción:

- **I1**: solo `[S' → S·]` ⇒ acepta con $. Sin conflicto.
- **I4**: contiene `[S → d · c]` (punto delante del terminal `c`, desplazaría) **y** `[A → d ·]` (reduciría por A → d). **Conflicto desplazar/reducir** entre desplazar `c` y reducir por A→d.
- **I5**: solo `[S → A a ·]`. OK.
- **I7**: contiene `[S → b d · a]` (desplazaría `a`) **y** `[A → d ·]` (reduciría). **Conflicto desplazar/reducir** entre desplazar `a` y reducir por A→d.
- **I8, I9, I10**: un único ítem de reducción cada uno. OK.

**Conclusión (a):** la gramática **NO es LR(0)** porque hay dos estados con conflictos desplazar/reducir: I4 (s/r entre `c` y A→d) e I7 (s/r entre `a` y A→d).

### (b) ¿Es SLR(1)?

Regla SLR(1) para un conflicto s/r en un estado con `[A → α·]` y `[B → β · a γ]`: el conflicto se resuelve si `a ∉ SIG(A)`.

- **Conflicto en I4:** desplazar `c` vs reducir A → d.
  SIG(A) = {a, c}. ¿Está `c` en SIG(A)? **Sí**. ⇒ **Conflicto s/r NO se resuelve**.

- **Conflicto en I7:** desplazar `a` vs reducir A → d.
  SIG(A) = {a, c}. ¿Está `a` en SIG(A)? **Sí**. ⇒ **Conflicto s/r NO se resuelve**.

**Conclusión (b):** la gramática **tampoco es SLR(1)**, porque SIG(A) contiene exactamente los dos terminales que provocan los conflictos desplazar/reducir (`a` y `c`). Ambos conflictos subsisten.

**Lección intuitiva:** cuando en `S → b d a` aparece `d` seguido de `a`, y en `S → b A c` el auxiliar A también sólo puede ser `d`, el analizador no puede decidir —viendo sólo `d` en la pila y el siguiente símbolo— si ha llegado el momento de reducir `d` a A o si debe esperar a leer el `a` que viene después. Y SIG(A) no ayuda a desempatar porque `a` y `c` son precisamente los contextos legítimos de A.

---

## Lecciones del Cuestionario 2 (interiorizar antes del examen)

1. **Velocidad en CABECERAS/SIGUIENTES.** Cuando hay varios auxiliares anulables encadenados (como `Bb`/`Cd` en el Problema 1), propaga anulabilidad con cuidado: un auxiliar anulable **no quita** la ε, solo **añade** lo siguiente.
2. **TASP compacta.** No dibujes columnas vacías innecesarias si te falta tiempo. Deja claro qué terminales consideras (incluido `$`) y rellena sólo lo que aporta.
3. **LL(1) = celdas únicas.** La conclusión se justifica simplemente observando que ninguna celda tiene dos producciones. Hazlo explícito en el folio.
4. **LR(0) se examina estado por estado.** Conflicto = ítem de reducción junto a ítem con punto delante de terminal, o dos ítems de reducción diferentes.
5. **SLR(1) resuelve s/r usando SIG.** Para un conflicto s/r en `[A→α·]` con desplazamiento por `a`, se resuelve **sólo si** `a ∉ SIG(A)`. Para r/r con `[A→α·]` y `[B→β·]`, se resuelve sólo si `SIG(A) ∩ SIG(B) = ∅`.
6. **Gramáticas pequeñas, colección grande.** Cinco producciones pueden dar >10 estados LR(0). No te asustes.
7. **Los ítems kernel (no iniciales) nunca llevan el punto delante del símbolo inicial de una producción.** Distingue kernel y cierre al dibujar.
8. **Símbolos que reducen a auxiliares "anulables" o muy cortos (p.ej. A → d, B → ε) son fuente crónica de conflictos.** Búscalos de entrada.

---

# PARTE C — Plan de batalla de 30 minutos

**Objetivo:** terminar los 2 problemas con la última revisión incluida, sin agobios.

### Antes de empezar (1 minuto)
- Escribe **nombre, apellidos y DNI** en las dos hojas.
- Etiqueta cada hoja "Problema 1" y "Problema 2". Entrega siempre el encabezado aunque no resuelvas.

### Problema 1 — TASP + LL(1) (objetivo: 11 minutos)
- **min 1–3** Calcula CABECERAS de cada auxiliar de abajo arriba. Apunta la lista de terminales que usarás como columnas, incluyendo `$`.
- **min 3–5** Calcula SIGUIENTES. Parte de SIG(símbolo_inicial) = {$} y propaga.
- **min 5–9** Dibuja la TASP. Tip: rellena por **producciones**, no por celdas. Para cada A → α, recorre CAB(α); si α es anulable, añade también SIG(A). Escribe la producción con la flecha abreviada.
- **min 9–10** Revisa si alguna celda tiene dos producciones. Marca el veredicto **"es LL(1)"** o **"NO es LL(1) por conflicto en [fila, columna]"**.
- **min 10–11** Vuelve atrás 30 segundos y comprueba que (i) FIRST de cada A no contiene ε si dijiste que no era anulable, (ii) $ está en SIG del inicial, (iii) no te has saltado una anulabilidad en cadena.

### Problema 2 — LR(0) + SLR(1) (objetivo: 16 minutos)
- **min 0–1** Numera las producciones (incluye la de aumento S'→S).
- **min 1–2** Calcula SIGUIENTES **antes** de construir la colección. Te ahorrará volver.
- **min 2–12** Construye la colección canónica LR(0) estado por estado. Estrategia rápida:
  - No dibujes la "tabla LR" gigante; haz una **lista de estados** con sus ítems kernel, el cierre aparte con una marca `·` y las transiciones a la derecha.
  - Marca con un círculo los ítems de reducción `[A→α·]`.
  - Numera estados en orden BFS (I0, luego todos los hijos de I0, luego los hijos de esos, etc.) para no olvidar ninguno.
- **min 12–13** Revisa los estados marcados con círculo. Pregunta doble: (a) ¿hay **otro** ítem de reducción? (b) ¿hay un ítem con `·` delante de un **terminal**? Si alguna respuesta es sí ⇒ **conflicto**.
- **min 13–14** Lista todos los conflictos en un párrafo: "Estado I_k: conflicto s/r entre desplazar X y reducir A→α" o "r/r entre A→α y B→β".
- **min 14–16** Para cada conflicto, haz la intersección:
  - s/r con desplazar X y reducir A→α: intersecta `{X}` con SIG(A). Si vacío ⇒ resuelto; si no ⇒ sigue habiendo conflicto.
  - r/r con reducir A→α y reducir B→β: intersecta SIG(A) con SIG(B). Vacío ⇒ resuelto; no vacío ⇒ sigue.
- **min 16** Escribe las dos conclusiones finales: "NO es LR(0) por ..." y "(SÍ/NO) es SLR(1) porque ...".

### Últimos 2 minutos — comprobaciones
- Que los nombres de las producciones usadas en las reducciones coincidan con las numeradas.
- Que no te has dejado un estado sin explorar (cuenta ir_a's y compáralas con hijos visitados).
- Que la celda `[S', $]` en la TASP LR contiene `√` (la aceptación).

### Trucos de verificación relámpago

- **TASP en 10 segundos:** mira la diagonal y las columnas con más producciones. Si una columna llena de la misma fila tiene dos producciones distintas, falla LL(1).
- **Colección LR(0) en servilleta:** anota sólo los **kernels** de cada estado en una lista. El cierre se reconstruye mentalmente. Las transiciones, una flecha por hijo. Verás los conflictos sin necesidad de redibujar la tabla.
- **Intersección para SLR(1):** escribe SIG(A) al lado de cada A del enunciado antes de empezar. Cuando detectes un conflicto, la respuesta está a la vista.
- **Auxiliares con producciones cortas (A → d, A → ε) son "señal de alarma"**: si aparecen en una gramática pequeña, probablemente son el origen de los conflictos; búscalos primero.

---

_Fin de la guía. ¡Al examen con confianza!_
