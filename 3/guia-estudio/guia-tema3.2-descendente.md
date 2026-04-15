# Guía de Estudio — Tema 3.2. Análisis Sintáctico Descendente (versión "para tontos")

> Lenguajes de Programación · 3º GII · UVa
> **Versión extendida, de cero**. Cero prerrequisitos salvo "saber qué es una gramática" (y aun así te lo recuerdo).

Lo primero: **este tema cae en el examen**. Literalmente. El Problema 1 del Cuestionario 2 es: "dada esta gramática, construye la TASP y di si es LL(1)". Si te sabes este tema, ya tienes un tercio del examen resuelto. Si no, estás vendido.

Segundo aviso: **esto se entiende con boli y papel, no con los ojos**. Cada vez que veas una tabla o una traza, **reprodúcela a mano**. Son 2-3 horas bien invertidas.

Tercero: si aún no has mirado el Tema 3.1 (preparación de gramáticas), hazlo. Aquí asumimos que la gramática que llega ya está "limpia" (sin recursión izquierda, sin prefijos comunes, sin símbolos inútiles). Si no está limpia, este tema te va a explotar en la cara.

---

## 0. ¿De qué va esto? Analogía inicial

Imagina que te doy un libro y te pido que me digas **en qué capítulo estás** según lees. Pero con una restricción brutal: **solo puedes ver la palabra actual** (nada de la siguiente, nada del contexto) y **no puedes dar marcha atrás**. Cada palabra que lees, tienes que decidir instantáneamente: "esto es el capítulo 3, subsección 2, párrafo 1". Si te equivocas, rompiste el libro.

Para que esto sea posible, el libro tiene que estar escrito con una regla de oro: **cada capítulo debe empezar con una palabra que no aparezca al principio de ningún otro capítulo**. Si el capítulo 1 empieza con "Érase" y el capítulo 2 también empieza con "Érase", estás jodido: en cuanto leas "Érase" no sabrás dónde meterte.

Bueno pues eso es un **parser LL(1)**:

- Un señor leyendo símbolos de un texto de **izquierda a derecha** (**L**eft-to-right).
- Que va construyendo un árbol sintáctico aplicando reglas de la gramática **por la izquierda** (**L**eftmost derivation).
- Y que solo puede mirar **1 símbolo hacia adelante** (**1** token lookahead) para decidir qué regla aplicar.

Y la gramática tiene que cumplir la regla de oro: **cada decisión que haya que tomar debe poder resolverse con solo mirar el siguiente símbolo**. Si para elegir entre dos reglas necesitas mirar dos símbolos, o dar marcha atrás, la gramática **no es LL(1)** y no puedes usar este método.

Todo el Tema 3.2 va de:

1. **Calcular qué símbolos te pueden venir en la entrada** para cada posible decisión (eso son las CABECERAS y los SIGUIENTES).
2. **Construir una tabla** que te diga, dado un auxiliar actual y el siguiente símbolo, **qué regla aplicar** (la TASP).
3. **Comprobar que la tabla no tiene conflictos** (si una casilla recibe dos reglas, la gramática no es LL(1)).
4. **Usar la tabla** para analizar cadenas concretas (el parser no recursivo con pila, o el recursivo descendente).

---

## 1. Mapa del tema

| # | Concepto | ¿Qué es? | ¿Para qué sirve? |
|---|----------|----------|------------------|
| 1 | **CABECERAS(α)** (FIRST) | El conjunto de terminales con los que **puede empezar** una cadena derivada de α | Decidir qué regla aplicar cuando la parte derecha no es vacía |
| 2 | **SIGUIENTES(A)** (FOLLOW) | El conjunto de terminales que **pueden venir justo después** del auxiliar A en alguna forma sentencial | Decidir qué regla aplicar cuando la parte derecha es (o deriva a) ε |
| 3 | **TASP** (Tabla de Análisis Sintáctico Predictivo) | Tabla `[No-terminal × Terminal]` que dice qué regla usar en cada situación | El "manual de instrucciones" que usa el parser |
| 4 | **Criterio LL(1)** | Una condición sobre la TASP (o equivalentemente sobre CABECERAS y SIGUIENTES) | Saber si la gramática es procesable con este método |
| 5 | **Parser recursivo descendente** | Un procedimiento por cada auxiliar, llamándose entre sí | Implementación sencilla y legible |
| 6 | **Parser no recursivo con pila** | Un bucle que usa la TASP y una pila explícita | Implementación industrial |

El **pipeline** que vas a repetir mil veces en este tema es:

```
  gramática limpia
       |
       v
  calcular CABECERAS de cada auxiliar
       |
       v
  calcular SIGUIENTES de cada auxiliar
       |
       v
  construir TASP  ------>  ¿hay conflictos?  --si-->  NO es LL(1), stop
       |                            |
      no                            +--no--> sí es LL(1)
       |
       v
  usar la TASP para analizar cadenas (traza)
```

Cuando domines ese pipeline de memoria, el examen se convierte en una receta mecánica. Ese es el objetivo de esta guía.

---

## 2. ¿Qué es "descendente" y qué es LL(1)? (desmontando los acrónimos)

### 2.1. "Descendente" = Top-Down = de arriba hacia abajo

Recuerda cómo funciona una **derivación**: partes del símbolo inicial `S` y vas aplicando reglas hasta llegar a una cadena de terminales. Por ejemplo, con:

```
S → a S b | c
```

La cadena `aacbb` se deriva así:

```
S  ⇒  aSb  ⇒  aaSbb  ⇒  aacbb
```

Si dibujas el **árbol sintáctico** correspondiente, lo normal es ponerlo con `S` arriba y la cadena abajo:

```
           S
         / | \
        a  S  b
         / | \
        a  S  b
           |
           c
```

"Descendente" significa que **construimos ese árbol empezando por la raíz (S) y bajando hacia las hojas (los terminales)**. Es decir: primero sabemos "esto es un S", luego "S es `aSb`", luego "el S interno es otro `aSb`"... hasta llegar a `c`.

Contraste: el análisis **ascendente** (Tema 3.3) hace lo contrario: parte de las hojas y va juntando trozos hacia arriba hasta llegar a `S`.

### 2.2. LL(1), letra a letra

El nombre **LL(1)** se descompone así:

- **L** = *Left-to-right*. Leemos la entrada **de izquierda a derecha**. El primer símbolo de la cadena entra primero. No saltamos.
- **L** = *Leftmost derivation*. En cada paso de derivación, expandimos siempre **el auxiliar más a la izquierda** de la forma sentencial. Ejemplo: si tenemos `aSB`, expandimos primero `S`, no `B`.
- **(1)** = **1 símbolo de lookahead**. Para decidir qué regla aplicar, solo miramos **el siguiente símbolo de la entrada**. Ni dos, ni tres: **uno**.

Ejemplo tonto con la gramática `S → aSb | c`, entrada `aacbb`:

```
Forma sentencial actual  |  Entrada vista  |  Lookahead  |  Decisión
S                        |  (vacío)        |  a          |  S → aSb  (porque lookahead=a)
aSb                      |  a              |  a          |  S → aSb
aaSbb                    |  aa             |  c          |  S → c
aacbb                    |  aac            |  b          |  parear b
aacbb                    |  aacb           |  b          |  parear b
aacbb                    |  aacbb          |  $          |  fin, OK
```

Cada línea es: mirar el siguiente símbolo, decidir regla, expandir el auxiliar más a la izquierda, repetir. Esto es LL(1) en acción.

### 2.3. ¿Por qué todo esto es difícil? Porque a veces "1 lookahead" no basta

La gracia de este tema es que **no todas las gramáticas permiten decidir con un solo lookahead**. Ejemplo trampa:

```
S → a b | a c
```

Si la entrada empieza por `a`... ¿qué regla aplico? **No lo sé**, porque las dos empiezan por `a`. Necesitaría mirar el segundo símbolo para saber si es `b` o `c`. Eso es **más de 1 lookahead**: no es LL(1).

(Ojo: esta gramática se arregla **factorizando** — ver Tema 3.1 — para obtener `S → aR`, `R → b | c`. Ahora sí es LL(1). La factorización es un **prerrequisito** para que LL(1) funcione.)

### 2.4. Los enemigos públicos de LL(1)

Hay **tres** propiedades de una gramática que la hacen automáticamente **no** LL(1). Son las "suciedades" del Tema 3.1:

1. **Ambigüedad**. Si una misma cadena se puede derivar de dos formas distintas, el parser no puede decidir con un solo símbolo (ni con mil).
2. **Recursión izquierda**. Algo como `E → E + n`. El parser entra en un bucle infinito intentando expandir E.
3. **Prefijos comunes** (falta de factorización). Como el ejemplo `S → ab | ac` de arriba.

Hay que eliminarlos **antes** de aplicar LL(1). Ese es exactamente el trabajo del Tema 3.1.

**Cuidado**: eliminar los tres enemigos es **necesario pero NO suficiente**. Una gramática puede estar perfectamente limpia (sin ambigüedad, sin recursión izquierda, sin prefijos comunes) y **aun así no ser LL(1)**. La única forma definitiva de saber si es LL(1) es **construir la TASP y comprobar si tiene conflictos**. Volveremos a esto en la sección 6.

---

## 3. CABECERAS (FIRST): "los primeros terminales que puedes ver"

### 3.1. La analogía

Imagina que tienes un menú de un restaurante. Cada plato está descrito con una serie de ingredientes:

- `Pizza → base, queso, tomate, (ingredientes varios)`
- `Ensalada → lechuga, tomate, (aliño)`

Te pregunto: **¿con qué ingrediente empieza una Pizza?** Tú dices: "con base". **¿Y una Ensalada?** "Con lechuga". Fácil.

Ahora viene la trampa. Qué pasa si tengo una regla:

- `Comida → Pizza | Ensalada`

**¿Con qué ingrediente empieza una Comida?** Bueno, depende: si es una Pizza, empieza con "base"; si es una Ensalada, con "lechuga". Entonces: **Comida puede empezar con `{base, lechuga}`**. Eso es CABECERAS.

Dicho de otra manera: **CABECERAS(α)** es "el conjunto de terminales con los que puede empezar una cadena derivada de α". Es literalmente **la lista de posibles primeros símbolos** que puedes ver si te dicen "vamos a escribir algo derivado de α y lees el primer token".

### 3.2. Definición formal

Primero, notación:

- **Σ_T** (o simplemente `T`): el conjunto de **terminales** de la gramática. Son los símbolos "de verdad" que aparecen en la cadena de entrada. Se escriben en minúsculas normalmente (`a`, `b`, `n`, `+`, `(`, `)`).
- **Σ_N** (o `N`): los **auxiliares** o no-terminales. Son las "variables" de la gramática, las que se expanden con reglas. Se escriben en mayúsculas (`S`, `A`, `E`, `T'`).
- **α, β, γ** (letras griegas): formas sentenciales cualesquiera, es decir, **secuencias mezcla de terminales y auxiliares**. Puede ser `aBcD`, puede ser `ε`, puede ser solo `A`.
- **ε**: la **cadena vacía**. Sí, la cadena que no tiene ningún símbolo. Importante: ε **no** es un terminal ni un auxiliar; es "no hay nada".
- **⇒**: "deriva en **un** paso". Por ejemplo `S ⇒ aSb` si existe la regla `S → aSb`.
- **⇒⁺**: "deriva en **uno o más** pasos".
- **⇒\***: "deriva en **cero o más** pasos". Es decir, `α ⇒* α` siempre (cero pasos). Y `S ⇒* aacbb` si existe una secuencia de derivaciones (de cualquier longitud) que lleva a esa cadena.

Con esto, la definición formal:

```
  CABECERAS(α) = { a ∈ Σ_T  |  α ⇒* a β  para alguna forma sentencial β }
              ∪ { ε  si  α ⇒* ε }
```

En cristiano: "los terminales `a` tales que α puede derivar en **algo** que empiece con `a` (da igual lo que venga detrás, por eso usamos `β`). Y además, incluye `ε` si α puede derivar directamente a la cadena vacía".

### 3.3. El algoritmo en cristiano

Calcular CABECERAS para un único terminal es trivial. Para un auxiliar, hay que hacer un **punto fijo** (iterar hasta que no cambie nada). Aquí están las reglas:

**Regla 1: terminales solos**
```
CABECERAS(a) = { a }         para todo terminal a
```
Obvio: un terminal empieza por sí mismo.

**Regla 2: ε solo**
```
CABECERAS(ε) = { ε }
```
La cadena vacía "empieza" con ε (es un caso especial).

**Regla 3: auxiliar**

Para un auxiliar `A`, coges **todas sus reglas** `A → α₁ | α₂ | ... | αₙ` y unes las CABECERAS de todas las partes derechas:

```
CABECERAS(A) = CABECERAS(α₁) ∪ CABECERAS(α₂) ∪ ... ∪ CABECERAS(αₙ)
```

**Regla 4: concatenación (el caso delicado)**

Para una secuencia `X₁ X₂ X₃ ... Xₚ` (una cadena con varios símbolos):

```
CABECERAS(X₁ X₂ ... Xₚ) = CABECERAS(X₁)           si ε ∉ CABECERAS(X₁)

                        = (CABECERAS(X₁) - {ε}) ∪ CABECERAS(X₂ ... Xₚ)
                                                   si ε ∈ CABECERAS(X₁)
```

Lee esto con calma: si `X₁` **no puede ser ε**, entonces todo lo que empiece `X₁ X₂...` tiene que empezar por algo de CABECERAS(X₁), y paro. Si `X₁` **sí puede ser ε**, entonces quizá `X₁` desaparezca y entonces "empezar por X₁X₂..." sería empezar por algo de `X₂...`. Así que uno las CABECERAS de X₁ (sin ε, porque si ε llega hasta el final lo meto al final) con las de `X₂...`. Y así recursivamente.

Y la guinda: **ε está en CABECERAS(X₁ X₂ ... Xₚ)** si y solo si **ε está en CABECERAS de todos y cada uno de los Xᵢ**. Es decir, para que la secuencia entera pueda ser ε, cada pieza tiene que poder ser ε.

### 3.4. Ejemplo mínimo para calentar

Gramática (mínima, mínima):
```
S → a B
B → b | ε
```

- `CABECERAS(a) = {a}` (terminal).
- `CABECERAS(b) = {b}` (terminal).
- `CABECERAS(B)`: `B` tiene dos reglas, `B → b` y `B → ε`.
  - `CABECERAS(b) = {b}`
  - `CABECERAS(ε) = {ε}`
  - Unión: `CABECERAS(B) = {b, ε}`
- `CABECERAS(S)`: `S → aB`. Usamos la regla de concatenación.
  - `CABECERAS(a) = {a}`. Como `a` no tiene ε, paramos aquí.
  - Resultado: `CABECERAS(S) = {a}`.

Hecho. Si alguien te pregunta "¿con qué puede empezar una cadena derivada de S?", tú dices: "siempre con `a`, porque aunque B sea vacío, primero tiene que haber una `a`".

### 3.5. Ejemplo grande trabajado (expresiones aritméticas con ε)

Esta es la gramática canónica del tema, memorízatela:

```
 E  → T E'
 E' → + T E' | ε
 T  → F T'
 T' → * F T' | ε
 F  → ( E ) | n
```

`n` es "number" (una constante numérica), `(` y `)` son paréntesis literales. Esta gramática describe expresiones tipo `n + n * n`, `(n + n) * n`, etc. **Y es LL(1)**, lo cual es la razón por la que la usamos de ejemplo en todas partes.

Queremos calcular CABECERAS para `E`, `E'`, `T`, `T'`, `F`.

**Paso 1: los fáciles primero.** Para las reglas que no referencian auxiliares "difíciles":

- `F → ( E ) | n`
  - `( E )`: empieza con `(`. Como `(` es terminal, `CABECERAS((E)) = {(}`.
  - `n`: terminal. `CABECERAS(n) = {n}`.
  - Unión: `CABECERAS(F) = { (, n }`.

- `T' → * F T' | ε`
  - `* F T'`: empieza con `*`, terminal. `CABECERAS(*FT') = {*}`.
  - `ε`: `CABECERAS(ε) = {ε}`.
  - Unión: `CABECERAS(T') = { *, ε }`.

- `E' → + T E' | ε`
  - `+ T E'`: empieza con `+`, terminal. `CABECERAS(+TE') = {+}`.
  - `ε`: `{ε}`.
  - Unión: `CABECERAS(E') = { +, ε }`.

**Paso 2: los que dependen de otros.** `T → F T'`.

Regla de concatenación: `CABECERAS(F T')`.
- `CABECERAS(F) = { (, n }`. **No contiene ε**, así que paramos aquí.
- `CABECERAS(FT') = CABECERAS(F) = { (, n }`.
- Por tanto, `CABECERAS(T) = { (, n }`.

**Paso 3: el último.** `E → T E'`.

Regla de concatenación: `CABECERAS(T E')`.
- `CABECERAS(T) = { (, n }`. **No contiene ε**, paramos.
- `CABECERAS(TE') = { (, n }`.
- Por tanto, `CABECERAS(E) = { (, n }`.

**Resultado final en tabla:**

```
    |   E     E'     T      T'     F
----+------------------------------------
    |  (      +      (      *      (
    |  n      ε      n      ε      n
```

Lee esto y **verifícalo a mano tú**. Una expresión `E` puede empezar solo con `(` o con `n`, lo cual tiene sentido: una expresión es o bien `( ... )` o bien empieza con un número. `E'` puede empezar con `+` (cuando hay suma) o con ε (cuando es la parte vacía después de un término). Etc.

### 3.6. Tabla de punto fijo iteración por iteración (ejemplo con mutua recursión)

Cuando hay **auxiliares que se llaman entre sí** (mutua recursión), no puedes calcular cada uno "de golpe". Tienes que ir **iterando**: empiezas con todos vacíos, y en cada pasada aplicas las reglas y ves si alguna cabecera creció. Cuando una pasada completa no cambia nada, has terminado (has alcanzado el **punto fijo**).

Ejemplo con recursión:
```
S → A B
A → a A | ε
B → b B | c
```

**Iteración 0 (inicio):**
```
CABECERAS(A) = ∅
CABECERAS(B) = ∅
CABECERAS(S) = ∅
```

**Iteración 1:**
- `A → a A | ε`.
  - `CABECERAS(aA) = {a}` (primera cosa es terminal).
  - `CABECERAS(ε) = {ε}`.
  - Unión: `{a, ε}`.
- `B → b B | c`.
  - `CABECERAS(bB) = {b}`.
  - `CABECERAS(c) = {c}`.
  - Unión: `{b, c}`.
- `S → A B`.
  - `CABECERAS(A) = {a, ε}` (estado actual, iter 1).
  - Como **contiene ε**, tengo que continuar con B.
  - `CABECERAS(AB) = (CABECERAS(A) - {ε}) ∪ CABECERAS(B)` = `{a} ∪ {b, c}` = `{a, b, c}`.
  - Como `CABECERAS(B)` no contiene ε, paro.
  - Además, **`ε ∉ CABECERAS(S)`** porque `CABECERAS(B)` no tiene ε.
  - Resultado: `CABECERAS(S) = {a, b, c}`.

**Iteración 2:** repaso todo y compruebo si cambia algo.
- `A`: sigue siendo `{a, ε}`, sin cambios.
- `B`: sigue siendo `{b, c}`, sin cambios.
- `S`: sigue siendo `{a, b, c}`, sin cambios.

**Punto fijo alcanzado.** Dos iteraciones bastaron.

Tabla final:
```
        Iter 1    Iter 2 (final)
A       {a, ε}    {a, ε}
B       {b, c}    {b, c}
S       {a,b,c}   {a,b,c}
```

### 3.7. Trampas habituales con CABECERAS

1. **Olvidar la propagación de ε**. Si ves `S → A B` y A puede ser ε, **tienes que mirar B también**. Es el error más clásico del examen. Si `A ⇒* ε`, entonces las cabeceras de A y las de B se **juntan** en las cabeceras de `AB`.

2. **Poner ε en CABECERAS(S) cuando no toca**. `ε` solo va en CABECERAS(X₁X₂...Xₚ) si **todos y cada uno** de los Xᵢ pueden ser ε. Si cualquiera no puede serlo, no pongas ε.

3. **Confundir terminales con auxiliares**. `CABECERAS(a) = {a}` para un terminal (trivial), pero `CABECERAS(A) = ...` para un auxiliar requiere mirar todas sus reglas. Distingue mayúsculas y minúsculas con cuidado.

4. **Parar antes de tiempo en la iteración**. Si en la pasada 2 algo cambió, tienes que hacer una pasada 3 para confirmar. Solo paras cuando **una pasada entera no cambia nada**.

5. **Calcular CABECERAS de un terminal complicándote**. Si ves `CABECERAS(+)`, la respuesta es `{+}`. Punto. No lo pienses.

---

## 4. SIGUIENTES (FOLLOW): "qué viene después de mí"

### 4.1. La analogía

Vuelve al restaurante. Ahora la pregunta cambia: **"¿qué platos me sirven justo DESPUÉS del primero?"**. Es decir, si en algún menú aparece "Primero: Pizza / Segundo: Pasta", entonces en SIGUIENTES(Pizza) está "Pasta". Porque después de una Pizza puede venir una Pasta.

Más formalmente: **SIGUIENTES(A)** es el conjunto de terminales que pueden **aparecer inmediatamente a la derecha** del auxiliar `A` en **alguna** forma sentencial derivable desde el símbolo inicial.

Ejemplo mental: con la gramática `S → aBc`, ¿qué hay en SIGUIENTES(B)? Evidentemente `{c}`, porque siempre que aparece `B` en una derivación desde `S`, a su derecha viene `c`. Y `$` no, porque `B` nunca está "al final del todo" (siempre viene `c` detrás).

### 4.2. ¿Por qué necesitamos SIGUIENTES?

CABECERAS no basta. Mira este caso:

```
S → A B
A → a A | ε
B → b
```

El parser está procesando `S`, y el siguiente símbolo de entrada es `b`. ¿Qué regla de `A` aplico? Las opciones son:
- `A → a A` (empieza con `a`, así que no).
- `A → ε` (A "desaparece").

Si elijo `A → ε`, entonces desaparece A y tengo que seguir con `B`, que empieza con `b`. ¡Pero cómo sé que tengo que elegir `ε`? Porque el siguiente símbolo que veo (`b`) es algo que **puede venir después de A**. Es decir, `b ∈ SIGUIENTES(A)`.

**Regla de oro del parser LL(1):**
- Si el lookahead es algo que **puede empezar** α (está en CABECERAS(α)), usa una regla `A → α`.
- Si el lookahead es algo que **puede venir después** de A (está en SIGUIENTES(A)), usa una regla `A → α` donde α puede ser ε.

SIGUIENTES es exactamente la información que nos dice "ah, aquí toca elegir la regla que produce ε".

### 4.3. Definición formal

```
  SIGUIENTES(A) = { a ∈ Σ_T  |  S ⇒* α A a β  para alguna α, β }
               ∪ { $  si  S ⇒* α A }
```

En cristiano: "los terminales `a` tales que, en alguna derivación que parte del símbolo inicial `S`, aparece la secuencia `α A a β` (o sea, `a` viene justo después de `A`). Y además, incluye `$` (el marcador de fin de cadena) si `A` puede aparecer al final del todo".

**Nota sobre `$`**: el símbolo `$` es el **marcador de fin de cadena**. Un convenio: asumimos que toda entrada termina con `$` para saber cuándo parar. `$` no es un terminal "normal" (no aparece en la gramática), es un símbolo de control externo. Se añade por el analizador léxico.

### 4.4. El algoritmo en cristiano (el importante)

Este algoritmo es **fundamental** y tiene **tres pasos** claramente diferenciados. Te los voy a numerar y explicar uno a uno.

**Paso 0: inicializar.** Añade `$` al conjunto SIGUIENTES del símbolo inicial `S`.
```
SIGUIENTES(S) ⊇ { $ }
```
Esto es porque si `S ⇒* α S` (S puede estar al final), entonces `$` (el fin de cadena) viene después. Y como `S ⇒* S` siempre (cero pasos), S se puede quedar "al final" en cualquier momento, así que $ siempre va.

**Regla 1: lo que va a la derecha en cualquier regla.**

Para **cada** regla de la forma `B → α A β` con `β ≠ ε` (es decir, hay **algo** después de A):
```
Añadir CABECERAS(β) - {ε}   a   SIGUIENTES(A)
```

Tradúcelo: "si en algún lado de la gramática veo `... A β ...`, entonces lo que venga justo después de A es lo que pueda empezar β". Le quitas ε de las cabeceras de β porque ε en SIGUIENTES no tiene sentido (no tiene sentido decir "después de A puede venir la cadena vacía" como información útil; SIGUIENTES es un conjunto de terminales reales más $).

**Regla 2: lo que va al final de las reglas.**

Para **cada** regla de la forma `B → α A` **o** `B → α A β` con `β ⇒* ε` (es decir, A está al final, o casi al final porque β puede desaparecer):
```
Añadir SIGUIENTES(B)   a   SIGUIENTES(A)
```

Tradúcelo: "si A está al final de una regla de B (o equivalentemente, lo que venía después de A se puede esfumar), entonces lo que venga después de A es lo que venga después de B". Es una propagación hacia arriba: lo que sigue a B ahora también sigue a A.

Y como las reglas 1 y 2 pueden hacer que SIGUIENTES crezcan, y esos nuevos elementos pueden desencadenar más crecimientos, hay que **iterar hasta punto fijo**.

### 4.5. Un truco mnemotécnico

Cuando veo una regla `B → α A β`, me hago estas dos preguntas:

1. **"¿Qué puede venir justo después de A según esta regla?"** → Eso es lo que pueda empezar `β`: `CABECERAS(β) - {ε}`. Lo meto en SIGUIENTES(A). (Regla 1.)
2. **"¿Puede β desaparecer (ser ε)?"** → Si sí, entonces A quedaría al final de esta regla, y por tanto lo que siga a B siga también a A: `SIGUIENTES(B) → SIGUIENTES(A)`. (Regla 2.)

Dos preguntas, dos reglas. Es todo.

Caso especial: si la regla es `B → α A` (A directamente al final, sin β), entonces la pregunta 1 no aplica (no hay β) y solo aplicas la regla 2: `SIGUIENTES(B) → SIGUIENTES(A)`.

### 4.6. Ejemplo mínimo

Gramática:
```
S → A B
A → a
B → b
```

**Paso 0:** `SIGUIENTES(S) = {$}`.

**Regla 1 y 2 para cada regla:**

Regla `S → A B`:
- A va seguido de B. `CABECERAS(B) = {b}`. **Regla 1**: añadir `{b}` a `SIGUIENTES(A)`. → `SIGUIENTES(A) = {b}`.
- `β = B` **no** deriva a ε (B → b, solo). No aplica regla 2 para A.
- B va al final de esta regla. **Regla 2**: añadir `SIGUIENTES(S)` a `SIGUIENTES(B)`. → `SIGUIENTES(B) = {$}`.

Regla `A → a`: no hay auxiliares a la derecha, no se hace nada.
Regla `B → b`: igual, nada.

**Tabla final:**
```
        SIGUIENTES
S       {$}
A       {b}
B       {$}
```

### 4.7. Ejemplo grande trabajado: las expresiones aritméticas

Volvemos a la gramática canónica:

```
 E  → T E'
 E' → + T E' | ε
 T  → F T'
 T' → * F T' | ε
 F  → ( E ) | n
```

Ya calculamos CABECERAS antes. Los vuelvo a poner para tenerlos cerca:

```
CABECERAS(E)  = { (, n }
CABECERAS(E') = { +, ε }
CABECERAS(T)  = { (, n }
CABECERAS(T') = { *, ε }
CABECERAS(F)  = { (, n }
```

Arrancamos SIGUIENTES.

**Paso 0.** `SIGUIENTES(E) = {$}`. Los demás: vacíos.

Ahora vamos a ir **regla por regla** aplicando Regla 1 (CABECERAS de β) y Regla 2 (SIGUIENTES del padre cuando β ⇒* ε).

---

**Regla `E → T E'`.**

Para **T**: `β = E'`.
- Regla 1: `CABECERAS(E') - {ε} = {+}`. Añadir `{+}` a `SIGUIENTES(T)`. → `SIGUIENTES(T) = {+}`.
- Regla 2: `¿E' ⇒* ε?`. Sí, porque `E' → ε` está en las reglas. Entonces añadir `SIGUIENTES(E)` a `SIGUIENTES(T)`. `SIGUIENTES(E) = {$}`. → `SIGUIENTES(T) = {+, $}`.

Para **E'**: está al final de la regla. Solo Regla 2.
- Añadir `SIGUIENTES(E)` a `SIGUIENTES(E')`. → `SIGUIENTES(E') = {$}`.

---

**Regla `E' → + T E'`.** (La otra alternativa `E' → ε` no añade nada.)

Para **T**: `β = E'`.
- Regla 1: `CABECERAS(E') - {ε} = {+}`. Añadir a `SIGUIENTES(T)`: ya estaba. → sin cambio.
- Regla 2: `E' ⇒* ε`. Añadir `SIGUIENTES(E')` a `SIGUIENTES(T)`. `SIGUIENTES(E') = {$}`. → ya estaba en `SIGUIENTES(T)`.

Para **E'** (el final): Regla 2. Añadir `SIGUIENTES(E')` a `SIGUIENTES(E')` (a sí mismo). No añade nada nuevo. Trivial.

---

**Regla `T → F T'`.**

Para **F**: `β = T'`.
- Regla 1: `CABECERAS(T') - {ε} = {*}`. Añadir a `SIGUIENTES(F)`. → `SIGUIENTES(F) = {*}`.
- Regla 2: `T' ⇒* ε`, sí. Añadir `SIGUIENTES(T)` a `SIGUIENTES(F)`. `SIGUIENTES(T) = {+, $}`. → `SIGUIENTES(F) = {*, +, $}`.

Para **T'** (al final): Regla 2.
- Añadir `SIGUIENTES(T)` a `SIGUIENTES(T')`. → `SIGUIENTES(T') = {+, $}`.

---

**Regla `T' → * F T'`.**

Para **F**: `β = T'`.
- Regla 1: `CABECERAS(T') - {ε} = {*}`. Ya estaba.
- Regla 2: `T' ⇒* ε`. Añadir `SIGUIENTES(T')` a `SIGUIENTES(F)`. `SIGUIENTES(T') = {+, $}`. Ya estaban en `SIGUIENTES(F)`.

Para **T'** al final: Regla 2. Añadir `SIGUIENTES(T')` a sí mismo. Nada.

---

**Regla `F → ( E ) | n`.** La segunda (`n`) no aporta. La primera:

`F → ( E )`. Aquí `E` está entre paréntesis. Para **E**: `β = )`.
- Regla 1: `CABECERAS()) = {)}`. Añadir a `SIGUIENTES(E)`. → `SIGUIENTES(E) = {$, )}`.
- Regla 2: `¿) ⇒* ε?`. No (es un terminal, no puede derivar a nada). No aplica.

---

**Iteración 2: ¿cambió algo?** Sí, `SIGUIENTES(E)` ganó `)`. Hay que volver a pasar por todas las reglas donde aparezca E (o cualquier auxiliar que propague desde E) y ver si cambia algo.

- Regla `E → T E'`: en Regla 2 para T, añadíamos SIGUIENTES(E). Ahora ese conjunto tiene `)`. → `SIGUIENTES(T) = {+, $, )}`.
- También Regla 2 para E' (al final): añadir SIGUIENTES(E) a SIGUIENTES(E'). → `SIGUIENTES(E') = {$, )}`.
- Regla `T → F T'`: en Regla 2 para F, añadíamos SIGUIENTES(T). `SIGUIENTES(T) = {+, $, )}`. → `SIGUIENTES(F) = {*, +, $, )}`. Y Regla 2 para T': `SIGUIENTES(T) → SIGUIENTES(T')`. → `SIGUIENTES(T') = {+, $, )}`.
- Regla `E' → + T E'`: Regla 2 para T: propagamos SIGUIENTES(E'). `SIGUIENTES(E') = {$, )}`. Ya está en `SIGUIENTES(T)`.
- Regla `T' → * F T'`: Regla 2 para F: propagamos SIGUIENTES(T'). `SIGUIENTES(T') = {+, $, )}`. Ya está.

**Iteración 3:** ¿cambió algo en iter 2? Sí, SIGUIENTES(T), SIGUIENTES(E'), SIGUIENTES(F), SIGUIENTES(T') crecieron. Volvemos a pasar...
- ...y esta vez nada cambia, porque `)` ya está en todos lados. Punto fijo.

**Tabla final:**

```
    |   E      E'     T      T'     F
----+---------------------------------------
    |   $      $      +      +      *
    |   )      )      $      $      +
    |                 )      )      $
    |                                )
```

O en formato lista:
```
SIGUIENTES(E)  = { $, ) }
SIGUIENTES(E') = { $, ) }
SIGUIENTES(T)  = { +, $, ) }
SIGUIENTES(T') = { +, $, ) }
SIGUIENTES(F)  = { *, +, $, ) }
```

**Verificación mental:** ¿tiene sentido? Sí. Después de una E (expresión completa) puede venir `$` (fin) o `)` (cuando la E está entre paréntesis). Después de un factor `F` puede venir `*` (multiplicación), `+` (suma), `)` o `$`. Todo cuadra.

### 4.8. Trampas habituales con SIGUIENTES

1. **Olvidar el paso 0 ($ en SIGUIENTES del inicial).** Es *el* olvido más común. **Siempre** empiezas con `SIGUIENTES(S) = {$}`.

2. **Confundir Regla 1 y Regla 2.** Regla 1 usa **CABECERAS de β** (lo que está a la derecha). Regla 2 usa **SIGUIENTES de B** (el auxiliar de la regla entera). Son cosas distintas.

3. **No aplicar Regla 2 cuando β deriva a ε.** Si β puede desaparecer, **A queda efectivamente al final** de la regla, y entonces SIGUIENTES(B) se propaga a SIGUIENTES(A). Es fácil perder esto si no compruebas si ε está en las cabeceras de β.

4. **Meter ε en SIGUIENTES.** **Nunca** hay ε en SIGUIENTES. Es un conjunto de terminales reales y $. Por eso la Regla 1 dice "CABECERAS(β) **- {ε}**". Quita el ε antes de meter.

5. **No iterar hasta punto fijo.** Una sola pasada casi nunca basta cuando hay mutua recursión o propagación. Tienes que repetir el ciclo completo hasta que una pasada no cambie nada.

6. **Confundir $ con "fin de palabra" dentro de las cabeceras.** $ nunca está en CABECERAS. Solo en SIGUIENTES.

---

## 5. Construcción de la TASP

### 5.1. La analogía

La TASP (**Tabla de Análisis Sintáctico Predictivo**, a veces la ves como PPT: "Predictive Parsing Table") es literalmente **un mapa de decisiones**. Filas = auxiliares. Columnas = terminales (más $). Cada casilla te dice: "si estás intentando expandir este auxiliar **y** el siguiente símbolo de entrada es esta columna, **aplica esta regla**".

Piensa en la tabla como un sudoku: la llenas siguiendo dos reglas mecánicas y al final, si una casilla tiene dos valores distintos, te han colado un sudoku mal planteado (no es LL(1)).

### 5.2. Las dos reglas de llenado

Asumimos que ya tienes calculadas todas las CABECERAS y todos los SIGUIENTES.

**Regla R1: "si hay contenido, usa CABECERAS".**

Para **cada** regla `A → α` con `α ≠ ε`:
- Para cada terminal `a ∈ CABECERAS(α) - {ε}`:
- Escribe `A → α` en la casilla `TASP[A, a]`.

Tradúcelo: si ves el auxiliar `A` en la pila y en la entrada ves `a`, y `a` es un posible primer símbolo de `α`, entonces debes aplicar `A → α`. Porque, por definición, es coherente empezar a "desplegar" α y encontrarte con `a`.

**Regla R2: "si se puede vaciar, usa SIGUIENTES".**

Para **cada** regla `A → α` donde `α ⇒* ε` (puede derivar a la cadena vacía, incluyendo el caso `α = ε`):
- Para cada terminal `a ∈ SIGUIENTES(A)` (que incluye `$` si aplica):
- Escribe `A → α` en la casilla `TASP[A, a]`.

Tradúcelo: si el auxiliar `A` puede esfumarse (convertirse en ε), entonces debes escribir esa regla de desaparición en todas las columnas donde pueda aparecer el símbolo que sigue a `A`. Porque si estás expandiendo `A` y el siguiente símbolo no se puede producir a partir de `A` sino que es un "símbolo de los que vienen después de A", lo que toca es hacer desaparecer `A` y seguir con el siguiente.

**Lo que sobra: casillas vacías.** Cualquier casilla que no haya recibido nada con R1 ni R2 queda **vacía**, y representa "ERROR" en tiempo de parsing.

### 5.3. Justificación intuitiva (para que no sea magia)

- **¿Por qué R1 usa CABECERAS?** Porque si estás a punto de producir algo a partir de α, ese "algo" empieza por uno de los símbolos de CABECERAS(α). Así que si ves ese símbolo en la entrada, la única regla coherente es la que te lleva a α.

- **¿Por qué R2 usa SIGUIENTES?** Porque si α puede desaparecer, el siguiente símbolo que veas **no va a ser de α** (α desapareció). Va a ser el símbolo que venga justo después de A en la forma sentencial, y eso es precisamente SIGUIENTES(A).

- **¿Por qué estas dos son las únicas reglas?** Porque son los dos únicos escenarios cuando el parser va a "gastar" una regla de A: o bien A produce algo real (y ese algo empieza con un CABECERAS), o bien A desaparece (y lo que ves es un SIGUIENTES). No hay tercer caso.

### 5.4. Ejemplo mínimo

Gramática:
```
S → A B
A → a | ε
B → b
```

**CABECERAS:**
- `CABECERAS(a) = {a}`, `CABECERAS(ε) = {ε}`. → `CABECERAS(A) = {a, ε}`.
- `CABECERAS(B) = {b}`.
- `CABECERAS(S) = CABECERAS(AB)`. A tiene ε → concatenamos con B. → `{a} ∪ {b} = {a, b}`.

**SIGUIENTES:**
- Paso 0: `SIGUIENTES(S) = {$}`.
- Regla `S → AB`:
  - Para A: β=B. Regla 1: CABECERAS(B)-{ε}={b} → `SIGUIENTES(A) = {b}`. Regla 2: B no deriva a ε, no aplica.
  - Para B (al final): Regla 2. `SIGUIENTES(S) → SIGUIENTES(B)`. → `SIGUIENTES(B) = {$}`.
- Regla `A → a`, `A → ε`, `B → b`: nada que propagar.

**Tabla resumen:**
```
          CABECERAS    SIGUIENTES
S         {a, b}       {$}
A         {a, ε}       {b}
B         {b}          {$}
```

**TASP:**

Filas = S, A, B. Columnas = a, b, $.

Regla por regla:
- `S → A B`: α=AB, no es ε. CABECERAS(AB)-{ε} = {a, b}. Meter en `TASP[S, a]` y `TASP[S, b]`. ¿α ⇒* ε? No (porque B siempre da `b`). No aplica R2.
- `A → a`: α=a, no es ε. CABECERAS(a)={a}. Meter en `TASP[A, a]`. No deriva a ε. Sin R2.
- `A → ε`: α=ε, sí deriva a ε. R2: SIGUIENTES(A)={b}. Meter `A→ε` en `TASP[A, b]`.
- `B → b`: α=b, no ε. CABECERAS={b}. Meter en `TASP[B, b]`. Sin R2.

Tabla resultante:
```
       |   a        b        $
-------+---------------------------
  S    |  S→AB    S→AB      -
  A    |  A→a     A→ε       -
  B    |   -      B→b       -
```

**¿Es LL(1)?** Mira cada casilla: tiene **a lo sumo una regla**. Sí, es LL(1).

### 5.5. Ejemplo grande trabajado: las expresiones aritméticas

Retomamos:
```
CABECERAS(E)  = { (, n }
CABECERAS(E') = { +, ε }
CABECERAS(T)  = { (, n }
CABECERAS(T') = { *, ε }
CABECERAS(F)  = { (, n }

SIGUIENTES(E)  = { $, ) }
SIGUIENTES(E') = { $, ) }
SIGUIENTES(T)  = { +, $, ) }
SIGUIENTES(T') = { +, $, ) }
SIGUIENTES(F)  = { *, +, $, ) }
```

Reglas numeradas:
```
(1)  E  → T E'
(2)  E' → + T E'
(3)  E' → ε
(4)  T  → F T'
(5)  T' → * F T'
(6)  T' → ε
(7)  F  → ( E )
(8)  F  → n
```

**Llenando con R1 (CABECERAS):**

- (1) E → TE'. CABECERAS(TE') = `{(, n}` (ya lo calculamos). Meter `E→TE'` en `TASP[E, (]` y `TASP[E, n]`.
- (2) E' → +TE'. CABECERAS(+TE') = `{+}`. Meter `E'→+TE'` en `TASP[E', +]`.
- (3) E' → ε. α=ε, salta a R2.
- (4) T → FT'. CABECERAS = `{(, n}`. Meter en `TASP[T, (]`, `TASP[T, n]`.
- (5) T' → *FT'. CABECERAS = `{*}`. Meter en `TASP[T', *]`.
- (6) T' → ε. Salta a R2.
- (7) F → (E). CABECERAS = `{(}`. Meter en `TASP[F, (]`.
- (8) F → n. CABECERAS = `{n}`. Meter en `TASP[F, n]`.

**Llenando con R2 (SIGUIENTES) — solo para reglas que derivan a ε:**

- (3) E' → ε. SIGUIENTES(E') = `{$, )}`. Meter `E'→ε` en `TASP[E', $]` y `TASP[E', )]`.
- (6) T' → ε. SIGUIENTES(T') = `{+, $, )}`. Meter `T'→ε` en `TASP[T', +]`, `TASP[T', $]`, `TASP[T', )]`.

**Tabla completa:**

```
      |    n         (          )         *         +         $
------+------------------------------------------------------------
 E    |  E→TE'     E→TE'        -         -         -         -
 E'   |    -         -        E'→ε        -      E'→+TE'    E'→ε
 T    |  T→FT'     T→FT'        -         -         -         -
 T'   |    -         -        T'→ε     T'→*FT'    T'→ε      T'→ε
 F    |  F→n      F→(E)         -         -         -         -
```

**¿Es LL(1)?** Mira cada casilla. Máximo una regla por casilla. **Sí, es LL(1)**. Esta gramática es el ejemplo canónico precisamente porque es LL(1) y no trivial (hay ε, hay recursión derecha, hay paréntesis).

---

## 6. Criterio LL(1): dos formas (y son equivalentes)

### 6.1. Forma operacional (la que usarás siempre en el examen)

> **Una gramática es LL(1) si y solo si su TASP no tiene conflictos**, es decir, **ninguna casilla contiene más de una regla**.

Eso es. Construyes la tabla, la miras, y si ves una casilla con dos reglas, **no es LL(1)**. Si todas tienen 0 o 1 reglas, **sí es LL(1)**.

**Protocolo en el examen:** calcular CABECERAS, calcular SIGUIENTES, rellenar TASP, mirar si hay conflictos. Si hay, subrayar la casilla y decir "No es LL(1)". Si no, decir "Es LL(1)". Punto.

### 6.2. Forma formal (la del PDF, para cuando te lo pidan justificar)

Una gramática es LL(1) si y solo si, para **cada** par de reglas distintas del mismo auxiliar `A → α` y `A → β`, se cumplen simultáneamente:

1. **`CABECERAS(α) ∩ CABECERAS(β) = ∅`** — es decir, los conjuntos de posibles primeros símbolos de las dos alternativas no se solapan. Si se solapan, al ver un símbolo de ese solape el parser no sabría cuál elegir.

2. **Si `β ⇒* ε`**, entonces `CABECERAS(α) ∩ SIGUIENTES(A) = ∅`. (Y simétricamente si α puede ser ε.) — es decir, la regla "no-vacía" α no puede empezar con un símbolo que también pueda seguir a A, porque entonces al ver ese símbolo el parser dudaría entre "aplicar α" o "aplicar la otra regla y hacer desaparecer A".

(Como mucho una de las dos reglas puede derivar a ε; si las dos derivan a ε, claramente hay conflicto trivial.)

### 6.3. ¿Por qué son equivalentes?

Porque las reglas R1 y R2 de construcción de la TASP implementan exactamente esas dos condiciones:

- Si CABECERAS(α) y CABECERAS(β) se solapan en un símbolo `a`, ambas reglas se escriben en la casilla `TASP[A, a]` por R1 → **conflicto**.
- Si β deriva a ε y CABECERAS(α) ∩ SIGUIENTES(A) tiene un símbolo `a`, entonces R1 mete `A→α` en `TASP[A, a]` y R2 mete `A→β` en `TASP[A, a]` → **conflicto**.

Así que "no hay conflictos en la TASP" ≡ "se cumplen las dos condiciones formales".

### 6.4. Ejemplo de conflicto flagrante

Gramática:
```
S → a B
S → a C
B → b
C → c
```

CABECERAS(aB) = {a}. CABECERAS(aC) = {a}. Intersectan en {a}. **No es LL(1)**. (Se arregla factorizando: `S → a R; R → B | C`.)

TASP fallida:
```
      |   a              b      c
------+------------------------------
  S   |  S→aB | S→aC    -      -      ← dos reglas en la misma casilla
  B   |   -             B→b    -
  C   |   -             -      C→c
```

---

## 7. Las tres causas de no-LL(1) (mini-bestiario)

Hay tres gramáticas "canónicas" mala-malas que vas a reconocer al instante. Te las cuento para que si caen en el examen las detectes en 10 segundos.

### 7.1. Ambigüedad (el if-then-else)

```
S → if c then S
  | if c then S else S
  | o
```

Prueba a derivar `if c then if c then o else o`. Hay **dos árboles**:
- El `else` va con el `if` **interior**.
- El `else` va con el `if` **exterior**.

Como la misma cadena tiene dos derivaciones diferentes, la gramática es ambigua. Y cualquier gramática ambigua **no es LL(1)** (ni tampoco LR, de hecho).

Si intentas construir la TASP (versión reescrita sin ambigüedad léxica pero aún ambigua):
```
Numerando:
(1) S → if c then S R
(2) S → o
(3) R → else S
(4) R → ε

CABECERAS(S) = {if, o}, CABECERAS(R) = {else, ε}
SIGUIENTES(R) = ... incluye "else" y "$".

R1 para (3) R → else S: TASP[R, else] = R→else S
R2 para (4) R → ε: SIGUIENTES(R) incluye else → TASP[R, else] = R→ε

→ CONFLICTO en TASP[R, else]. No es LL(1).
```

**Cómo se diagnostica rápido:** si al calcular la tabla ves una casilla con dos reglas, mira si una es una regla-ε y la otra es de tipo "else". Es el clásico.

**Cómo se resuelve:** ligando el `else` al `if` más cercano mediante una regla adicional... o directamente admitiendo que este lenguaje no se puede describir con una gramática LL(1) no-ambigua (y casi todos los lenguajes reales usan un "hack" pragmático en el parser).

### 7.2. Recursión izquierda

```
E → E + n | n
```

Intenta construir `n + n + n`. CABECERAS(E+n) = CABECERAS(E) (porque empieza por E) = ... cíclico. Aun ignorando eso: al derivar `E ⇒ E + n`, el auxiliar E aparece a la izquierda otra vez. El parser entra en bucle infinito intentando expandir E.

**Cómo se diagnostica:** si ves una regla `A → A α | ...`, es recursión izquierda directa. Listo.

**Cómo se resuelve:** Tema 3.1, sección 7. Eliminas la recursión izquierda:
```
E  → n E'
E' → + n E' | ε
```
Ahora sí es LL(1).

### 7.3. Prefijos comunes (falta de factorización)

```
S → a B
S → a C
```

CABECERAS(aB) = {a}, CABECERAS(aC) = {a}. Conflicto en `TASP[S, a]`.

**Cómo se diagnostica:** dos reglas del mismo auxiliar que empiezan exactamente con el mismo terminal (o con el mismo auxiliar cuya CABECERA se solapa).

**Cómo se resuelve:** factorizando (Tema 3.1, sección 8):
```
S → a R
R → B | C
```

### 7.4. Tabla resumen de causas de no-LL(1)

```
Causa                     Síntoma en la TASP                   Se arregla con (Tema 3.1)
------------------------- ------------------------------------ -------------------------
Ambigüedad                Conflicto R1/R2 o R2/R2 profundo     (No siempre se puede)
Recursión izquierda       Conflictos masivos / CAB infinitas   Eliminación rec. izq.
Prefijos comunes          Conflicto R1/R1 (dos CABECERAS)      Factorización por la izq.
Conflicto "sutil"         Conflicto R1/R2 puntual              (Depende; a veces no hay)
```

**El cuarto caso — el "sutil" — es importante**. Hay gramáticas que no tienen los tres vicios obvios (no son ambiguas, no son recursivas a la izquierda, están factorizadas) y aun así no son LL(1). Típicamente porque CABECERAS(α) ∩ SIGUIENTES(A) ≠ ∅ para alguna regla que pueda ser ε. La **única** manera segura de saber si una gramática es LL(1) es **construir la TASP y mirar**.

---

## 8. El parser en acción

Ya tenemos la tabla. Ahora, **¿cómo se usa?**. Hay dos modalidades: recursiva y no recursiva.

### 8.1. Parser recursivo descendente

**La idea:** escribimos **un procedimiento por cada auxiliar**. Dentro del procedimiento, miramos el `lookahead` y, según el valor, hacemos una cosa u otra: o bien llamamos a otros procedimientos, o bien "pareamos" (consumimos) un terminal.

Necesitamos también un procedimiento auxiliar `match`:

```
procedure match(t: Token)
begin
  if lookahead = t then
    lookahead := next_token()      -- pedir siguiente token al léxico
  else
    error("esperaba " + t + ", encontré " + lookahead)
end
```

Y luego, para cada auxiliar, un procedimiento que mira el lookahead y decide qué rama seguir (según la TASP).

**Ejemplo con las expresiones aritméticas:**

```pseudocódigo
procedure E
  if lookahead ∈ { '(', n } then
    T                    -- expandir T
    E'                   -- expandir E'
  else
    error
end

procedure E'
  if lookahead = '+' then
    match('+')           -- consumir el +
    T                    -- expandir T
    E'                   -- expandir E' (recursivamente)
  else if lookahead ∈ { ')', '$' } then
    -- aplicamos E' → ε: no hacemos nada
    skip
  else
    error
end

procedure T
  if lookahead ∈ { '(', n } then
    F
    T'
  else
    error
end

procedure T'
  if lookahead = '*' then
    match('*')
    F
    T'
  else if lookahead ∈ { '+', ')', '$' } then
    -- aplicamos T' → ε
    skip
  else
    error
end

procedure F
  if lookahead = '(' then
    match('(')
    E
    match(')')
  else if lookahead = n then
    match(n)
  else
    error
end
```

**Observa dos cosas**:

1. Cada `if lookahead ∈ { ... }` corresponde **exactamente** a una fila de la TASP. Es decir, las "clases" de lookahead son las columnas donde esa fila tiene una regla, y la acción dentro del if es "aplicar esa regla".

2. Las reglas `X → ε` se traducen en "no hacer nada" (literalmente un `skip`). Pero **solo cuando** el lookahead es un símbolo de SIGUIENTES(X).

**Punto de entrada del parser:**

```pseudocódigo
parser()
  lookahead := next_token()
  E                          -- empezamos por el símbolo inicial
  if lookahead ≠ $ then
    error("sobran símbolos")
  else
    accept
end
```

### 8.2. Parser no recursivo (con pila + TASP)

**La idea:** en vez de usar el stack de llamadas del lenguaje de programación (la recursión), usamos **una pila explícita** donde metemos los símbolos que aún no hemos procesado. Los símbolos pueden ser terminales (que toca parear con la entrada) o auxiliares (que toca expandir con la TASP).

**El invariante:** en todo momento, la pila contiene "lo que nos queda por producir" (leído de arriba a abajo).

**El bucle principal:**

```pseudocódigo
parser_no_recursivo()
  empujar $ en la pila            -- marcador de fin
  empujar S en la pila            -- símbolo inicial
  lookahead := next_token()

  loop
    top := cima de la pila
    if top = $ and lookahead = $ then
      accept; return
    else if top es terminal then
      if top = lookahead then
        pop (descartar cima)
        lookahead := next_token()
      else
        error
    else  -- top es auxiliar
      regla := TASP[top, lookahead]
      if regla = vacío then
        error
      else  -- regla es algo como X → α
        pop (descartar cima X)
        empujar α en la pila AL REVÉS (para que el primer símbolo de α quede arriba)
        -- si α = ε, no se empuja nada
  end
end
```

**La parte delicada:** cuando expandes `X → Y₁ Y₂ Y₃` tienes que meter `Y₃`, luego `Y₂`, luego `Y₁` en la pila, porque queremos que `Y₁` (el primero de la cadena) quede **arriba del todo** para procesarlo a continuación. Si lo haces al revés, procesas todo en orden contrario y revientas.

### 8.3. Traza completa de `n + n * n`

Ahora la prueba de fuego: analizar la entrada `n + n * n $` con la TASP de las expresiones aritméticas.

**TASP recordatorio:**
```
      |    n         (          )         *         +         $
------+------------------------------------------------------------
 E    |  E→TE'     E→TE'        -         -         -         -
 E'   |    -         -        E'→ε        -      E'→+TE'    E'→ε
 T    |  T→FT'     T→FT'        -         -         -         -
 T'   |    -         -        T'→ε     T'→*FT'    T'→ε      T'→ε
 F    |  F→n      F→(E)         -         -         -         -
```

Empezamos con `Pila = [E, $]` (E arriba), `Entrada = n + n * n $`.

```
 Paso | Pila (arriba→abajo) | Entrada pendiente | Acción
------+---------------------+-------------------+---------------------------
  1   | E $                 | n + n * n $       | TASP[E,n]=E→TE'; pop E, push E'T
  2   | T E' $              | n + n * n $       | TASP[T,n]=T→FT'; pop T, push T'F
  3   | F T' E' $           | n + n * n $       | TASP[F,n]=F→n; pop F, push n
  4   | n T' E' $           | n + n * n $       | top=n=lookahead; match; pop n
  5   | T' E' $             | + n * n $         | TASP[T',+]=T'→ε; pop T'
  6   | E' $                | + n * n $         | TASP[E',+]=E'→+TE'; pop E', push E'T+
  7   | + T E' $            | + n * n $         | top=+=lookahead; match; pop +
  8   | T E' $              | n * n $           | TASP[T,n]=T→FT'; pop, push T'F
  9   | F T' E' $           | n * n $           | TASP[F,n]=F→n; pop, push n
 10   | n T' E' $           | n * n $           | match n
 11   | T' E' $             | * n $             | TASP[T',*]=T'→*FT'; pop, push T'F*
 12   | * F T' E' $         | * n $             | match *
 13   | F T' E' $           | n $               | TASP[F,n]=F→n; pop, push n
 14   | n T' E' $           | n $               | match n
 15   | T' E' $             | $                 | TASP[T',$]=T'→ε; pop T'
 16   | E' $                | $                 | TASP[E',$]=E'→ε; pop E'
 17   | $                   | $                 | top=$=lookahead; ACCEPT
```

**Verificación**: la cadena `n + n * n` sí es una expresión aritmética válida según la gramática, y el parser la ha aceptado. Si repites este ejercicio con `n + n *` (incompleta) o `+ n` (empieza mal), verás que hay un paso donde el lookahead no coincide con el top y lanza error.

**Observación importante:** la secuencia de reglas que vas aplicando (`E→TE'`, `T→FT'`, `F→n`, `T'→ε`, `E'→+TE'`, ...) es exactamente **la derivación por la izquierda** de la cadena. Por eso LL(1) significa "leftmost derivation": el parser **produce** la derivación por la izquierda mientras lee la entrada.

### 8.4. Trampas habituales al trazar el parser

1. **Empujar al revés mal**. Es el error número 1. Si la regla es `X → ABC`, en la pila metes primero C, luego B, luego A, para que A quede arriba. Si tu pila crece hacia abajo en el papel, escribe `A B C $` con A a la izquierda (el frente es la izquierda).

2. **Olvidar el `$` inicial**. La pila arranca con `$` y encima el símbolo inicial. Sin `$`, no sabrás cuándo parar.

3. **Consumir el lookahead al aplicar una regla**. ¡NO! El lookahead se consume **solo** al aplicar `match` (cuando la cima es un terminal y coincide). Expandir un auxiliar no consume nada de entrada.

4. **Aplicar una regla-ε no haciendo nada con la pila**. No: **sí** haces algo: hacer `pop` de la cima. La regla `X → ε` significa "X se va sin producir nada", por lo que se desapila X y no se empuja nada.

5. **No detectar el error rápido**. Si la casilla TASP está vacía o el terminal no coincide con el lookahead, es **error inmediato**. No intentes "probar" nada.

---

## 9. Pipeline completo trabajado (gramática de cero a traza)

Aquí es donde **sudas boli**. Vas a ver todo el proceso de cero con una gramática inventada pequeña. Si sigues este pipeline y lo reproduces a mano, el examen es un paseo.

**Gramática de partida:**
```
(1) S → A B
(2) A → a A b
(3) A → ε
(4) B → c B
(5) B → d
```

Esta gramática genera cadenas del tipo `aⁿ bⁿ c* d` (n ≥ 0 de `a`s seguidos, matcheando con `b`s, y luego un número de `c`s terminando en `d`). Ejemplo válido: `aabbcd`.

### 9.1. Paso 1: CABECERAS

**Iteración 1:**

- `A`: reglas `A → a A b` y `A → ε`.
  - `CABECERAS(aAb) = {a}` (primera cosa es terminal).
  - `CABECERAS(ε) = {ε}`.
  - Unión: `CABECERAS(A) = {a, ε}`.

- `B`: reglas `B → c B` y `B → d`.
  - `CABECERAS(cB) = {c}`.
  - `CABECERAS(d) = {d}`.
  - Unión: `CABECERAS(B) = {c, d}`.

- `S`: regla `S → A B`.
  - `CABECERAS(AB)`. A tiene ε, así que unimos con B.
  - `(CABECERAS(A) - {ε}) ∪ CABECERAS(B) = {a} ∪ {c, d} = {a, c, d}`.
  - `¿ε ∈ CABECERAS(S)?` Sólo si los dos pudieran ser ε. B nunca es ε (`B → cB | d`). No.
  - `CABECERAS(S) = {a, c, d}`.

**Iteración 2:** nada cambia. **Punto fijo.**

Tabla:
```
    CABECERAS
S   {a, c, d}
A   {a, ε}
B   {c, d}
```

### 9.2. Paso 2: SIGUIENTES

**Paso 0:** `SIGUIENTES(S) = {$}`. Los demás, vacíos.

**Iteración 1:**

Regla `(1) S → A B`:
- Para A: `β = B`. Regla 1: `CABECERAS(B) - {ε} = {c, d}`. → `SIGUIENTES(A) = {c, d}`.
  - Regla 2: ¿`B ⇒* ε?` No (ni `cB` ni `d` son ε). No aplica.
- Para B (al final de la regla): Regla 2. `SIGUIENTES(S) = {$}`. → `SIGUIENTES(B) = {$}`.

Regla `(2) A → a A b`:
- Para A (el de la derecha, el "interno"): `β = b`. Regla 1: `CABECERAS(b) - {ε} = {b}`. → añadir `{b}` a `SIGUIENTES(A)`. `SIGUIENTES(A) = {c, d, b}`.
  - Regla 2: ¿`b ⇒* ε?` No. No aplica.

Regla `(3) A → ε`, `(4) B → c B`, `(5) B → d`:
- (3) no tiene auxiliares a la derecha. Nada.
- (4): para B (al final): Regla 2. `SIGUIENTES(B) → SIGUIENTES(B)`. Nada nuevo (propagación a sí mismo).
- (5): nada.

**Iteración 2:**

Volvemos a pasar por todas las reglas viendo si hay cambios.

- `S → AB`: para A ya no añadimos nada nuevo (`{b, c, d}` ya está). Para B ya tiene `$`.
- `A → aAb`: para A (el de dentro) ya tiene `{b, c, d}`. Nada nuevo.
- Resto: nada.

**Punto fijo.**

Tabla final:
```
    CABECERAS   SIGUIENTES
S   {a, c, d}   {$}
A   {a, ε}      {b, c, d}
B   {c, d}      {$}
```

### 9.3. Paso 3: construir la TASP

Reglas numeradas (recordatorio):
```
(1) S → A B
(2) A → a A b
(3) A → ε
(4) B → c B
(5) B → d
```

Terminales: `a, b, c, d, $`.

**Aplicar R1 (CABECERAS):**

- (1) S → AB. CABECERAS(AB) - {ε} = {a, c, d}. Meter `S→AB` en `TASP[S, a]`, `TASP[S, c]`, `TASP[S, d]`.
- (2) A → aAb. CABECERAS(aAb) = {a}. Meter en `TASP[A, a]`.
- (3) A → ε. α=ε, salta a R2.
- (4) B → cB. CABECERAS = {c}. Meter en `TASP[B, c]`.
- (5) B → d. CABECERAS = {d}. Meter en `TASP[B, d]`.

**Aplicar R2 (SIGUIENTES) — solo reglas que derivan a ε:**

- (3) A → ε. SIGUIENTES(A) = {b, c, d}. Meter `A→ε` en `TASP[A, b]`, `TASP[A, c]`, `TASP[A, d]`.

**Tabla TASP:**

```
     |    a        b        c         d         $
-----+---------------------------------------------
  S  |  S→AB      -       S→AB       S→AB       -
  A  |  A→aAb    A→ε      A→ε        A→ε        -
  B  |    -       -       B→cB       B→d        -
```

### 9.4. Paso 4: ¿es LL(1)?

Revisa casilla por casilla. **Máximo una regla por casilla.** Sí es LL(1).

Vamos a comprobar intuitivamente: en la fila de A, cuando ves `a`, expandes con la regla "recursiva" (`aAb`). Cuando ves `b`, `c` o `d` (cosas que pueden venir después de A), haces que A se esfume (`A → ε`). No hay solapamiento en ninguna columna. Perfecto.

### 9.5. Paso 5: traza completa con `aabbcd`

Entrada: `a a b b c d $`. Pila inicial: `[S, $]` (S arriba).

```
Paso | Pila (arriba→abajo) | Entrada pendiente  | Acción
-----+---------------------+---------------------+------------------------------
 1   | S $                 | a a b b c d $       | TASP[S,a]=S→AB. pop S, push BA
 2   | A B $               | a a b b c d $       | TASP[A,a]=A→aAb. pop A, push bAa
 3   | a A b B $           | a a b b c d $       | top=a=lookahead. match. pop a
 4   | A b B $             | a b b c d $         | TASP[A,a]=A→aAb. pop, push bAa
 5   | a A b b B $         | a b b c d $         | match a
 6   | A b b B $           | b b c d $           | TASP[A,b]=A→ε. pop A
 7   | b b B $             | b b c d $           | match b
 8   | b B $               | b c d $             | match b
 9   | B $                 | c d $               | TASP[B,c]=B→cB. pop, push Bc
 10  | c B $               | c d $               | match c
 11  | B $                 | d $                 | TASP[B,d]=B→d. pop, push d
 12  | d $                 | d $                 | match d
 13  | $                   | $                   | ACCEPT
```

**¡Aceptada!** La cadena `aabbcd` es válida.

**Verificación intuitiva:** la cadena tiene 2 `a`s, luego 2 `b`s (matching n=2), luego 1 `c` y 1 `d`. Es exactamente lo que la gramática describe (`aⁿ bⁿ c* d` con n=2, una c, una d). Correcto.

### 9.6. Extra: prueba con una cadena inválida

Intenta tú solo analizar `a b c`. Deberías ver que en algún punto la pila no coincide con el lookahead y se lanza error. Spoiler: aplicas S→AB, luego A→aAb, matches `a`, luego A→ε (lookahead=`b`), luego match `b`, pero ahora toca B con lookahead `c` (OK), B→cB, match c, y luego... pila = `[B, $]`, entrada = `$`. TASP[B, $] = vacío → **ERROR**. La cadena `abc` no es aceptada (le falta la `d`).

---

## 10. Errores típicos en examen (el top 10)

Si evitas estos diez errores, tienes garantizado el aprobado del Problema 1:

1. **Olvidar que `$ ∈ SIGUIENTES(S)`** desde el paso 0. Esto arrastra errores en toda la tabla.

2. **Meter ε en SIGUIENTES**. NUNCA. SIGUIENTES contiene terminales reales y `$`, punto. Si ves ε en tu SIGUIENTES, lo tienes mal.

3. **Olvidar la propagación Regla-2 cuando β puede ser ε**. Si en `B → α A β` resulta que β puede desaparecer, tienes que propagar también SIGUIENTES(B) a SIGUIENTES(A). Esta regla se olvida muchísimo.

4. **Confundir CABECERAS con SIGUIENTES al rellenar la TASP**. R1 usa CABECERAS. R2 usa SIGUIENTES. No te líes.

5. **Aplicar R2 a una regla que no deriva a ε**. R2 solo aplica cuando `α ⇒* ε` (o directamente `α = ε`). Si la regla no puede desaparecer, no le apliques SIGUIENTES.

6. **No iterar hasta el punto fijo**. Calculas CABECERAS/SIGUIENTES en una pasada y ya, dando por terminado. Mal. Tienes que repetir pasadas hasta que una pasada completa no cambie nada.

7. **Empujar la pila al revés al trazar el parser**. Si la regla es `X → ABC`, empujas C, B, A (en ese orden) para que A quede arriba. Si tu convenio es distinto, **apúntalo al margen** para no liarte.

8. **Consumir lookahead al expandir un auxiliar**. NO. El lookahead solo se consume con `match` de terminales. Expandir un auxiliar solo cambia la pila, no la entrada.

9. **Declarar "es LL(1)" sin construir la TASP**. "No hay recursión izquierda ni prefijos comunes, luego es LL(1)": **FALSO**. La única forma de saberlo es construir la TASP y ver si hay conflictos. Puede haber conflictos "sutiles" (R1/R2) aunque no haya ninguno de los vicios clásicos.

10. **No escribir las reglas numeradas**. Cuando pones `S→TE'` en la TASP, es mejor poner `(1)` (o el número de regla). En el examen se ve más limpio y el corrector lo agradece.

**Bonus 11:** olvidar los paréntesis `)` al calcular SIGUIENTES de una gramática con paréntesis. Si hay una regla `F → (E)`, la `)` se mete en SIGUIENTES(E). Es un olvido clásico.

---

## 11. Cómo cae en el examen: protocolo de 15 minutos

El Problema 1 del Cuestionario 2 típicamente dice: "Dada la siguiente gramática, construye la TASP y razona si es LL(1). Analiza la cadena X."

**Protocolo para atacarlo en 15 minutos:**

**Minuto 0-1: Lectura y sanity check.**
- Lee la gramática entera.
- ¿Hay recursión izquierda obvia (`A → A α`)? Si sí, márcalo: **no es LL(1)** directamente. Termina con eso. (Pero ojo: a veces el enunciado te pide **primero** quitar la recursión izquierda, aplicar el Tema 3.1.)
- ¿Hay prefijos comunes obvios (`A → aB | aC`)? Si sí, tenderá a no ser LL(1).

**Minuto 1-3: CABECERAS.**
- Haz una tabla con todos los auxiliares arriba.
- Para cada uno, lista las reglas y calcula CABECERAS de cada parte derecha.
- Itera si hay mutua recursión.
- **Verifica ε**: un auxiliar solo tiene ε en CABECERAS si alguna alternativa es ε o todas sus partes pueden desaparecer.

**Minuto 3-7: SIGUIENTES.**
- Empieza con `SIGUIENTES(S) = {$}`.
- Ve regla por regla aplicando Regla 1 (cabeceras de β) y Regla 2 (siguientes del padre si β puede ser ε).
- Itera hasta punto fijo. Suelen bastar 2-3 iteraciones.

**Minuto 7-11: TASP.**
- Dibuja la cuadrícula con auxiliares en filas y terminales+$ en columnas.
- Para cada regla `A → α`:
  - Si `α ≠ ε`: mete la regla en `TASP[A, c]` para cada `c ∈ CABECERAS(α) - {ε}`.
  - Si `α ⇒* ε` (incluye `α = ε`): mete la regla en `TASP[A, c]` para cada `c ∈ SIGUIENTES(A)`.
- Marca con un círculo cualquier casilla con dos o más reglas: **ahí está el conflicto**.

**Minuto 11-12: Veredicto LL(1).**
- Si no hay conflictos: "Es LL(1)". Escríbelo bien grande.
- Si hay conflictos: "No es LL(1) porque en la casilla `TASP[X, y]` hay dos reglas (X → α y X → β), lo cual viola el criterio (los dos primeros símbolos de α y β coinciden en `y` / `y` está tanto en CABECERAS de una regla como en SIGUIENTES de X)".

**Minuto 12-15: Traza de la cadena.**
- Dibuja la tabla (pila, entrada, acción).
- Inicia con `[S, $]` y la cadena + `$`.
- Ejecuta paso a paso, marcando cada regla aplicada con su número de regla.
- Termina con ACCEPT o con ERROR (razonando cuál es el conflicto).

**Consejo táctico:** no intentes calcular TASP sin tener CABECERAS y SIGUIENTES delante. Escribe una tablita pequeña en una esquina con los cinco conjuntos resumidos y consulta esa. Ahorras 5 minutos fácil.

---

## 12. Checklist final

**Antes de cerrar esta guía y decir "listo", comprueba que puedes hacer todo esto sin mirar:**

- [ ] Explicar qué significa LL(1) letra a letra (L, L, 1).
- [ ] Definir CABECERAS de manera informal y formal.
- [ ] Calcular CABECERAS(α) para una concatenación `X₁ X₂ X₃` donde X₁ puede ser ε.
- [ ] Definir SIGUIENTES de manera informal y formal.
- [ ] Recordar que `SIGUIENTES(S) ⊇ {$}` desde el paso 0.
- [ ] Saber la diferencia entre Regla 1 y Regla 2 de SIGUIENTES.
- [ ] Iterar hasta el punto fijo en CABECERAS y SIGUIENTES.
- [ ] Construir la TASP con R1 y R2.
- [ ] Reconocer las tres causas de no-LL(1) con un vistazo.
- [ ] Saber que "no hay conflictos en la TASP" ⟺ "es LL(1)".
- [ ] Escribir el parser recursivo descendente a partir de la TASP (pseudocódigo).
- [ ] Trazar el parser no recursivo con pila sobre una cadena concreta.
- [ ] Explicar por qué `X → ε` hace "pop" sin empujar nada en la pila.
- [ ] Encontrar el error exacto en una cadena que el parser rechaza.
- [ ] Hacer el pipeline entero (CABECERAS → SIGUIENTES → TASP → LL(1)? → traza) para una gramática nueva en menos de 15 minutos.

Si tachas todo: tienes el Problema 1 ganado.

---

## 13. Glosario de notación

| Símbolo | Significado | Aparece en |
|---------|-------------|------------|
| **Σ_T** | Conjunto de **terminales** | Todo el tema |
| **Σ_N** | Conjunto de **auxiliares** (no-terminales) | Todo el tema |
| **S** | **Símbolo inicial** de la gramática | Todo el tema |
| **A, B, C, ...** (mayúsculas) | Auxiliares | Reglas |
| **a, b, c, ...** (minúsculas) | Terminales | Reglas |
| **α, β, γ** (letras griegas) | Formas sentenciales arbitrarias (mezcla de Σ_T y Σ_N) | Definiciones |
| **ε** (epsilon) | **Cadena vacía** | Reglas, cabeceras |
| **$** | **Marcador de fin de entrada**. Se añade al final de toda cadena | Siguientes, TASP |
| **⇒** | "Deriva en **un** paso" (aplicando una regla) | Definiciones |
| **⇒⁺** | "Deriva en **uno o más** pasos" | Definiciones |
| **⇒\*** | "Deriva en **cero o más** pasos" | Definiciones |
| **→** | "Produce", "se reescribe como" (operador de las reglas) | Reglas |
| **\|** | "O" entre alternativas de reglas (`A → a \| b`) | Reglas |
| **CABECERAS(α)** | (= **FIRST**) Conjunto de terminales con los que puede empezar α (o ε si α puede desaparecer) | Todo el tema |
| **SIGUIENTES(A)** | (= **FOLLOW**) Conjunto de terminales que pueden venir después de A en una forma sentencial (puede incluir $) | Todo el tema |
| **TASP** | Tabla de Análisis Sintáctico Predictivo. Fila=auxiliar, columna=terminal/$, celda=regla a aplicar | Construcción de tabla |
| **LL(1)** | Left-to-right, Leftmost derivation, 1 símbolo de lookahead | Criterio |
| **lookahead** | Siguiente símbolo de la entrada (1 token) | Parser |
| **match(t)** | Procedimiento del parser que consume un terminal `t` si coincide con el lookahead | Parser recursivo |
| **Pila** | Estructura donde el parser no recursivo guarda lo que falta por procesar | Parser no recursivo |

---

## 14. Último consejo

Esto es el tema que **más peso tiene en el examen** y es el **más mecánico** una vez lo has hecho 3-4 veces con gramáticas distintas. No es un tema de "entender el concepto profundo". Es un tema de **pipeline**: CABECERAS → SIGUIENTES → TASP → conflictos → traza. Haz el pipeline cinco veces con gramáticas de los ejercicios del profesor y lo vas a hacer en automático.

**Ejercicio fuerte recomendado** (está al final del PDF): diseñar la TASP para
```
S → A
A → B b | C d
B → a B | ε
C → c C | ε
```

Hazlo a mano, sin mirar, y compruébalo con la solución. Si lo clavas, puedes entrar al examen tranquilo.

**Un último recordatorio:** `$ ∈ SIGUIENTES(S)`. Siempre. Desde el minuto 1. No lo olvides.

---

> Si después de esto sigues perdido en algún punto, vuelve **al ejemplo de expresiones aritméticas** y reprodúcelo entero a mano. Es *el* ejemplo del curso y en él están condensados todos los casos (recursión a la derecha, reglas ε, paréntesis, SIGUIENTES propagándose hacia arriba). Si te sabes ese ejemplo de memoria, el 90% de los problemas del examen te los comes.

**¡Suerte en el examen!**
