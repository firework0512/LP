# Guía de Estudio — Tema 3. Sintaxis de los Lenguajes de Programación

> Lenguajes de Programación · 3º GII · UVa
> **Versión extendida** — explicación paso a paso desde cero, con diagramas.

Esta guía está pensada para leer **despacio**, sin saltarse nada. Cada símbolo extraño se explica la primera vez que aparece. Si en algún momento dices "*no entiendo esto*", vuelve atrás: todo lo posterior se apoya en lo anterior.

---

## 0. ¿De qué va todo esto? (analogía intuitiva)

Imagina que tienes una **caja de piezas LEGO** y un **manual de instrucciones** que dice, por ejemplo:

> Para montar un COCHE, junta un CHASIS con cuatro RUEDAS.
> Para montar un CHASIS, junta una PLATAFORMA con un ASIENTO.
> Para montar unas RUEDAS, junta cuatro piezas redondas negras.
> …

Ese manual es exactamente lo que en este tema llamamos una **gramática**. Las palabras en MAYÚSCULAS ("COCHE", "CHASIS"…) son **categorías** abstractas que hay que seguir expandiendo. Las piezas reales de plástico ("pieza redonda negra", "ladrillo rojo de 2×2") son los **símbolos terminales**: lo que de verdad acaba en tus manos.

Un **lenguaje de programación** funciona igual: tiene piezas reales (las palabras `if`, `while`, los números, los operadores `+`, `-`) y categorías abstractas ("sentencia", "expresión", "bloque"). La **gramática** del lenguaje es el manual que dice cómo se combinan.

Tres preguntas guía este tema:

1. **¿Qué es una gramática exactamente, y con qué notación la describimos?**  (secciones 2-4)
2. **Dada una gramática, ¿cómo se "construye" una cadena del lenguaje, y cómo lo visualizamos con un árbol?**  (secciones 5-7)
3. **¿Qué cosas malas pueden ocurrirle a una gramática (ambigüedad, recursión por la izquierda) que nos estropeen el análisis?**  (secciones 8-9)

Todo lo demás (léxico, tipos de parsers, errores) son **contexto** para entender por qué nos importa.

---

## 1. Mapa del tema

| §   | Contenido                                              |
|-----|---------------------------------------------------------|
|  2  | Qué hace el análisis sintáctico dentro de un compilador |
|  3  | Jerarquía de Chomsky (con diagrama)                     |
|  4  | Definición formal de gramática i.c. (con ejemplo)       |
|  5  | Derivaciones — los símbolos `⇒`, `⇒⁺`, `⇒*` explicados  |
|  6  | Forma sentencial, sentencia, lenguaje `L(G)`            |
|  7  | Árbol de derivación + derivaciones canónicas mi/md      |
|  8  | Ambigüedad (con las cinco construcciones peligrosas)    |
|  9  | Recursividad: directa/indirecta, izquierda/derecha      |
| 10  | Tipos de análisis sintáctico (LL vs LR vs universales)  |
| 11  | Tipos de errores y recuperación                         |
| 12  | Errores típicos y checklist final                       |

---

## 2. El compilador, en tres pasos

Un compilador traduce código fuente a código máquina. Lo hace en **tres fases de análisis** encadenadas:

```
     ┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
CÓDIGO → │  1. LÉXICO  │ →→→ │ 2. SINTÁCTICO  │ →→→ │ 3. SEMÁNTICO │ → CÓDIGO
FUENTE   │  (scanner)  │     │    (parser)    │     │              │   OBJETO
     └──────────────┘     └─────────────────┘     └──────────────┘
              ↓                      ↓                      ↓
     "tokens" (palabras)    "árbol sintáctico"      "¿tiene sentido?"
```

- **Léxico** agrupa los caracteres en **tokens** (palabras con etiqueta): `while` → `<palabra_reservada, "while">`, `42` → `<numero, 42>`, `x` → `<identificador, "x">`. Es lo que ya estudiaste en el Tema 2.
- **Sintáctico** (el tema que nos ocupa) recibe esa cadena de tokens y comprueba que están **estructurados** de forma válida según una gramática. Su salida es un **árbol de derivación** (también llamado árbol sintáctico).
- **Semántico** comprueba cosas como "¿esta variable está declarada?", "¿los tipos cuadran?".

### ¿Qué le entra y qué le sale al parser?

```
      Entrada                            Salida (caso correcto)
  ┌────────────────┐                    ┌─────────────┐
  │ <if, "if">     │                    │   Árbol de  │
  │ <id, "x">      │   ──────────────►  │  derivación │
  │ <op, ">">      │      Parser        │             │
  │ <num, 0>       │                    │   (= SÍ, es │
  │ <then, "then">│                     │  válido +   │
  │ ...            │                    │  su struct) │
  └────────────────┘                    └─────────────┘
                                            
                         Salida (caso incorrecto)
                       ┌────────────────────────────┐
                       │ Mensajes de error + punto  │
                       │ donde se detectó           │
                       └────────────────────────────┘
```

**Moraleja:** el parser **no** ejecuta nada, **no** calcula valores. Solo dice "sí encaja con la gramática" o "no encaja, hay error aquí".

---

## 3. Jerarquía de Chomsky (con diagrama)

Noam Chomsky clasificó las gramáticas en **cuatro tipos**, del más potente (acepta más lenguajes) al más limitado:

```
          ┌──────────────────────────────────────────────┐
          │  TIPO 0 — Sin restricciones (máquinas Turing) │
          │  ┌────────────────────────────────────────┐  │
          │  │  TIPO 1 — Dependientes del contexto     │  │
          │  │  ┌──────────────────────────────────┐  │  │
          │  │  │ TIPO 2 — Independientes (i.c.)    │  │  │  ← AQUÍ
          │  │  │ ┌────────────────────────────┐   │  │  │     ESTAMOS
          │  │  │ │ TIPO 3 — Regulares         │   │  │  │
          │  │  │ │  (expresiones regulares)   │   │  │  │
          │  │  │ └────────────────────────────┘   │  │  │
          │  │  └──────────────────────────────────┘  │  │
          │  └────────────────────────────────────────┘  │
          └──────────────────────────────────────────────┘
```

Cada tipo **contiene** al anterior. Todo lenguaje regular es i.c., pero no al revés.

| Tipo | Nombre | Reglas permitidas | Ejemplo de lenguaje |
|---|---|---|---|
| 0 | No restringida | `α → β` (cualquier cosa) | Todo lo computable |
| 1 | Dependiente del contexto | `αAβ → αγβ` (el contexto importa) | `{aⁿbⁿcⁿ / n ≥ 1}` |
| 2 | **Independiente del contexto (i.c.)** | `A → α` (un único no terminal a la izquierda) | `{aⁿbⁿ / n ≥ 0}` |
| 3 | Regular | `A → a` o `A → aB` | `{aⁿ / n ≥ 0}` |

### ¿Qué significa "independiente del contexto"?

Que **cualquier regla `A → α`** se puede aplicar sobre `A` da igual lo que haya alrededor. No hay reglas del tipo "transforma `A` en `α` **solamente si está precedido de un `b`**". Por eso se llaman "independientes del contexto": el contexto en que aparece `A` no afecta.

👉 **Para este examen, todas tus gramáticas serán de tipo 2 (i.c.).** La jerarquía solo la necesitas para situarlas.

---

## 4. Definición formal de gramática i.c. (leída muy despacio)

La definición del PDF dice:

> Una gramática independiente de contexto es una tupla `G = (Σ_T, Σ_A, P, S)`.

Eso es una letanía de símbolos. Vamos a desmontarla uno por uno.

### 4.1. El símbolo `Σ` (sigma)

`Σ` es simplemente una letra griega (sigma mayúscula) que los informáticos usan para decir "**alfabeto**", o sea, **un conjunto de símbolos**.

- `Σ_T` = alfabeto de **T**erminales. Son los símbolos "reales" que aparecen en las cadenas del lenguaje. En un lenguaje de programación, son los tokens: `if`, `+`, `42`, `;`, `(`, `)`, identificadores…
- `Σ_A` = alfabeto **A**uxiliar. Son los símbolos "abstractos" que se usan internamente para describir la gramática pero **nunca** aparecen en una cadena final. En nuestra analogía LEGO eran "COCHE", "CHASIS". En una gramática de verdad son cosas como `<sentencia>`, `<expresión>`, `E`, `T`, `F`.

👉 **Convenio del curso:** los terminales van en **minúscula** (`a`, `b`, `+`, `if`) y los auxiliares en **MAYÚSCULA** (`A`, `B`, `S`, `E`, `T`). Si te dan `S → aAb`, automáticamente sabes que `S` y `A` son auxiliares y `a` y `b` son terminales.

### 4.2. `P` — el conjunto de producciones (reglas)

`P` es simplemente el conjunto de **reglas** de la gramática. Cada regla tiene la forma:

```
A → α
```

donde:
- `A` es **un único** auxiliar (por eso es "independiente de contexto").
- `α` es una **cadena cualquiera** de terminales y/o auxiliares (puede estar vacía: la **cadena vacía** se escribe `ε`).

El símbolo `→` significa "**se puede reescribir como**".

👉 **Regla abreviada con `|`:** si un mismo auxiliar tiene varias producciones, se juntan con `|`:

```
E → E + T | T
```

es exactamente lo mismo que

```
E → E + T
E → T
```

La barra `|` se lee "**o**".

### 4.3. `S` — el axioma

`S` es **el auxiliar de arranque**, también llamado "símbolo inicial" o "axioma". Es el punto por donde empezamos a expandir. En la analogía del LEGO era "COCHE": el objetivo final.

### 4.4. Ejemplo concreto completo

Queremos una gramática para el lenguaje `{aⁿbⁿ / n ≥ 1}` (cadenas con `n` aes seguidas de `n` bes: `ab`, `aabb`, `aaabbb`…).

```
G = (Σ_T, Σ_A, P, S)

Σ_T = { a, b }
Σ_A = { S }
P   = { S → a S b
        S → a b }
S   = S       ← el auxiliar inicial
```

Traducido a palabras: "para construir una cadena, toma una `S` y expándela; una `S` puede ser un par `aSb` (que tiene una `S` por dentro, recursivamente) o simplemente `ab`".

**¿Genera `aabb`?** Vamos a verlo.

```
S                 ← partimos del axioma
⇒ a S b           ← aplicamos la regla S → aSb
⇒ a a b b         ← aplicamos la regla S → ab a esa S interna
```

Sí, la genera. El símbolo `⇒` lo explico en la próxima sección.

---

## 5. Derivaciones: los símbolos `⇒`, `⇒⁺` y `⇒*`

Aquí está una de las confusiones más frecuentes. Tres símbolos parecidísimos, con significados distintos.

### 5.1. `⇒` — "un paso de derivación"

Significa "**puede reescribirse, en un solo paso, aplicando una regla de la gramática**".

Si tienes una cadena `αAβ` (donde `A` es un auxiliar) y en la gramática existe la regla `A → γ`, entonces:

```
αAβ  ⇒  αγβ
```

Hemos **sustituido** `A` por `γ`, dejando intacto lo que había a su izquierda (`α`) y a su derecha (`β`).

**Ejemplo visual:**

```
  Cadena actual:    a   A   b
                        │
                        │  aplicamos A → cd
                        ▼
  Cadena nueva:     a  cd  b   →   acdb
```

Escrito con flechas del curso:
```
aAb ⇒ acdb   (usando A → cd)
```

### 5.2. `⇒⁺` — "**al menos un** paso"

Significa "**puede llegarse en uno o más pasos**". Formalmente:

```
α ⇒⁺ β   ⟺   existe cadena  α₀ ⇒ α₁ ⇒ α₂ ⇒ … ⇒ αₙ
             con  α₀ = α, αₙ = β, y  n ≥ 1
```

La clave es que **n ≥ 1**: tiene que haber al menos un paso. `α ⇒⁺ α` **solo es verdad** si existe un "viaje" que vuelve a la misma cadena tras pasar por otras.

### 5.3. `⇒*` — "**cero o más** pasos" (incluye no moverse)

Igual que `⇒⁺` pero admite `n = 0`, es decir **no hacer nada**:

```
α ⇒* β   ⟺   α = β   o   α ⇒⁺ β
```

Consecuencia útil: para **cualquier** cadena `α`, siempre se cumple `α ⇒* α` (reflexividad: estás a cero pasos de ti mismo).

### 5.4. Comparación visual

```
          ⇒             ⇒⁺                ⇒*
        (1 paso)     (1 o más)          (0 o más)
          ○           ○─→─○               ○   ← (n=0, vale)
                      ○─→─○─→─○           ○─→─○
                      ○─→─○─→─○─→─○       ○─→─○─→─○
                                          ...
```

### 5.5. Propiedades de `⇒*`

1. **Reflexiva:** `α ⇒* α` (el caso `n = 0`).
2. **Transitiva:** si `α ⇒* β` y `β ⇒* γ`, entonces `α ⇒* γ`. Natural: si puedes ir de `α` a `β` y de `β` a `γ`, puedes ir de `α` a `γ` encadenando.

### 5.6. Ejemplo completo

Con la gramática `S → aSb | ab`, derivemos `aaabbb`:

```
Paso 0:   S                   (punto de partida)
Paso 1:   S ⇒ aSb              (aplicamos S → aSb)
Paso 2:   aSb ⇒ aaSbb          (aplicamos S → aSb sobre la S interna)
Paso 3:   aaSbb ⇒ aaabbb       (aplicamos S → ab)
```

Podemos escribir la derivación completa en una línea:

```
S ⇒ aSb ⇒ aaSbb ⇒ aaabbb
```

Y usando los símbolos compuestos:

```
S ⇒⁺ aaabbb        ← "en uno o más pasos" (son 3)
S ⇒* aaabbb        ← "en cero o más pasos" (también cierto)
S ⇒* S             ← (reflexividad: n = 0)
S ⇒⁺ S             ← ¡FALSO! No hay forma de volver a S tras dar al menos un paso
```

Este último matiz es la trampa típica del examen.

---

## 6. Forma sentencial, sentencia, lenguaje

Ahora que tenemos las flechas, definimos los tres conceptos que se van a liar en tu cabeza si no tienes cuidado.

### 6.1. Forma sentencial

Una **forma sentencial** es **cualquier cadena a la que se pueda llegar desde `S`** aplicando reglas, **aunque todavía tenga auxiliares sin expandir**.

```
α es forma sentencial ⟺ S ⇒* α
```

### 6.2. Sentencia

Una **sentencia** es una forma sentencial **que solo contiene terminales** (ya no queda ningún auxiliar por expandir).

```
w es sentencia ⟺ S ⇒* w  y  w ∈ Σ_T*
```

El símbolo `Σ_T*` significa "cualquier cadena hecha únicamente con terminales, incluida la cadena vacía".

### 6.3. Lenguaje generado

El **lenguaje generado por `G`**, escrito `L(G)`, es el **conjunto** de todas las sentencias:

```
L(G) = { w ∈ Σ_T*  /  S ⇒* w }
```

Esto se lee "`L(G)` es el conjunto de todas las `w` formadas solo por terminales, tales que `S` se deriva a `w`".

### 6.4. Analogía visual

Con la gramática `S → aSb | ab`:

```
                  S
                  │
                  ▼
              a S b          ← forma sentencial (tiene S sin expandir)
                  │
                  ▼
            a a S b b        ← forma sentencial (aún tiene S)
                  │
                  ▼
            a a a b b b      ← SENTENCIA (solo terminales) → está en L(G)
```

- Las tres líneas son **formas sentenciales** (porque `S ⇒* <cualquiera de ellas>`).
- Solo la última es **sentencia**.
- `L(G) = { ab, aabb, aaabbb, aaaabbbb, … } = { aⁿbⁿ / n ≥ 1 }`.

👉 **Reglas mnemotécnicas:**
- Toda sentencia es forma sentencial, pero no al revés.
- `L(G)` es un **conjunto**, no una cadena individual. Nunca digas "la cadena `abba` es un lenguaje".

---

## 7. Árbol de derivación

El árbol de derivación es la **foto estructural** de cómo una sentencia se construye a partir del axioma. Es lo que realmente le interesa al compilador.

### 7.1. Reglas de construcción

Un árbol de derivación para `S ⇒* w` cumple:

1. La **raíz** (nodo más alto) está etiquetada con `S`.
2. Cada **nodo interno** está etiquetado con un auxiliar. Si sus hijos de izquierda a derecha son `X₁ X₂ … Xₙ`, entonces en la gramática debe existir la regla `A → X₁ X₂ … Xₙ`.
3. Las **hojas** (nodos sin hijos) están etiquetadas con terminales o con `ε`.
4. Leyendo las hojas de izquierda a derecha obtienes la sentencia `w`. Esto se llama la **frontera** o **resultado** del árbol.

### 7.2. Ejemplo completo

Gramática `S → aSb | ab`. Sentencia `aabb`.

**Derivación:**
```
S ⇒ aSb ⇒ aabb
```

**Árbol correspondiente:**

```
              S                 ← raíz
            / | \
           a  S  b               ← aplicamos S → aSb
              |
              ───               ← esa S se expande con S → ab
             / \
            a   b
```

Reformateado más limpio:

```
             S
           / | \
          a  S  b
             │
           ──┴──
           │   │
           a   b
```

**Frontera** (hojas de izquierda a derecha): `a a b b` = `aabb`. ✓

### 7.3. Derivaciones canónicas (mi / md)

Cuando una forma sentencial tiene **varios auxiliares**, hay **libertad** para elegir cuál expandir primero. Ejemplo con una gramática más interesante:

```
S → A B
A → a
B → b
```

Partiendo de `S`, tenemos:

**Opción 1 — expandir primero `A`:**
```
S ⇒ A B      (regla S → AB)
  ⇒ a B      (regla A → a, expandiendo el A de la izquierda)
  ⇒ a b      (regla B → b)
```

**Opción 2 — expandir primero `B`:**
```
S ⇒ A B      (regla S → AB)
  ⇒ A b      (regla B → b, expandiendo el B de la derecha)
  ⇒ a b      (regla A → a)
```

**Las dos derivaciones son distintas**, pero el **árbol es el mismo**:

```
        S
       / \
      A   B
      │   │
      a   b
```

Para evitar esta ambigüedad en las "derivaciones", se definen dos **derivaciones canónicas**:

- **Derivación más a la izquierda (mi = "most left")**: en cada paso se expande **siempre** el auxiliar que está **más a la izquierda**. Es la Opción 1.
- **Derivación más a la derecha (md = "most right")**: en cada paso se expande **siempre** el auxiliar que está **más a la derecha**. Es la Opción 2.

👉 **Hecho clave:** dado un árbol de derivación, **existe exactamente una mi y exactamente una md**. Es decir, árbol, mi y md son tres formas **equivalentes** de describir la misma estructura.

### 7.4. ¿Por qué importa la distinción mi/md?

```
  Analizador DESCENDENTE (LL) ──→  produce la derivación MI (izq)
  Analizador ASCENDENTE (LR) ──→  produce la derivación MD al revés
```

- Los parsers **descendentes** (LL(1), el del Problema 1 de tu examen) construyen el árbol de arriba abajo y van generando la **derivación más a la izquierda**.
- Los parsers **ascendentes** (LR(0), SLR(1), el del Problema 2) construyen el árbol de abajo arriba y reconstruyen la **derivación más a la derecha** pero **al revés** (desde la sentencia hasta `S`).

---

## 8. Ambigüedad

### 8.1. Definición

> Una **gramática es ambigua** si existe **alguna** cadena con **dos árboles de derivación distintos**.

Equivalentemente: existe alguna cadena con dos derivaciones **mi** distintas (o dos **md** distintas — es lo mismo).

Ojo: **basta con UNA** cadena problemática para que la gramática entera sea declarada ambigua.

### 8.2. Ejemplo clásico: expresiones aritméticas

```
E → E + E  |  E * E  |  ( E )  |  id
```

Cadena problemática: `id + id * id`.

**Árbol 1** (interpreta como `(id + id) * id` — mal, porque `*` debería tener más precedencia):

```
            E
         /  |  \
        E   *   E
      / | \     │
     E  +  E    id
     │     │
     id    id

Frontera: id + id * id  ✓
```

**Árbol 2** (interpreta como `id + (id * id)` — el correcto matemáticamente):

```
            E
         /  |  \
        E   +   E
        │     / | \
        id   E  *  E
             │     │
             id    id

Frontera: id + id * id  ✓
```

Dos árboles distintos ⇒ **gramática ambigua**. Esta gramática **no sirve** para un lenguaje de programación, porque `2 + 3 * 4` daría resultados distintos según el árbol que elija el compilador (20 en vez de 14).

👉 **Solución:** reescribirla con **niveles de precedencia**:

```
E → E + T  |  T         ← nivel de suma
T → T * F  |  F         ← nivel de producto (más alta precedencia)
F → ( E )  |  id        ← nivel atómico
```

Esta versión **no es ambigua** y respeta la precedencia matemática.

### 8.3. Las cinco construcciones sospechosas (del PDF)

Cuando veas una gramática en el examen, busca estas señales. Si aparece alguna, **desconfía** y busca la cadena con dos árboles.

**Construcciones de tipo (i):**

1. **Reglas `S → S … S`** (el mismo auxiliar aparece a ambos lados):
   ```
   E → E + E    ← clásico
   if-then-else pegado
   ```

2. **Ciclos de redenominación:**
   ```
   E → A
   A → E
   ```
   Se pasa de `E` a `A` y viceversa sin producir nada.

3. **Caminos alternativos** de un no terminal a otro:
   ```
   E → A
   E → B
   A → B     ← de E puedes ir "directo" a B o "a través de A"
   ```

**Construcciones de tipo (ii) — relacionadas con ε:**

4. **Producción recursiva con la no-recursiva que produce ε:**
   ```
   E → H R E     ← recursiva
   E → s         ← no recursiva
   H → h | ε
   R → r | ε
   ```
   El problema es que `H` y `R` pueden "desaparecer", dando lugar a múltiples formas de descomponer la misma cadena.

5. **Dos auxiliares que pueden generar la misma cadena y uno de ellos ε:**
   ```
   E → H R
   H → h | ε
   R → h | r | ε
   ```
   Si la entrada es `h`, no está claro si lo generó `H` o `R`.

### 8.4. Lenguajes inherentemente ambiguos

**Gramática ambigua ≠ lenguaje inherentemente ambiguo.** Son cosas distintas:

- Si **tu gramática** es ambigua, a menudo puedes reescribirla para que deje de serlo (como el ejemplo de las expresiones).
- Hay lenguajes para los que **NINGUNA** gramática i.c. es no ambigua. Esos se llaman **inherentemente ambiguos**. Ejemplo famoso:
  ```
  L = {aⁿbⁿcᵐdᵐ / n,m ≥ 1} ∪ {aⁿbᵐcᵐdⁿ / n,m ≥ 1}
  ```
  No tiene arreglo: el problema es del lenguaje, no de cómo lo describes.

👉 **Demostrar que una gramática ES ambigua:** exhibe una cadena con dos árboles. Sencillo.
👉 **Demostrar que NO es ambigua:** en general es **indecidible**. El examen nunca te lo pedirá.

---

## 9. Recursividad

### 9.1. Definición intuitiva

Una gramática es **recursiva** cuando un auxiliar puede, tras algunos pasos, volver a aparecer en la forma sentencial. En símbolos:

```
A  es recursiva   ⟺   existe algún α, β tal que   A ⇒⁺ α A β
```

Es decir, partiendo de `A` y dando al menos un paso, volvemos a ver una `A`.

### 9.2. Directa vs indirecta

- **Directa:** una sola regla produce la recursividad.
  ```
  A → A α       (A aparece en el lado derecho de una regla cuyo lado izquierdo es la propia A)
  ```
- **Indirecta:** la recursividad aparece **al encadenar varias reglas**.
  ```
  A → B c
  B → A d      ← no hay recursión directa en una sola regla,
                 pero A ⇒ Bc ⇒ Adc  (hemos vuelto a A)
  ```

### 9.3. Izquierda vs derecha

Si en la derivación `A ⇒⁺ α A β` el `A` recurrente queda:

- **A la izquierda** de toda la forma sentencial (`α = ε`): **recursión por la izquierda**.
  ```
  A ⇒⁺ A β        ← nada a la izquierda de A
  ```
  Ejemplo directo: `A → Aα`.

- **A la derecha** (`β = ε`): **recursión por la derecha**.
  ```
  A ⇒⁺ α A        ← nada a la derecha de A
  ```
  Ejemplo directo: `A → αA`.

- **Pueden coexistir**: `E → E + E` es recursiva por la izquierda **y** por la derecha (la primera `E` está a la izquierda, la segunda a la derecha).

### 9.4. Por qué nos importa muchísimo

```
┌─────────────────────────────────────────────────────────────┐
│   LL(1) (análisis descendente)                               │
│      ✗  NO tolera recursión por la izquierda                 │
│         (entra en bucle infinito)                            │
│      ✓  SÍ tolera recursión por la derecha                   │
├─────────────────────────────────────────────────────────────┤
│   LR(0)/SLR(1) (análisis ascendente)                         │
│      ✓  SÍ tolera recursión por la izquierda                 │
│      ✓  De hecho la prefiere (más eficiente)                 │
└─────────────────────────────────────────────────────────────┘
```

Por eso, si te dan una gramática con recursión por la izquierda y te piden analizarla con LL(1), **el primer paso** es eliminar esa recursión (algoritmo del Tema 3.1). Si te la piden para LR, no la toques.

### 9.5. Ejemplo visual: por qué LL(1) entra en bucle

Gramática con recursión izquierda directa:
```
E → E + T | T
```

Un parser descendente LL(1) mira el token actual, decide qué regla aplicar y expande. Si empieza con `E`:

```
Estado:  E                   Token:  id
         │
         │ ¿qué regla aplico?
         │ Pruebo E → E + T
         ▼
Estado:  E + T               Token:  id  (sigue siendo id)
         │
         │ ¿qué regla aplico para la E del principio?
         │ Pruebo E → E + T otra vez (¡el token no ha cambiado!)
         ▼
Estado:  E + T + T           Token:  id
         │
         ... bucle infinito ...
```

El parser nunca consume el `id` porque siempre se queda "atrapado" expandiendo `E` recursivamente. Este es el motivo real por el que hay que eliminar recursión por la izquierda antes de aplicar LL(1).

Con recursión por la **derecha** no pasa: cada expansión consume algo antes de volver a la recursión.

---

## 10. Tipos de análisis sintáctico (vocabulario para situarte)

| Clase | Cómo construye el árbol | Métodos concretos | Coste | Derivación que produce |
|---|---|---|---|---|
| **Universales** | Probando todas las opciones | CYK, Earley | O(n³) — demasiado lento | Cualquier gramática i.c. |
| **Descendentes (top-down)** | De raíz `S` hacia las hojas | **LL(1)**, LL(k), recursivo-descendente | O(n) | Más a la izquierda (mi) |
| **Ascendentes (bottom-up)** | De hojas hacia raíz `S` | **LR(0)**, **SLR(1)**, LALR(1), LR(1) | O(n) | Más a la derecha (md) invertida |

Diagrama:

```
  DESCENDENTE (LL)                 ASCENDENTE (LR)
                                                
        S                              S
       /|\                            /|\
      A  B  C      ←── construye       A B C   ←── construye
      |  |  |          de arriba       | | |       de abajo
      a  b  c          hacia abajo     a b c       hacia arriba
                                                
  produce mi                         produce md invertida
```

En los temas 3.2 (LL) y 3.3-3.4 (LR) vas a usar los dos; este overview solo te sitúa.

---

## 11. Errores y recuperación

### 11.1. Cuatro tipos de errores

| Tipo | Cuándo se detecta | Ejemplo |
|---|---|---|
| **Léxico** | Analizador léxico | `begon` en lugar de `begin`, carácter `@` no permitido |
| **Sintáctico** | Analizador sintáctico | `x := (a+b;` (falta paréntesis), `if then` (falta condición) |
| **Semántico** | Analizador semántico | `"hola" + 3`, variable sin declarar |
| **Lógico** | En tiempo de ejecución (si acaso) | Bucle infinito, división entre cero |

Observaciones del profesor:
- La mayoría de errores se detectan en la fase **sintáctica**.
- Los errores **lógicos** son en general indetectables automáticamente.
- **A veces el error real está muy lejos del punto en que el compilador se queja** (por ejemplo, un punto y coma que falta 20 líneas antes).

### 11.2. Cuatro estrategias de recuperación

1. **Modo pánico** — cuando encuentra un error, el parser descarta tokens hasta dar con un **símbolo de sincronización** (típicamente `;`, `end`, `)`, `}`) y reanuda desde ahí. Simple, robusto, muy usado.
2. **Nivel de frase** — correcciones locales: borra, sustituye o inserta un símbolo para que cuadre. Riesgo: entrar en bucle si la corrección no avanza.
3. **Producciones de error** — **ampliar la gramática** con reglas que capturan errores habituales, de modo que el parser los reconozca y emita un mensaje adecuado:
   ```
   <sent> → if <expr> then <sent>            ← regla correcta
   <sent> → if <expr>      <sent>  {ERROR: falta then}   ← producción de error
   ```
4. **Corrección global** — busca el programa "más cercano" (en distancia de edición) al que escribió el usuario y lo compila. Muy costoso y no siempre acierta la intención.

En la práctica, los compiladores reales combinan **pánico** como base y **producciones de error** para casos frecuentes.

### 11.3. Objetivos del gestor de errores

- **Informar con claridad y exactitud** (línea, posición, mensaje útil).
- **Desactivar la generación de código** a partir del error.
- **Recuperarse con rapidez** para encontrar más errores en la misma compilación, sin inundar al usuario con errores falsos (**errores espurios**).
- **No ralentizar** la compilación de programas correctos: los mecanismos de recuperación solo se activan cuando hay error.

---

## 12. Errores típicos y trampas

### Sobre la notación

- **Confundir `⇒⁺` con `⇒*`.** Recuérdalo con el asterisco: `*` es "cero o más" (como en las expresiones regulares, que admiten el caso vacío). `⁺` es "uno o más".
- **Confundir `Σ_T*` (cadenas de terminales) con `P` (producciones).** Son cosas distintas.
- **Escribir `L(G) = aⁿbⁿ`.** Mal: `aⁿbⁿ` es una **familia** de cadenas, no un conjunto. Lo correcto es `L(G) = { aⁿbⁿ / n ≥ 1 }`.

### Sobre formas sentenciales

- **Llamar "sentencia" a algo que aún tiene auxiliares.** Si queda cualquier letra mayúscula (`A`, `B`, `S`), es **forma sentencial**, no sentencia.
- **Olvidar `ε` en la frontera.** Una hoja puede ser `ε` (cadena vacía); en ese caso la frontera se lee saltándose esa hoja.

### Sobre árboles y derivaciones canónicas

- **Pensar que mi y md dan árboles distintos.** No: dan **el mismo** árbol, solo cambia el **orden de narración** de los pasos.
- **Olvidar que hay 1 mi y 1 md por árbol.** Son únicas.

### Sobre ambigüedad

- **Decir "esta gramática parece ambigua porque tiene `A → Aα`".** No: eso es **recursión por la izquierda**, que es una cosa distinta. `A → Aα | β` puede ser perfectamente no ambigua.
- **Intentar demostrar "no es ambigua"** por enumeración. Generalmente indecidible. En el examen, si te piden "estudia si es ambigua", el movimiento es **buscar dos árboles** para una cadena corta.

### Sobre recursividad

- **Pensar que eliminar recursión por la izquierda cambia el lenguaje.** No: es una **transformación que preserva `L(G)`**. Reconoce exactamente las mismas cadenas, solo que con otra estructura de reglas.
- **Confundir recursión con ambigüedad.** Una gramática puede ser:
  - Recursiva y no ambigua (ej: `E → E + T | T`).
  - Ambigua pero no recursiva (raro, pero posible).
  - Las dos (ej: `E → E + E | id`).
  - Ninguna.

### Sobre errores y recuperación

- **Clasificar `x = "hola" + 3` como error sintáctico.** No: sintácticamente es perfecto (un identificador, un `=`, una expresión). Es **semántico** (tipos incompatibles).
- **Pensar que "modo pánico" = "abortar la compilación".** No: es "saltar hasta un símbolo de sincronización y continuar".

---

## 13. Cómo cae en el examen (Cuestionario 2)

El Tema 3 **en sí** no es el protagonista del Cuestionario 2 — los problemas usan directamente LL(1) y LR(0)/SLR(1). Pero el enunciado **da por sabido** todo esto:

- Cuando te dan una gramática, tienes que **leerla con naturalidad** sabiendo identificar terminales, auxiliares y axioma sin pensar.
- Si la gramática tiene **recursión por la izquierda** y el problema es de LL(1), sabrás que hay que eliminarla primero (o que es imposible que sea LL(1) tal cual está).
- Si la gramática es **obviamente ambigua**, es automáticamente no-LL(1) (y suele ser un aviso del profesor).
- Los símbolos `ε`, `⇒*`, `$` aparecen constantemente en los cálculos de CABECERAS, SIGUIENTES y en las tablas TASP. Tienes que manejarlos con fluidez.

---

## 14. Checklist de repaso (mínimos del tema)

Debes poder contestar todo esto **sin dudar**:

- [ ] Escribir `G = (Σ_T, Σ_A, P, S)` y explicar qué es cada componente.
- [ ] Mirar una regla y decir al instante cuáles son los terminales y cuáles los auxiliares.
- [ ] Diferenciar **`⇒`**, **`⇒⁺`** y **`⇒*`** sin mirar apuntes.
- [ ] Definir **forma sentencial**, **sentencia** y **`L(G)`**.
- [ ] Dibujar el **árbol de derivación** de una cadena corta.
- [ ] Escribir la **derivación mi** y la **derivación md** correspondientes a un árbol.
- [ ] Reconocer al vuelo las **cinco construcciones** que provocan ambigüedad.
- [ ] Demostrar que una gramática **es** ambigua exhibiendo dos árboles para la misma cadena.
- [ ] Clasificar recursividad: **directa/indirecta**, **izquierda/derecha**.
- [ ] Saber que **LL(1) odia la recursión por la izquierda** y **LR la tolera**.
- [ ] Ubicar una gramática en la **jerarquía de Chomsky**.
- [ ] Enumerar los **cuatro tipos de errores** y las **cuatro estrategias de recuperación**.

---

## 15. Glosario de notación (chuleta)

| Símbolo | Nombre/significado |
|---|---|
| `Σ` | Alfabeto (conjunto de símbolos) |
| `Σ_T` | Alfabeto **terminal** (los símbolos reales) |
| `Σ_A` | Alfabeto **auxiliar** / no terminal (las categorías abstractas) |
| `Σ*`, `Σ_T*`, `Σ_A*` | Conjunto de **todas las cadenas posibles** formadas con ese alfabeto (incluida la vacía) |
| `P` | Conjunto de producciones (reglas) |
| `S` | Axioma / símbolo inicial |
| `G = (Σ_T, Σ_A, P, S)` | Gramática i.c. — la tupla con sus 4 componentes |
| `ε` (épsilon) | Cadena vacía |
| `α, β, γ, δ` | Cadenas genéricas de `(Σ_T ∪ Σ_A)*` |
| `a, b, c, …` | Terminales concretos (letras minúsculas) |
| `A, B, C, …` | Auxiliares concretos (letras mayúsculas) |
| `→` | Regla de producción ("se reescribe como") |
| `\|` | "O" entre alternativas de la misma regla |
| `⇒` | Derivación directa (**un** paso) |
| `⇒⁺` | Derivación en **uno o más** pasos |
| `⇒*` | Derivación en **cero o más** pasos (admite no moverse) |
| `L(G)` | Lenguaje generado por `G` — conjunto de sentencias |
| `mi` | Derivación canónica **m**ás a la **i**zquierda (leftmost) |
| `md` | Derivación canónica **m**ás a la **d**erecha (rightmost) |
| `$` | Marca de fin de entrada (aparecerá en CABECERAS/SIGUIENTES del 3.2) |
| `CABECERAS(α)` | = FIRST(α) en inglés. Conjunto de terminales con los que puede **empezar** una derivación de `α` (Tema 3.2) |
| `SIGUIENTES(A)` | = FOLLOW(A). Conjunto de terminales que pueden aparecer **inmediatamente después** de `A` en alguna forma sentencial (Tema 3.2) |
| `TASP` | Tabla de Análisis Sintáctico Predictivo (Tema 3.2) |
| `[A → α · β]` | Ítem LR(0) — producción con un "punto" marcando cuánto hemos leído (Tema 3.4) |

---

## 16. Último consejo

Si hay **algún símbolo** en esta guía que todavía te suena a chino (`⇒*`, `Σ_T`, `ε`, `L(G)`), **párate** y repasa la sección donde aparece. Los temas 3.1, 3.2 y 3.4 no van a redefinirlos: los dan por sabidos y los usarán en cada línea.

Este tema es el **vocabulario**. Los siguientes son la **gramática del vocabulario** (valga la redundancia): sin este, los otros se leen como griego.
