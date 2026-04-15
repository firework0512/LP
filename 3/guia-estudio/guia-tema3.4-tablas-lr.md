# Guía de Estudio — Tema 3.4. Construcción de las tablas LR (versión "para tontos")

> Esta guía es para ti si **nunca** has entendido qué pinta el puntito en medio de una regla, si las tablas ACCIÓN/GOTO te dan pánico, y si cuando te dicen "demuestra que esta gramática es SLR(1)" te quedas mirando al infinito. Vamos paso a paso, con analogías tontas, dibujitos feos en ASCII y muchos ejemplos.

---

## 0. ¿De qué va esto? (la analogía del LEGO)

Imagínate que te dan una caja gigante de piezas de LEGO desordenadas y una **instrucción maestra** que dice: "con estas piezas se puede montar este coche". Tu trabajo es ir cogiendo piezas una a una e ir **pegándolas por abajo** formando sub-montajes, hasta que al final solo te quede un bloque enorme que sea el coche.

Eso es un **analizador sintáctico ascendente (bottom-up)**. El texto del programa fuente es la pila de piezas. Las **producciones** de la gramática son las reglas "con estas piezas se forma esto otro". Y el **árbol de derivación** es el coche de LEGO montado.

El problema es: en cada momento del montaje tienes **dos cosas que podrías hacer**:

1. **Desplazar (shift):** coger una pieza más de la caja y ponerla encima de tu pila.
2. **Reducir (reduce):** juntar las últimas piezas de tu pila en un sub-montaje nuevo (aplicar una regla al revés: `aAb → A`).

Si te equivocas al decidir, el coche no sale. Entonces... ¿cómo sabes **en cada paso** si toca shift o reduce, y qué regla exactamente?

Pues para eso sirve la **tabla LR**. Es tu "guía maestra de montaje": una chuleta enorme en forma de tabla donde, dado lo que tienes en la pila (representado como un **estado**) y el siguiente terminal que viene, te dice **exactamente** lo que toca hacer: "shift al estado 7", "reduce por la regla 3", "acepta" o "error".

Y este tema — el 3.4 — va de **cómo se fabrica esa tabla** a partir de la gramática. Ojo: en el examen (Problema 2 del Cuestionario 2) te piden **decidir si la gramática es LR(0) o SLR(1) sin construir la tabla**. Eso se hace mirando los **conflictos** que aparecen durante la fabricación. Por eso tenemos que entender la fabricación aunque no lleguemos a dibujar la tabla final.

**La filosofía del tema en tres frases:**

1. Vamos a construir un **autómata finito** (un grafo de estados con flechas) que "sigue" a la pila del analizador.
2. Cada estado de ese autómata es un **conjunto de ítems LR(0)** (reglas con un puntito, ahora lo vemos).
3. Si en algún estado aparece un lío del tipo "aquí podría shiftear o podría reducir y no sé con cuál", eso es un **conflicto**, y es lo que nos dice que la gramática **no** es LR(0).

---

## 1. Mapa del tema

Este es el plano del viaje. Léelo una vez y vuelve cuando te pierdas.

```
┌─────────────────────────────────────────────────────────────────┐
│  GRAMÁTICA    →    gramática aumentada  (S' → S)                │
│                                                                 │
│  ítems LR(0)  →    conjuntos de ítems   (cerr, ir_a)            │
│                                                                 │
│  conjuntos    →    colección canónica   I_0, I_1, ..., I_n      │
│                    ⇐  autómata característico                   │
│                                                                 │
│  colección    →    ¿hay conflictos SR / RR?                     │
│      │                                                          │
│      ├── NO  →  LR(0) ✔                                         │
│      └── SÍ  →  ¿los resuelvo con SIGUIENTES?                   │
│                  ├── SÍ →  SLR(1) ✔                             │
│                  └── NO →  probar LR(1) o LALR(1)               │
│                                                                 │
│  condiciones OK → rellenar tabla ACCIÓN / GOTO (shift, reduce,  │
│                   aceptar, error)                               │
└─────────────────────────────────────────────────────────────────┘
```

**Palabras clave que te van a machacar la cabeza** (y que vamos a desmitificar):

- **Ítem LR(0):** `[A → α · β]`. Una regla con un post-it en medio.
- **`cerr(I)`:** "cerradura" (closure). Completar un conjunto de ítems.
- **`ir_a(I, X)`:** "goto". Avanzar el post-it sobre el símbolo `X`.
- **Colección canónica:** el grafo de estados completo.
- **Conflicto SR (shift-reduce):** "no sé si comer otra letra o ya cerrar una regla".
- **Conflicto RR (reduce-reduce):** "sé que toca reducir, pero tengo dos reglas distintas que podrían valer".
- **ACCIÓN:** tabla de `s_j`, `r_k`, aceptar, error (para terminales).
- **GOTO:** tabla de a qué estado ir después de reducir (para no terminales).
- **SIGUIENTES (FOLLOW):** "qué terminales pueden aparecer justo después de un no terminal". Ya las viste en 3.2.
- **SLR(1):** LR(0) + el truco de mirar los SIGUIENTES para resolver conflictos.

---

## 2. Por qué LR y no LL

En el tema 3.2 y 3.3 viste los analizadores **LL(1) (descendentes predictivos)**. Eran los que miran una producción, ven el primer terminal, y "eligen" qué regla aplicar para expandir desde arriba. Funcionan bien con gramáticas **bien portadas**: sin recursión izquierda, factorizadas, sin ambigüedad.

El problema es que **muchas gramáticas reales**, sobre todo las de expresiones aritméticas, son **recursivas por la izquierda** de forma natural:

```
E → E + T | T
T → T * F | F
F → ( E ) | i
```

Y esa recursión izquierda **rompe LL(1)** (porque `E` derivaría a partir de `E`, hay que quitarla). La quitas, pero la gramática transformada ya **no se parece** a la original, y los árboles que produce son más raros.

**LR es más tolerante**: puede trabajar con esa gramática **tal cual**, sin necesidad de quitar la recursión izquierda.

### Tabla comparativa rápida

| propiedad                          | LL(1)                             | LR(0) / SLR(1) / LR(1) / LALR(1)      |
|------------------------------------|-----------------------------------|----------------------------------------|
| dirección del análisis             | de arriba abajo (top-down)       | de abajo arriba (bottom-up)           |
| ¿recursión izquierda permitida?   | **NO** (hay que eliminarla)       | **SÍ**                                 |
| ¿factorización por la izquierda?   | obligatoria                      | no hace falta                          |
| ¿ambigüedad?                       | imposible                         | imposible (también), pero la clase es más amplia |
| potencia                           | débil                             | más potente (LR(1) > LALR > SLR > LR(0) > LL(1)) |
| tabla                              | TASP (una entrada por celda)      | ACCIÓN + GOTO                          |
| decisión en cada paso              | mirar 1 terminal → predecir regla | mirar estado actual + 1 terminal → shift o reduce |
| complejidad al construir a mano    | baja                              | alta (hay que sacar el autómata)       |

**Analogía:** LL(1) es como un cocinero que **lee la receta de arriba abajo** y va diciendo "ahora toca cortar cebolla" antes incluso de ver la cebolla. LR es como uno que **mira los ingredientes que tiene en la mesa** y va decidiendo sobre la marcha qué sub-receta acaba de quedar lista para meter al horno.

### ¿Qué "tolera" LR que LL no?

1. **Recursión izquierda.** La más gorda. `E → E+T` es legal en LR.
2. **Prefijos comunes.** No hay que factorizar. `S → aAb | aBc` vale.
3. **Decisiones diferidas.** LR puede ver mucho más contexto (toda la pila) antes de decidir; LL solo mira 1 símbolo.

Lo que LR **no** tolera: ambigüedad y, en los niveles bajos (LR(0), SLR(1)), ciertos conflictos que las versiones más potentes (LR(1), LALR) sí aceptan.

---

## 3. Gramática aumentada — el "botón de STOP"

### La idea intuitiva

Imagínate que estás viendo una peli en el ordenador. Cuando llegas al final, **hace falta algo** que diga "ya, se acabó, cierra el reproductor". Si no, el reproductor se queda ahí esperando más fotogramas.

En una gramática pasa lo mismo. Cuando el analizador va montando el árbol y por fin reduce hasta el símbolo inicial `S`, necesita **una señal clara** de que el análisis ha terminado. Y esa señal la damos añadiendo una regla nueva **al principio**:

```
S' → S
```

Donde `S'` (léelo "ese prima" o "ese comilla") es un **símbolo nuevo** que nunca había aparecido antes, y `S` es el auxiliar inicial original. Esta regla dice: "el nuevo inicio es `S'`, y se reduce al antiguo `S`". La producción es la **número (0)**.

Cuando en algún estado aparezca el ítem `[S' → S ·]` (ya hemos reconocido `S` entero), esa es **la condición de aceptación**: si además el siguiente terminal es `$` (fin de entrada), hemos ganado.

### Definición formal del curso

Dada una gramática `G = (Σ_N, Σ_T, P, S)`, su **gramática aumentada** es:

```
G' = (Σ_N ∪ {S'}, Σ_T, P ∪ {S' → S}, S')
```

Y numeramos las producciones empezando por **(0): S' → S** y luego (1), (2), ...

### Analogía rápida

`S' → S` es como la **portada y contraportada** de un libro. Cuando el analizador está leyendo el libro, sabe que ha terminado porque ve la contraportada, no porque "se le acabe el papel". Le da un borde claro.

### Ejemplo

Gramática original:

```
(1) S → A
(2) S → A b
(3) A → a A
(4) A → a
```

Gramática aumentada:

```
(0) S' → S
(1) S → A
(2) S → A b
(3) A → a A
(4) A → a
```

### Trampa habitual

Mucha gente se olvida de aumentar la gramática y luego le faltan ítems en `I_0`. **Siempre** el primer paso, siempre.

---

## 4. Ítem LR(0) — la regla con el post-it

### La idea intuitiva

Un **ítem LR(0)** es una producción de la gramática con un **puntito** metido en alguna parte del consecuente. Ese puntito significa "hasta aquí ya he leído, me queda esto".

**Analogía:** imagínate que estás siguiendo una receta de cocina línea por línea. Un ítem LR(0) es esa misma receta con un **post-it** (o tu dedo) marcando por dónde vas.

```
Receta: "echa harina, luego azúcar, luego huevo, luego mezcla"

Ítem 1:   [ · harina  azúcar  huevo  mezcla ]   ← no he empezado
Ítem 2:   [ harina · azúcar  huevo  mezcla ]   ← ya eché la harina
Ítem 3:   [ harina   azúcar · huevo  mezcla ]   ← y el azúcar
Ítem 4:   [ harina   azúcar   huevo · mezcla ]   ← y el huevo, falta mezclar
Ítem 5:   [ harina   azúcar   huevo   mezcla · ] ← ya está, toca reducir
```

### Definición formal del curso

Sea `G'` una gramática aumentada. Un **ítem LR(0)** es un par `(A → α β, k)` donde `A → αβ ∈ P` es una producción y `0 ≤ k ≤ |αβ|` indica la posición del punto. Se escribe:

```
[A → α · β]
```

Donde `α` son los símbolos **ya vistos** y `β` los que **faltan por ver**.

**Tipos de ítem según la posición del punto:**

- **Ítem inicial** de una regla `A → γ`: `[A → · γ]` (el punto al principio).
- **Ítem completo** (o de **reducción**, o **final**): `[A → γ ·]` (el punto al final). Significa "ya puedo reducir por esta producción".
- **Ítem de desplazamiento**: `[A → α · a β]` con `a` terminal y α no vacía — puedo comer el terminal `a`.
- **Ítem de goto / expansión**: `[A → α · B β]` con `B` no terminal — tengo que bajar a analizar `B`.

### ¿Cuántos ítems genera una producción?

Una producción `A → X_1 X_2 ... X_n` genera exactamente **n + 1** ítems (un puntito en cada posición: antes de `X_1`, entre `X_1` y `X_2`, …, después de `X_n`).

Por ejemplo, `A → a b c` genera **4** ítems:

```
[A → · a b c]
[A → a · b c]
[A → a b · c]
[A → a b c ·]
```

### Caso especial: `A → ε`

Una producción vacía genera **un único ítem**:

```
[A → · ]
```

que es a la vez inicial **y** final (el punto no puede moverse porque no hay nada a la derecha). Es decir, `[A → ·]` significa "puedo reducir por `A → ε` ya mismo". **Ojo con esto**, que es fuente de conflictos.

### Nucleares vs. no nucleares

- **Nuclear (o *kernel*):** el ítem inicial `[S' → · S]` **más** todos los ítems con el punto **no al principio**.
- **No nuclear:** ítems con el punto **al principio** (excepto `[S' → · S]`), es decir, los que **se añaden por cerradura** (siguiente sección).

No lo pierdas de vista: esa distinción es la que permite **identificar** un estado por su núcleo (en LALR(1), por ejemplo, dos estados se fusionan si tienen el mismo núcleo).

### Trampas habituales

1. Confundir `[A → ·]` (regla vacía, ya reducible) con `[A → · a]` (regla que empieza por `a`, aún por leer). **El primero es final, el segundo es inicial.**
2. Pensar que `[A → α · β]` y `[A → α β ·]` son "casi iguales". **No**: el segundo permite reducir, el primero no.
3. Olvidar que `[S → · A]` y `[S → · A b]` son ítems **distintos** aunque empiecen igual.

---

## 5. `cerr(I)` — la operación cerradura

### La idea intuitiva — "el menú del restaurante"

Imagínate que vas a un restaurante y pides un "menú del día". El camarero te trae una **bandeja** con varios platos. Pero resulta que si pediste "menú" con "postre", hay que añadir también los postres disponibles; y si hay "bebida", añadir las bebidas; etc.

La **cerradura** de un conjunto de ítems funciona igual: si tienes un ítem con el puntito **justo antes de un no terminal** `B`, entonces para saber por dónde vas a seguir **necesitas añadir al conjunto todas las reglas de `B`** en su versión "empezando desde el principio" (con el punto a la izquierda del todo). Y lo haces **hasta que no cambie nada**.

### Definición formal del curso

Dado un conjunto `I` de ítems LR(0):

```
cerr(I) = el menor conjunto tal que:
  1) I ⊆ cerr(I)
  2) Si [A → α · B β] ∈ cerr(I) y B → γ ∈ P,
     entonces [B → · γ] ∈ cerr(I).
```

Es decir, **arranca** con los ítems que tenías, y mientras veas un ítem con el punto antes de un no terminal, **mete en el conjunto** todos los ítems iniciales de las producciones de ese no terminal. **Itera hasta que no cambie nada** (punto fijo).

### Algoritmo en cristiano

```
función cerr(I):
    resultado ← I
    cambió ← true
    mientras cambió:
        cambió ← false
        para cada ítem [A → α · B β] en resultado:
            para cada producción B → γ en P:
                si [B → · γ] no está en resultado:
                    añadir [B → · γ] a resultado
                    cambió ← true
    devolver resultado
```

### Ejemplo mínimo

Gramática aumentada:

```
(0) S' → S
(1) S → A b
(2) A → a
```

Calcular `cerr({[S' → · S]})`:

1. Arrancamos con `{[S' → · S]}`.
2. `[S' → · S]` tiene el punto antes de `S` (no terminal). Añadimos las versiones iniciales de las reglas de `S`: `[S → · A b]`.
3. `[S → · A b]` tiene el punto antes de `A` (no terminal). Añadimos las versiones iniciales de las reglas de `A`: `[A → · a]`.
4. `[A → · a]` tiene el punto antes de `a` (terminal). **No se añade nada.**
5. Nada más cambia. Terminamos.

Resultado:

```
cerr({[S' → · S]}) = {
    [S' → · S],
    [S  → · A b],
    [A  → · a]
}
```

### Ejemplo grande

Gramática aumentada (expresiones aritméticas, la clásica):

```
(0) E' → E
(1) E  → E + T
(2) E  → T
(3) T  → T * F
(4) T  → F
(5) F  → ( E )
(6) F  → i
```

Calcular `cerr({[E' → · E]})`:

1. Arranco con `{[E' → · E]}`.
2. Punto antes de `E` → añado `[E → · E + T]` y `[E → · T]`.
3. Ahora tengo `[E → · E + T]` y `[E → · T]`. El primero tiene el punto antes de `E`, pero las reglas de `E` ya están. El segundo tiene el punto antes de `T` → añado `[T → · T * F]` y `[T → · F]`.
4. `[T → · T * F]` tiene el punto antes de `T`, ya están. `[T → · F]` tiene el punto antes de `F` → añado `[F → · ( E )]` y `[F → · i]`.
5. Esos dos nuevos tienen el punto antes de `(` y de `i`, terminales, no se añade nada.
6. Bucle cerrado.

Resultado:

```
cerr({[E' → · E]}) = {
    [E' → · E],
    [E  → · E + T],
    [E  → · T],
    [T  → · T * F],
    [T  → · F],
    [F  → · ( E )],
    [F  → · i]
}
```

Fíjate: **7 ítems** para una sola "semilla". Eso es muy típico.

### Trampas habituales

1. **Olvidar iterar.** La cerradura es un **punto fijo**, no un paso. Si añades `[B → · γ]` y `γ` empieza por otro no terminal `C`, tienes que volver a mirar a ver si hay que añadir las de `C`. Repetir hasta estabilizar.
2. **Duplicar ítems.** Si ya tenías `[B → · γ]`, no lo metas dos veces. `cerr(I)` es un **conjunto**.
3. **Mover el punto.** `cerr` **no mueve puntos**. El punto solo se mueve con `ir_a`. La cerradura solo **añade** ítems iniciales.
4. **Añadir `[B → · γ]` cuando el punto está antes de un terminal.** Solo se expande cuando el símbolo tras el punto es **no terminal**.

---

## 6. `ir_a(I, X)` — avanzar el puntito

### La idea intuitiva

`ir_a(I, X)` es la operación "¿qué pasa si ahora leo el símbolo `X`?". Funciona en dos fases:

1. **Mueve el punto** sobre `X` en todos los ítems de `I` donde el punto esté antes de `X`.
2. **Cierra** el resultado con `cerr`.

**Analogía:** es como dar un paso hacia adelante en tu receta. Movías el dedo un hueco a la derecha, y entonces **redescubres** qué te queda por hacer, añadiendo las nuevas sub-tareas que surjan.

### Definición formal del curso

```
ir_a(I, X) = cerr( { [A → α X · β]  |  [A → α · X β] ∈ I } )
```

Léelo así: "tomar todos los ítems de `I` que tengan el punto justo antes de `X`, avanzar el punto sobre `X`, y hacer cerradura del resultado".

### Algoritmo en cristiano

```
función ir_a(I, X):
    J ← ∅
    para cada ítem [A → α · X β] en I:
        añadir [A → α X · β] a J
    devolver cerr(J)
```

Si `J` sale vacío, es que **desde `I` no se puede ir a ningún sitio leyendo `X`**: esa transición no existe.

### Ejemplo mínimo

Tomemos el `I_0` del ejemplo grande anterior:

```
I_0 = {
    [E' → · E],
    [E  → · E + T],
    [E  → · T],
    [T  → · T * F],
    [T  → · F],
    [F  → · ( E )],
    [F  → · i]
}
```

Calculemos `ir_a(I_0, E)`:

1. Ítems de `I_0` con el punto antes de `E`: `[E' → · E]` y `[E → · E + T]`.
2. Avanzamos el punto sobre `E`: obtenemos `[E' → E ·]` y `[E → E · + T]`.
3. Cerradura: `[E' → E ·]` tiene el punto al final, no hay que expandir. `[E → E · + T]` tiene el punto antes de `+`, que es terminal, tampoco se expande.
4. Resultado: `I_1 = { [E' → E ·], [E → E · + T] }`.

Ahora `ir_a(I_0, (`):

1. Ítems con el punto antes de `(`: solo `[F → · ( E )]`.
2. Avanzamos: `[F → ( · E )]`.
3. Cerradura: el punto está antes de `E`, no terminal → añadir reglas iniciales de `E`, luego las de `T`, luego las de `F`. Acabamos con:

```
ir_a(I_0, "(") = {
    [F → ( · E )],
    [E → · E + T],
    [E → · T],
    [T → · T * F],
    [T → · F],
    [F → · ( E )],
    [F → · i]
}
```

Fíjate que ese conjunto tiene ítems casi iguales a `I_0`, pero **no** es `I_0` porque el ítem "núcleo" es distinto (`[F → ( · E )]` en vez de `[E' → · E]`).

### Trampa habitual

**No confundir `ir_a(I, X)` con `cerr(I)`**. `cerr` no mueve puntos, solo añade. `ir_a` mueve y luego cierra.

---

## 7. Colección canónica de conjuntos de ítems LR(0)

### La idea intuitiva

Ahora repetimos `ir_a` como locos sobre **todos los símbolos posibles** hasta que no aparezcan estados nuevos. El grafo resultante es la **colección canónica**: los estados del autómata que maneja el parser.

**Analogía:** es como explorar un mapa. Arrancas en la casilla inicial, tiras en todas las direcciones (N, S, E, O) y apuntas las casillas nuevas. Luego tiras en todas las direcciones desde cada casilla nueva. Y así hasta que no descubras nada. El mapa lleno es la colección canónica.

### Algoritmo en cristiano

```
función colección_canónica(G'):
    I_0 ← cerr({[S' → · S]})
    C ← { I_0 }
    cambió ← true
    mientras cambió:
        cambió ← false
        para cada I en C:
            para cada símbolo X (terminal o no terminal):
                J ← ir_a(I, X)
                si J ≠ ∅ y J ∉ C:
                    añadir J a C
                    cambió ← true
    devolver C
```

Durante el proceso **apuntas las transiciones** `I → I'` con el símbolo `X`. Esas transiciones forman el autómata característico.

### Ejemplo paso a paso (gramática pequeña)

Vamos con una gramática sencillita de 2 producciones (más la aumentada):

```
(0) S' → S
(1) S  → A A
(2) A  → a A
(3) A  → b
```

#### Estado I_0

```
I_0 = cerr({[S' → · S]})
```

- `[S' → · S]` → expandir `S`: `[S → · A A]`.
- `[S → · A A]` → expandir `A`: `[A → · a A]`, `[A → · b]`.
- Los nuevos tienen el punto antes de terminales. Fin.

```
I_0 = {
    [S' → · S],
    [S  → · A A],
    [A  → · a A],
    [A  → · b]
}
```

Transiciones desde `I_0`:

- `ir_a(I_0, S)` → `I_1 = { [S' → S ·] }` (cerradura trivial).
- `ir_a(I_0, A)` → mueve punto en `[S → · A A]` → `[S → A · A]`. Cerradura: expandir `A` (punto antes de `A`) → añadir `[A → · a A]`, `[A → · b]`.

```
I_2 = {
    [S → A · A],
    [A → · a A],
    [A → · b]
}
```

- `ir_a(I_0, a)` → mueve punto en `[A → · a A]` → `[A → a · A]`. Cerradura: expandir `A` → añadir `[A → · a A]`, `[A → · b]`.

```
I_3 = {
    [A → a · A],
    [A → · a A],
    [A → · b]
}
```

- `ir_a(I_0, b)` → mueve punto en `[A → · b]` → `[A → b ·]`.

```
I_4 = { [A → b ·] }
```

#### Estado I_1

`I_1 = { [S' → S ·] }`. Punto al final, no hay transiciones desde aquí. Es el estado de **aceptación**.

#### Estado I_2

```
I_2 = { [S → A · A], [A → · a A], [A → · b] }
```

- `ir_a(I_2, A)` → mueve `[S → A · A]` → `[S → A A ·]`. Cerradura: punto al final, no expande.

```
I_5 = { [S → A A ·] }
```

- `ir_a(I_2, a)` → mueve `[A → · a A]` → `[A → a · A]`. Cerradura: expandir `A`. Ya tenemos este conjunto — es **el mismo `I_3`**.
- `ir_a(I_2, b)` → mueve `[A → · b]` → `[A → b ·]`. Ya tenemos este conjunto — **el mismo `I_4`**.

#### Estado I_3

```
I_3 = { [A → a · A], [A → · a A], [A → · b] }
```

- `ir_a(I_3, A)` → mueve `[A → a · A]` → `[A → a A ·]`. Cerradura: trivial.

```
I_6 = { [A → a A ·] }
```

- `ir_a(I_3, a)` → mueve `[A → · a A]` → `[A → a · A]`. Cerradura: expande a `[A → · a A]`, `[A → · b]`. Resultado = **mismo `I_3`**. **Autolazo**: `I_3 → I_3` con `a`.
- `ir_a(I_3, b)` → `[A → b ·]`. **Mismo `I_4`**.

#### Estados I_4, I_5, I_6

Todos tienen un único ítem con el punto al final. Son **estados de reducción pura**, sin transiciones salientes.

#### Resumen en tabla

| estado | ítems                                        | transiciones              |
|--------|----------------------------------------------|---------------------------|
| `I_0`  | `S'→·S, S→·AA, A→·aA, A→·b`                  | `S→I_1, A→I_2, a→I_3, b→I_4` |
| `I_1`  | `S'→S·`                                      | — (aceptación)            |
| `I_2`  | `S→A·A, A→·aA, A→·b`                         | `A→I_5, a→I_3, b→I_4`     |
| `I_3`  | `A→a·A, A→·aA, A→·b`                         | `A→I_6, a→I_3, b→I_4`     |
| `I_4`  | `A→b·`                                       | —                         |
| `I_5`  | `S→AA·`                                      | —                         |
| `I_6`  | `A→aA·`                                      | —                         |

**La colección canónica tiene 7 estados.**

---

## 8. Autómata característico (ASCII)

Con los datos del apartado anterior, el **autómata característico** (el grafo de estados con flechas) queda así:

```
                    ┌────────────┐
                    │    I_0     │
                    │  S'→·S     │
                    │  S→·AA     │
                    │  A→·aA     │
                    │  A→·b      │
                    └────────────┘
                      │   │   │   │
                    S │ A │ a │ b │
                      v   v   v   v
                 ┌──────┐ ┌───────┐ ┌──────────┐ ┌────────┐
                 │ I_1  │ │  I_2  │ │   I_3    │ │  I_4   │
                 │S'→S· │ │S→A·A  │ │A→a·A     │ │A→b·    │
                 │(acc) │ │A→·aA  │ │A→·aA     │ │(red 3) │
                 │      │ │A→·b   │ │A→·b      │ │        │
                 └──────┘ └───────┘ └──────────┘ └────────┘
                             │ │ │     │ │ │
                           A │ │ │ b   │ │ │ b
                             │ a │     │ a │
                             v │ v     v │ v
                         ┌───────┐  ┌──────┐ │
                         │ I_5   │  │ I_6  │ │
                         │S→AA·  │  │A→aA· │ │
                         │(red 1)│  │(red 2)│
                         └───────┘  └──────┘ │
                                             │
                   (las flechas "a" y "b" desde I_2 y I_3
                    van a I_3 e I_4 respectivamente;
                    además I_3 tiene auto-lazo por "a")
```

(El ASCII es feo, pero la idea es clara: cada estado tiene flechas saliendo etiquetadas por los símbolos que lo llevan a otro estado.)

---

## 9. Construcción de la tabla LR(0) — ACCIÓN y GOTO

Una vez tienes la colección canónica y las transiciones, **rellenar la tabla es mecánico**. La tabla tiene:

- **Filas:** los estados `I_0, I_1, ..., I_n`.
- **Columnas ACCIÓN:** un terminal por columna, más `$`.
- **Columnas GOTO:** un no terminal por columna (salvo `S'`).

### Reglas de llenado (las 4 reglas santas)

Para cada estado `I_i`:

**R1 — Shift (desplazar):**
Si `[A → α · a β] ∈ I_i` con `a` terminal, y `ir_a(I_i, a) = I_j`:
`ACCIÓN[i, a] ← s_j` (shift al estado `j`).

**R2 — Reduce (reducir):**
Si `[A → α ·] ∈ I_i` (ítem final) y `A ≠ S'`, sea `k` el número de la producción `A → α`:
Para **todo** terminal `a` (incluyendo `$`): `ACCIÓN[i, a] ← r_k`.
(En LR(0) se pone en **todas** las columnas. En SLR(1) solo en las de `SIGUIENTES(A)`.)

**R3 — Aceptar:**
Si `[S' → S ·] ∈ I_i`:
`ACCIÓN[i, $] ← √` (aceptar).

**R4 — Goto:**
Si `ir_a(I_i, B) = I_j` con `B` no terminal:
`GOTO[i, B] ← j`.

**R5 — Error:**
Toda celda que quede vacía es `error`.

### ¿Qué es un "conflicto"?

Si al aplicar las reglas R1–R4 **dos reglas piden meter cosas distintas en la misma celda**, hay un **conflicto**:

- **Conflicto shift-reduce (SR):** una R1 dice `s_j` y una R2 dice `r_k` en la misma celda.
- **Conflicto reduce-reduce (RR):** dos R2 distintas (con `k ≠ k'`) en la misma celda.

Y **si hay conflictos, la gramática NO es LR(0)**.

### Ejemplo: tabla LR(0) del ejemplo anterior (`S → AA, A → aA | b`)

Primero, ¿hay conflictos? Revisamos estado por estado:

- `I_0, I_2, I_3`: solo ítems con el punto antes de algún símbolo (ninguno final). Sin conflictos.
- `I_1`: `[S' → S ·]` → acepta. Sin conflicto.
- `I_4, I_5, I_6`: un único ítem final cada uno. Sin conflicto.

**No hay conflictos** ⇒ la gramática es LR(0). Tabla:

|   | **a** | **b** | **$** | **S** | **A** |
|---|-------|-------|-------|-------|-------|
| 0 | s3    | s4    |       | 1     | 2     |
| 1 |       |       | √     |       |       |
| 2 | s3    | s4    |       |       | 5     |
| 3 | s3    | s4    |       |       | 6     |
| 4 | r3    | r3    | r3    |       |       |
| 5 | r1    | r1    | r1    |       |       |
| 6 | r2    | r2    | r2    |       |       |

(Donde `r_k` hace referencia a las producciones `(1) S→AA`, `(2) A→aA`, `(3) A→b`.)

---

## 10. Criterio LR(0) — Conflictos SR y RR sin dibujar la tabla

**Esta es la parte clave para el examen.** En el Problema 2 del Cuestionario 2, te piden decidir si una gramática es LR(0) **sin construir la tabla**. Y eso se hace **mirando solo los conjuntos de ítems**.

### Cómo detectar un conflicto SR mirando un `I_k`

Un conflicto SR aparece en `I_k` si hay **a la vez**:

1. Un **ítem final** `[B → β ·]` (alguno, el que sea, salvo `[S' → S ·]`).
2. Un **ítem de desplazamiento** `[A → α · a γ]` con `a` **terminal**.

Es decir: **en el mismo estado conviven "reducir por `B → β`" y "shiftear sobre el terminal `a`"**. La tabla no sabe cuál elegir.

**Ojo con `[S' → S ·]`:** este ítem es de **aceptación**, no de reducción en el sentido de `r_k`. Se queda tranquilo en su columna `$` y **no genera conflicto**.

### Cómo detectar un conflicto RR

Un conflicto RR aparece en `I_k` si hay **dos ítems finales distintos**:

```
[A → α ·]   y   [B → β ·]   con (A,α) ≠ (B,β)
```

(O incluso `[A → α ·]` y `[A → α' ·]` si son producciones distintas del mismo auxiliar.)

### Criterio LR(0)

**La gramática es LR(0) ⇔ ningún estado de la colección canónica tiene conflicto SR ni RR.**

### Ejemplo de gramática NO LR(0)

Gramática:

```
(0) S' → S
(1) S  → A
(2) S  → A b
(3) A  → a
```

Calculamos `I_0`:

```
I_0 = cerr({[S' → · S]})
    = { [S' → · S], [S → · A], [S → · A b], [A → · a] }
```

Transiciones:

- `ir_a(I_0, S) = { [S' → S ·] } = I_1` (aceptación).
- `ir_a(I_0, A) = { [S → A ·], [S → A · b] } = I_2`. **Ojo aquí.**
- `ir_a(I_0, a) = { [A → a ·] } = I_3`.

Examinamos `I_2 = { [S → A ·], [S → A · b] }`:

- `[S → A ·]`: ítem final → **reducir** por la producción (1).
- `[S → A · b]`: ítem de desplazamiento con el terminal `b` a continuación → **shiftear** sobre `b`.

⇒ **Conflicto SR en `I_2` sobre el terminal `b`**.

Por tanto, **esta gramática NO es LR(0)**.

### Ejemplo de gramática NO LR(0) con conflicto RR

```
(0) S' → S
(1) S  → A a
(2) S  → B a
(3) A  → c
(4) B  → c
```

El estado `I_k` que contenga `[A → c ·]` y `[B → c ·]` (al shiftear `c` desde `I_0`) tiene **dos ítems finales distintos** ⇒ **conflicto RR**. No es LR(0).

---

## 11. SLR(1) — la mejora con SIGUIENTES

### La idea intuitiva

LR(0) es **muy bruto**: cuando tiene un ítem final `[B → β ·]` en un estado, pone `r_k` en **todas** las columnas de ACCIÓN, sin mirar el lookahead. Eso provoca conflictos tontos.

**La mejora SLR(1)** dice: "vale, solo reducimos por `B → β` si el siguiente terminal pertenece a `SIGUIENTES(B)`". Si el siguiente terminal no podía aparecer detrás de un `B` en ninguna derivación, ¿para qué voy a reducir a `B` ahí?

**Analogía:** antes de meter un tornillo en un hueco, miras a ver **dónde** encaja ese tornillo según los planos. Si el plano dice "los tornillos `B` solo van en huecos que vienen seguidos de `$` o de `b`", pues no lo metas en un hueco que viene seguido de `a`.

### Definición formal

Para cada estado `I_i`:

- **R2 (SLR)**: Si `[A → α ·] ∈ I_i` (y `A ≠ S'`), sea `k` el número de la producción:
  Para todo `a ∈ SIGUIENTES(A)`: `ACCIÓN[i, a] ← r_k`.
- Las reglas R1 (shift), R3 (accept), R4 (goto), R5 (error) son iguales.

### Condiciones de resolución de conflictos con SIGUIENTES

**Conflicto SR en `I_k`:** `reduce A→α` vs `shift sobre terminal a`. Se resuelve en SLR(1) si:

```
a ∉ SIGUIENTES(A)
```

O equivalentemente, sea `X` el conjunto de terminales sobre los que se shiftea desde `I_k`:

```
SIGUIENTES(A) ∩ X = ∅
```

**Conflicto RR en `I_k`:** `reduce A→α` vs `reduce B→β`. Se resuelve en SLR(1) si:

```
SIGUIENTES(A) ∩ SIGUIENTES(B) = ∅
```

**Criterio SLR(1):** la gramática es SLR(1) ⇔ todos los conflictos LR(0) que aparezcan en su colección canónica se pueden resolver de esa manera con SIGUIENTES.

### Cómo hacer esto rápido en el examen

1. Identifica **los no terminales involucrados** en los conflictos.
2. Calcula **solo los SIGUIENTES de esos**. No pierdas tiempo calculando SIGUIENTES de todos los no terminales si no los vas a usar.
3. Para cada conflicto, haz **una intersección**:
   - SR: `SIGUIENTES(reducido) ∩ { terminal_shifteable }`.
   - RR: `SIGUIENTES(A) ∩ SIGUIENTES(B)`.
4. Si **todas** las intersecciones son vacías → **SLR(1)**. Si alguna no lo es → **no SLR(1)**.

### Trampa habitual

Olvidar `$` en los SIGUIENTES del símbolo inicial. El `$` forma parte de `SIGUIENTES(S)` **siempre** (por el paso 0 del algoritmo FOLLOW). Si omites `$`, puedes concluir incorrectamente que un conflicto se resuelve cuando en realidad no.

---

## 12. Ejemplo trabajado completo — la gramática del examen de práctica

Esta es **la gramática estrella** del Problema 2 del Cuestionario 2:

```
S → A | A b
A → a A | a
```

**Objetivo:**
- a) Determinar si es **LR(0)**.
- b) Determinar si es **SLR(1)**, evaluando **todos** los conflictos encontrados en (a).

Vamos paso a paso, despacio, y te explico por qué cada línea.

### Paso 1. Gramática aumentada y numeración

Añadimos `S' → S` como producción (0):

| nº  | producción |
|-----|------------|
| (0) | `S' → S`    |
| (1) | `S → A`     |
| (2) | `S → A b`   |
| (3) | `A → a A`   |
| (4) | `A → a`     |

### Paso 2. Construcción de la colección canónica

#### Estado I_0

```
I_0 = cerr({[S' → · S]})
```

Rastreamos la cerradura:

1. Arrancamos con `[S' → · S]`.
2. Punto antes de `S` (no terminal) → añadir las reglas iniciales de `S`: `[S → · A]`, `[S → · A b]`.
3. Los dos nuevos tienen el punto antes de `A` (no terminal) → añadir las reglas iniciales de `A`: `[A → · a A]`, `[A → · a]`.
4. Los nuevos tienen el punto antes de `a` (terminal) → no se añade nada.
5. Fin.

```
I_0 = {
    [S' → · S],
    [S  → · A],
    [S  → · A b],
    [A  → · a A],
    [A  → · a]
}
```

#### Transiciones desde I_0

Vamos símbolo a símbolo:

**`ir_a(I_0, S)`**: ítems con punto antes de `S` → solo `[S' → · S]`. Movemos el punto: `[S' → S ·]`. Cerradura: punto al final, no expande.

```
I_1 = { [S' → S ·] }
```

**`ir_a(I_0, A)`**: ítems con punto antes de `A` → `[S → · A]`, `[S → · A b]`. Movemos: `[S → A ·]`, `[S → A · b]`. Cerradura: `[S → A ·]` está al final, no expande; `[S → A · b]` tiene punto antes de `b` terminal, no expande.

```
I_2 = { [S → A ·], [S → A · b] }
```

**`ir_a(I_0, a)`**: ítems con punto antes de `a` → `[A → · a A]`, `[A → · a]`. Movemos: `[A → a · A]`, `[A → a ·]`. Cerradura: `[A → a · A]` tiene el punto antes de `A` → añadimos `[A → · a A]`, `[A → · a]`. El segundo (`[A → a ·]`) está al final. Fin.

```
I_3 = {
    [A → a · A],
    [A → a ·],
    [A → · a A],
    [A → · a]
}
```

#### Transiciones desde I_1

`I_1 = { [S' → S ·] }`. Único ítem, punto al final. **Sin transiciones salientes**. Es el estado de **aceptación**.

#### Transiciones desde I_2

`I_2 = { [S → A ·], [S → A · b] }`. Solo el segundo ítem puede avanzar (sobre `b`):

**`ir_a(I_2, b)`**: mueve `[S → A · b]` → `[S → A b ·]`. Cerradura trivial.

```
I_4 = { [S → A b ·] }
```

#### Transiciones desde I_3

`I_3` tiene dos ítems que pueden avanzar: uno sobre `A` y dos sobre `a`.

**`ir_a(I_3, A)`**: mueve `[A → a · A]` → `[A → a A ·]`. Cerradura trivial.

```
I_5 = { [A → a A ·] }
```

**`ir_a(I_3, a)`**: ítems con punto antes de `a` en `I_3`: `[A → · a A]`, `[A → · a]`. Movemos: `[A → a · A]`, `[A → a ·]`. Cerradura: `[A → a · A]` tiene punto antes de `A` → añadir `[A → · a A]`, `[A → · a]`. Resultado:

```
{ [A → a · A], [A → a ·], [A → · a A], [A → · a] } = I_3
```

**¡Es el mismo `I_3`!** Autolazo: `I_3 → I_3` etiquetado `a`.

#### Transiciones desde I_4 e I_5

Ambos tienen un único ítem con el punto al final. Sin transiciones.

### Paso 3. Resumen del autómata característico

| estado | ítems                                          | transiciones              |
|--------|------------------------------------------------|---------------------------|
| `I_0`  | `S'→·S, S→·A, S→·Ab, A→·aA, A→·a`              | `S→I_1, A→I_2, a→I_3`     |
| `I_1`  | `S'→S·`                                        | — (aceptación en `$`)     |
| `I_2`  | `S→A·, S→A·b`                                  | `b→I_4`                   |
| `I_3`  | `A→a·A, A→a·, A→·aA, A→·a`                     | `A→I_5, a→I_3` (autolazo) |
| `I_4`  | `S→Ab·`                                        | —                         |
| `I_5`  | `A→aA·`                                        | —                         |

**La colección canónica tiene 6 estados.**

En ASCII:

```
        ┌────────────────────────────┐
        │           I_0              │
        │  S'→·S                     │
        │  S →·A                     │
        │  S →·A b                   │
        │  A →·a A                   │
        │  A →·a                     │
        └────────────────────────────┘
             │        │        │
           S │      A │      a │
             v        v        v
        ┌────────┐ ┌──────────┐ ┌─────────────┐
        │  I_1   │ │   I_2    │ │     I_3     │
        │ S'→S·  │ │  S→A·    │ │  A→a·A      │
        │ (acc)  │ │  S→A·b   │ │  A→a·       │ <──┐
        └────────┘ └──────────┘ │  A→·a A     │    │
                        │       │  A→·a       │    │ a
                      b │       └─────────────┘    │
                        v              │ │         │
                   ┌─────────┐       A │ │ a ──────┘
                   │  I_4    │         v
                   │ S→Ab·   │    ┌─────────┐
                   └─────────┘    │   I_5   │
                                  │ A→aA·   │
                                  └─────────┘
```

### Paso 4. ¿Es LR(0)? — búsqueda de conflictos

Revisamos **cada** estado. Un estado tiene problemas si en él conviven un ítem final (punto al final) con otro ítem no-final.

- **`I_0`**: todos los ítems tienen el punto antes de algún símbolo. **Ningún ítem final**. **Sin conflicto.**
- **`I_1`**: único ítem `[S' → S ·]`, el de **aceptación**. No cuenta como reducción normal. **Sin conflicto.**
- **`I_2`**: conviven `[S → A ·]` (**final**, reducción por (1)) y `[S → A · b]` (**desplazamiento** sobre el terminal `b`). ⇒ **Conflicto 1: SR en `I_2` sobre `b`**.
- **`I_3`**: conviven `[A → a ·]` (**final**, reducción por (4)), `[A → a · A]` (goto sobre `A`, **no cuenta** porque `A` es no terminal), `[A → · a A]` y `[A → · a]` (**desplazamiento** sobre el terminal `a`). ⇒ **Conflicto 2: SR en `I_3` sobre `a`**.
- **`I_4`**: único ítem `[S → A b ·]`. **Sin conflicto.**
- **`I_5`**: único ítem `[A → a A ·]`. **Sin conflicto.**

Tenemos **dos conflictos SR**: uno en `I_2` sobre `b`, otro en `I_3` sobre `a`.

> **Conclusión de (a): la gramática NO es LR(0).**

### Paso 5. ¿Es SLR(1)? — resolver los conflictos con SIGUIENTES

Necesitamos `SIGUIENTES(S)` y `SIGUIENTES(A)`.

**Cálculo:**

- Paso 0: `$ ∈ SIGUIENTES(S)`.
- Regla 1 (algo a la derecha de un no terminal):
  - `S → A b` → en `A` vemos `b` justo detrás → `SIGUIENTES(A) ⊇ PRIMEROS(b) = {b}`.
- Regla 2 (no terminal al final, o seguido de algo anulable):
  - `S → A` → `SIGUIENTES(A) ⊇ SIGUIENTES(S) = {$}`.
  - `A → a A` → `SIGUIENTES(A) ⊇ SIGUIENTES(A)` — no aporta nada.

Punto fijo:

| no terminal | `SIGUIENTES` |
|-------------|--------------|
| `S`         | `{ $ }`      |
| `A`         | `{ $, b }`   |

#### Conflicto 1 (en `I_2`, SR sobre `b`)

- Ítem de reducción: `[S → A ·]` → reduce a `S` (producción (1)).
- En SLR(1), esa reducción solo se aplica para lookaheads en `SIGUIENTES(S) = { $ }`.
- El shift está sobre `b`.
- ¿Colisión? `SIGUIENTES(S) ∩ { b } = { $ } ∩ { b } = ∅`. ✓ **Resuelto.**

Interpretación: **si el siguiente terminal es `b`, shifteamos; si es `$`, reducimos `S → A`**. No hay ambigüedad.

#### Conflicto 2 (en `I_3`, SR sobre `a`)

- Ítem de reducción: `[A → a ·]` → reduce a `A` (producción (4)).
- En SLR(1), esa reducción solo se aplica para lookaheads en `SIGUIENTES(A) = { $, b }`.
- El shift está sobre `a`.
- ¿Colisión? `SIGUIENTES(A) ∩ { a } = { $, b } ∩ { a } = ∅`. ✓ **Resuelto.**

Interpretación: **si el siguiente terminal es `a`, shifteamos (seguimos leyendo `a`s); si es `b` o `$`, reducimos `A → a`**.

#### Conclusión

Ambos conflictos LR(0) se resuelven con SIGUIENTES.

> **Conclusión de (b): la gramática SÍ es SLR(1).**

### Paso 6. (Opcional) Tabla SLR(1) completa

Por si te pica la curiosidad — **en el examen no te la piden**, pero ahí va:

|       | **a** | **b** | **$** | **S** | **A** |
|-------|-------|-------|-------|-------|-------|
| **0** | s3    |       |       | 1     | 2     |
| **1** |       |       | √     |       |       |
| **2** |       | s4    | r1    |       |       |
| **3** | s3    | r4    | r4    |       | 5     |
| **4** |       |       | r2    |       |       |
| **5** |       | r3    | r3    |       |       |

Fíjate cómo en la fila 2, la celda `b` es `s4` (shift) y la celda `$` es `r1` (reduce por `S → A`): **gracias a SLR(1)** cada uno ocupa una columna distinta y no chocan.

---

## 13. Segundo ejemplo trabajado — expresiones aritméticas

Vamos con la clásica de gramática de expresiones:

```
(0) E' → E
(1) E  → E + T
(2) E  → T
(3) T  → T * F
(4) T  → F
(5) F  → ( E )
(6) F  → i
```

Ya calculamos `I_0` más arriba (sección 5). Aquí hacemos el autómata completo. Voy más rápido, enumerando estados y transiciones.

### I_0

```
I_0 = {
    [E' → · E], [E → · E+T], [E → · T],
    [T → · T*F], [T → · F],
    [F → · (E)], [F → · i]
}
```

Transiciones:
- `E` → `I_1`
- `T` → `I_2`
- `F` → `I_3`
- `(` → `I_4`
- `i` → `I_5`

### I_1

```
I_1 = ir_a(I_0, E) = { [E' → E ·], [E → E · + T] }
```

Transiciones:
- `+` → `I_6`
- (si la entrada es `$` y estamos aquí, aceptamos)

### I_2

```
I_2 = ir_a(I_0, T) = { [E → T ·], [T → T · * F] }
```

Transiciones:
- `*` → `I_7`

### I_3

```
I_3 = ir_a(I_0, F) = { [T → F ·] }
```

Sin transiciones.

### I_4

```
I_4 = ir_a(I_0, "(") = {
    [F → ( · E )], [E → · E+T], [E → · T],
    [T → · T*F], [T → · F],
    [F → · (E)], [F → · i]
}
```

Transiciones:
- `E` → `I_8`
- `T` → `I_2`    (¡ojo, mismo I_2!)
- `F` → `I_3`    (mismo I_3)
- `(` → `I_4`    (autolazo)
- `i` → `I_5`

### I_5

```
I_5 = ir_a(I_0, i) = { [F → i ·] }
```

Sin transiciones.

### I_6

```
I_6 = ir_a(I_1, +) = {
    [E → E + · T],
    [T → · T*F], [T → · F],
    [F → · (E)], [F → · i]
}
```

Transiciones:
- `T` → `I_9`
- `F` → `I_3`
- `(` → `I_4`
- `i` → `I_5`

### I_7

```
I_7 = ir_a(I_2, *) = {
    [T → T * · F],
    [F → · (E)], [F → · i]
}
```

Transiciones:
- `F` → `I_10`
- `(` → `I_4`
- `i` → `I_5`

### I_8

```
I_8 = ir_a(I_4, E) = {
    [F → ( E · )], [E → E · + T]
}
```

Transiciones:
- `)` → `I_11`
- `+` → `I_6`

### I_9

```
I_9 = ir_a(I_6, T) = { [E → E + T ·], [T → T · * F] }
```

Transiciones:
- `*` → `I_7`

### I_10

```
I_10 = ir_a(I_7, F) = { [T → T * F ·] }
```

Sin transiciones.

### I_11

```
I_11 = ir_a(I_8, )) = { [F → ( E ) ·] }
```

Sin transiciones.

### Total: 12 estados (I_0 a I_11)

### ¿Es LR(0)?

Revisamos estados con ítems **finales**:

- `I_1`: `[E' → E ·]` (aceptación) y `[E → E · + T]` (shift sobre `+`). **¡Ojo!** `[E' → E ·]` es aceptación especial, no se considera reducción contra `+`. Pero... a efectos del criterio LR(0), la convivencia con un ítem de shift en un estado de aceptación **no crea conflicto**, porque la acción `accept` se pone solo en la columna `$` y el shift va en la columna `+`. **Sin conflicto práctico.**
- `I_2`: `[E → T ·]` (reducción por (2)) y `[T → T · * F]` (shift sobre `*`). **Conflicto SR en `I_2` sobre `*`.**
- `I_3`: `[T → F ·]`. Solo un ítem final, pero **en LR(0) se pondría `r4` en TODAS las columnas**, lo cual entraría en conflicto con las demás filas en la tabla... en realidad aquí no hay otros ítems **en el mismo estado**, así que **no** hay conflicto local.
- `I_5`: `[F → i ·]`. Sin otros ítems. Sin conflicto.
- `I_9`: `[E → E + T ·]` (reducción por (1)) y `[T → T · * F]` (shift sobre `*`). **Conflicto SR en `I_9` sobre `*`.**
- `I_10`: `[T → T * F ·]`. Solo. Sin conflicto.
- `I_11`: `[F → ( E ) ·]`. Solo. Sin conflicto.

**Dos conflictos SR** (`I_2` sobre `*`, `I_9` sobre `*`). **NO es LR(0).**

### ¿Es SLR(1)?

Calculamos SIGUIENTES:

- Paso 0: `$ ∈ SIGUIENTES(E)`.
- `E → E + T`: tras `E` viene `+` → `SIGUIENTES(E) ⊇ {+}`. Tras `T` viene nada → `SIGUIENTES(T) ⊇ SIGUIENTES(E)`.
- `E → T`: tras `T` viene nada → `SIGUIENTES(T) ⊇ SIGUIENTES(E)`.
- `T → T * F`: tras `T` viene `*` → `SIGUIENTES(T) ⊇ {*}`. Tras `F` viene nada → `SIGUIENTES(F) ⊇ SIGUIENTES(T)`.
- `T → F`: tras `F` viene nada → `SIGUIENTES(F) ⊇ SIGUIENTES(T)`.
- `F → ( E )`: tras `E` viene `)` → `SIGUIENTES(E) ⊇ {)}`.
- `F → i`: nada.

Punto fijo:

| no terminal | `SIGUIENTES`          |
|-------------|-----------------------|
| `E`         | `{ $, +, ) }`         |
| `T`         | `{ $, +, ), * }`      |
| `F`         | `{ $, +, ), * }`      |

**Conflicto 1 (en `I_2`, SR sobre `*`):** reduce por `E → T` → usa `SIGUIENTES(E) = { $, +, ) }`. ¿Contiene `*`? **No.** ✓ Resuelto.

**Conflicto 2 (en `I_9`, SR sobre `*`):** reduce por `E → E + T` → usa `SIGUIENTES(E) = { $, +, ) }`. ¿Contiene `*`? **No.** ✓ Resuelto.

> **Conclusión: SÍ es SLR(1).**

Este es el motivo por el que los compiladores clásicos tratan muy bien la gramática natural de expresiones: precisamente porque **es SLR(1)**, no hace falta LR(1) completo.

---

## 14. LR(1) canónico e ítems con lookahead

### La idea intuitiva

SLR(1) es mejor que LR(0) pero sigue siendo un poco bruto. Usa `SIGUIENTES(A)` como conjunto de lookaheads para **todas** las reducciones por `A → α`, venga de donde venga. Pero puede que en **un estado concreto**, `A → α` solo se reduzca en un contexto más restringido.

LR(1) afina: mete el **lookahead** dentro del ítem. Cada ítem se convierte en:

```
[A → α · β, L]
```

donde `L` es el conjunto de terminales que pueden aparecer tras `α β` **en ese contexto concreto**. Los lookaheads se propagan durante la cerradura, y la regla de reducción dice: "reduce `A → α` solo si el siguiente terminal es uno de `L`".

### Operaciones

- **`cerr(I)`** con lookahead: si `[A → α · B β, L] ∈ cerr(I)` y `B → γ ∈ P`, añadir `[B → · γ, L']` donde `L' = PRIMEROS(β L)`.
- **`ir_a(I, X)`**: igual que antes pero arrastrando el lookahead.

### Por qué es más potente

Imagínate que en SLR(1), una reducción `A → α` causa conflicto con un shift sobre `b` porque `b ∈ SIGUIENTES(A)`. **Pero puede que en ese estado concreto**, `A → α` solo se llegue a reducir cuando el lookahead es `$`, nunca `b`. SLR(1) no lo sabe (usa SIGUIENTES global). LR(1) sí lo sabe (lleva lookahead por estado).

### Precio

LR(1) genera **muchísimos más estados** que SLR(1). Es la razón por la que LALR(1) (siguiente sección) existe.

---

## 15. LALR(1) — fusión de estados con el mismo núcleo

### La idea intuitiva

LR(1) tiene un problema práctico: los estados se **multiplican** porque dos estados con los mismos ítems pero distintos lookaheads son **estados distintos**. El autómata LR(1) de una gramática como C puede tener miles de estados.

LALR(1) observa: "fijo, vamos a **juntar** todos los estados que tengan el **mismo núcleo** (los mismos ítems, ignorando lookaheads), y **unir sus lookaheads**". Quedan muchos menos estados, **los mismos que en LR(0)**, pero con la información de lookahead de LR(1) fusionada.

### Resultado

- Nº de estados LALR(1) = nº de estados LR(0) = nº de estados SLR(1).
- Los lookaheads de cada reducción son más afinados que SLR(1), pero menos que LR(1) puro.

### Cuándo gana LALR sobre SLR

Cuando SLR(1) usa `SIGUIENTES(A)` de forma "demasiado pesimista" (porque algún lookahead no es alcanzable en ese estado concreto). LALR(1) puede resolver conflictos que SLR(1) deja abiertos.

### Cuándo pierde LALR contra LR(1)

Hay pocas gramáticas donde fusionar estados de LR(1) con el mismo núcleo **crea conflictos RR nuevos**. En ese caso LR(1) funciona pero LALR(1) no. En la práctica es raro.

---

## 16. Jerarquía LR(0) ⊂ SLR(1) ⊂ LALR(1) ⊂ LR(1)

Las cuatro clases forman una jerarquía estricta en términos de potencia:

```
LR(0)  ⊊  SLR(1)  ⊊  LALR(1)  ⊊  LR(1)
```

Cada una acepta **estrictamente más** gramáticas que la anterior.

**Mini-ejemplos (ilustrativos):**

- **Gramática LR(0):** `S → A A, A → a A | b` (nuestro ejemplo grande de la sección 7). No tiene conflictos.
- **Gramática SLR(1) pero no LR(0):** `S → A | A b, A → a A | a` (la del examen). Tiene dos conflictos SR que SIGUIENTES resuelve.
- **Gramática LALR(1) pero no SLR(1):** aparecen cuando `SIGUIENTES(A)` global es demasiado amplio pero en contexto LALR el lookahead se restringe. Ejemplo académico:
  ```
  S → A a | b A c | d c | b d a
  A → d
  ```
  (Aquí las reducciones por `A → d` tienen lookaheads distintos en distintos estados; SLR no lo ve, LALR sí.)
- **Gramática LR(1) pero no LALR(1):** muy raras. Aparecen cuando la fusión de estados crea conflictos RR. Una plantilla es:
  ```
  S → a A d | b B d | a B e | b A e
  A → c
  B → c
  ```

---

## 17. Técnica rápida para el examen — protocolo en 5 pasos

Este es el **protocolo que debes seguir** cuando te planten el Problema 2 del Cuestionario 2 con una gramática nueva. Tienes 15 minutos, más o menos.

### Paso 1 (30 s). Aumentar la gramática y numerar

Escribe `(0) S' → S` encima de las producciones originales. Numera el resto como `(1), (2), ...`. No te olvides: **si no aumentas, no aceptas**.

### Paso 2 (1 min). Construir `I_0 = cerr({[S'→·S]})`

- Arranca con `[S' → · S]`.
- Mientras haya un ítem con el punto antes de un no terminal `B`: añade `[B → · γ]` para cada producción `B → γ`.
- Itera hasta estabilizar.

### Paso 3 (6–8 min). Expandir con `ir_a` hasta estabilizar

Para **cada** estado nuevo, prueba cada símbolo (terminal o no terminal) que aparezca justo después de algún punto. Calcula `ir_a` y:

- Si el resultado es un conjunto **nuevo**, dale un número (`I_1`, `I_2`, …) y apúntalo en tu lista.
- Si el resultado es un conjunto **ya existente**, apunta solo la transición (autolazos incluidos).

Apunta **las transiciones en una tabla**:

```
estado | ítems | transiciones
```

Para gramáticas pequeñas del examen, **suelen salir 5–8 estados**. Si te salen 20, probablemente haya un error.

### Paso 4 (2 min). Listar conflictos

Para cada `I_k`:

1. Mira si tiene algún ítem final (punto al final, no sea `[S' → S ·]`).
2. Si sí, mira si en el mismo estado hay:
   - **Otro ítem final** → conflicto RR.
   - **Un ítem con el punto antes de un terminal `a`** → conflicto SR sobre `a`.
3. Apunta los conflictos en una lista: "Conflicto X: tipo, estado, terminal involucrado, producción(es)".

**Si la lista queda vacía → LR(0) ✔, fin.**

### Paso 5 (3–5 min). Resolver los conflictos con SIGUIENTES

Si hay conflictos:

1. Identifica los no terminales que aparecen en el lado izquierdo de las reducciones conflictivas.
2. Calcula **solo** los `SIGUIENTES` de esos no terminales (no pierdas tiempo con el resto). Usa el algoritmo del Tema 3.2:
   - Paso 0: `$ ∈ SIGUIENTES(S)`.
   - Regla 1: terminales que pueden venir detrás en una producción.
   - Regla 2: propagar el FOLLOW cuando el no terminal está al final.
   - Iterar hasta estabilizar.
3. Para cada conflicto:
   - **SR `reduce A→α` vs `shift a`**: comprobar `a ∈ SIGUIENTES(A)`.
     - Si `a ∉ SIGUIENTES(A)` → **resuelto**.
     - Si `a ∈ SIGUIENTES(A)` → **NO resuelto**, la gramática **no es SLR(1)**.
   - **RR `reduce A→α` vs `reduce B→β`**: comprobar `SIGUIENTES(A) ∩ SIGUIENTES(B)`.
     - Si `∅` → **resuelto**.
     - Si no → **NO resuelto**.

Si **todos** los conflictos se resuelven → **SLR(1) ✔**. Si alguno no → **no es SLR(1)** (y normalmente en el examen no te piden ir más allá, se deja como "no LR(0), tampoco SLR(1)").

### Plantilla de respuesta "modelo"

```
(a) ¿Es LR(0)?

  Gramática aumentada:
    (0) S' → S
    (1) ...
    ...

  Colección canónica:
    I_0 = { ... }           transiciones: S→I_1, A→I_2, a→I_3
    I_1 = { ... }           (aceptación)
    I_2 = { ... }           transiciones: ...
    ...

  Búsqueda de conflictos:
    I_0: sin ítems finales → OK
    I_1: aceptación pura → OK
    I_2: conviven [S→A·] y [S→A·b] → CONFLICTO SR sobre b
    I_3: conviven [A→a·] y [A→·aA],[A→·a] → CONFLICTO SR sobre a
    I_4, I_5: un único ítem final, sin otros → OK

  Conclusión (a): Hay conflictos SR → NO es LR(0).

(b) ¿Es SLR(1)?

  SIGUIENTES:
    SIGUIENTES(S) = { $ }
    SIGUIENTES(A) = { $, b }

  Conflicto 1 (I_2, SR sobre b):
    Reducción por S→A → lookaheads SIGUIENTES(S) = {$}
    Shift sobre b
    {$} ∩ {b} = ∅ → resuelto

  Conflicto 2 (I_3, SR sobre a):
    Reducción por A→a → lookaheads SIGUIENTES(A) = {$, b}
    Shift sobre a
    {$, b} ∩ {a} = ∅ → resuelto

  Conclusión (b): Todos los conflictos se resuelven → SÍ es SLR(1).
```

---

## 18. Errores típicos en el examen (los 13 más frecuentes)

1. **Olvidar la producción aumentada `S' → S`.** Sin ella te falta el ítem `[S' → · S]` que arranca todo, y nunca identificas el estado de aceptación.
2. **Cerrar mal la cerradura.** No iterar hasta estabilizar: añades `[B → · γ]` pero no te das cuenta de que `γ` empieza por otro no terminal `C` que también hay que expandir.
3. **Confundir `cerr` con `ir_a`.** `cerr` **no mueve puntos**, solo añade. `ir_a` **mueve y luego cierra**.
4. **Olvidar que `ir_a(I, X)` incluye la cerradura al final.** Si al resultado le falta una expansión, el estado está incompleto.
5. **Duplicar ítems en un conjunto.** Un conjunto no tiene repeticiones. `[A → · a]` solo una vez.
6. **Crear estados nuevos cuando ya existía uno igual.** Si `ir_a` devuelve un conjunto **idéntico** a uno ya calculado, **usa el que había**. El autómata es finito.
7. **No darse cuenta de los autolazos** (ej. `ir_a(I_3, a) = I_3`). Son legales y muy comunes en gramáticas con recursión.
8. **Contar `[S' → S ·]` como un conflicto.** No: el ítem de aceptación no choca con shifts ni con otras reducciones porque en la tabla va solo en la columna `$` con acción especial "aceptar".
9. **Decir "conflicto" cuando un ítem tiene el punto antes de un no terminal** `[A → α · B β]`. Eso no es conflicto, es un goto ordinario.
10. **Olvidar `$` en `SIGUIENTES(S)`.** `$` **siempre** está ahí; si lo omites, puedes concluir mal.
11. **Usar `SIGUIENTES(X)` para un terminal `X`**. Los SIGUIENTES solo se definen para no terminales. El conjunto "lookahead" para un shift sobre `a` es simplemente `{a}`.
12. **Confundir el "lookahead para reducir" con `PRIMEROS`.** Para SLR(1) se usa `SIGUIENTES`. `PRIMEROS` se usa para LL(1) y para LR(1) canónico.
13. **Decir que la gramática es LR(0) porque no se ve ningún conflicto a primera vista, sin inspeccionar todos los estados.** Hay que mirar **cada** `I_k`, uno por uno, sin saltarse ninguno.

---

## 19. Checklist final

Antes de dar la respuesta en el examen, repasa esta lista:

**Sobre la gramática:**

- [ ] ¿Has aumentado la gramática con `S' → S` y la has numerado como (0)?
- [ ] ¿Has escrito las producciones originales como (1), (2), …?

**Sobre los estados:**

- [ ] ¿`I_0 = cerr({[S' → · S]})` está completo? (iteraste hasta estabilizar)
- [ ] ¿Has calculado `ir_a(I_k, X)` para **cada** símbolo `X` que aparezca tras un punto en `I_k`?
- [ ] ¿Cada `ir_a` lleva **cerradura** al final?
- [ ] ¿Has identificado los **autolazos** (estados que vuelven a sí mismos)?
- [ ] ¿Has reutilizado estados idénticos en vez de crear duplicados?

**Sobre los conflictos:**

- [ ] ¿Has revisado **cada estado** buscando:
  - (a) Ítem final + ítem de shift sobre terminal = **SR**.
  - (b) Dos ítems finales distintos = **RR**.
- [ ] ¿Has diferenciado `[S' → S ·]` (aceptación) de una reducción normal?
- [ ] ¿Has ignorado los ítems con el punto antes de un **no terminal** al buscar SR? (esos no generan conflicto, son gotos)

**Sobre SLR(1):**

- [ ] ¿Has calculado `SIGUIENTES` de los no terminales **involucrados** en las reducciones conflictivas?
- [ ] ¿Has incluido `$` en `SIGUIENTES(S)`?
- [ ] ¿Has hecho la intersección correcta para cada conflicto?
  - SR: `SIGUIENTES(A) ∩ { a }` = ∅.
  - RR: `SIGUIENTES(A) ∩ SIGUIENTES(B)` = ∅.

**Sobre la conclusión:**

- [ ] ¿Has dicho claramente "**SÍ** es LR(0)" o "**NO** es LR(0)"?
- [ ] Si **no** es LR(0), ¿has pasado al análisis SLR(1) y dicho claramente "**SÍ** es SLR(1)" o "**NO** es SLR(1)"?

---

## 20. Glosario de notación

| notación                 | significado                                                                   |
|--------------------------|-------------------------------------------------------------------------------|
| `S, A, B, ...`           | auxiliares (no terminales)                                                    |
| `a, b, c, +, *, i, ...`  | terminales                                                                    |
| `α, β, γ, ...`           | cadenas arbitrarias de terminales y/o no terminales (pueden ser vacías)        |
| `ε`                      | cadena vacía                                                                  |
| `$`                      | marcador de fin de entrada                                                    |
| `G`                      | gramática original                                                            |
| `G'`                     | gramática aumentada (con `S' → S` añadida)                                    |
| `S'`                     | nuevo símbolo inicial de la gramática aumentada                               |
| `P`                      | conjunto de producciones                                                      |
| `A → γ`                  | producción (numeradas (0), (1), (2), …)                                        |
| `[A → α · β]`            | ítem LR(0): el punto marca lo ya reconocido                                   |
| `[A → · α]`              | ítem inicial de la producción `A → α`                                         |
| `[A → α ·]`              | ítem final (de reducción) de la producción `A → α`                            |
| `[A → ·]`                | ítem final de una producción vacía `A → ε`                                    |
| `[S' → S ·]`             | ítem especial de **aceptación**                                               |
| `cerr(I)` (closure)      | cerradura del conjunto de ítems `I`                                           |
| `ir_a(I, X)` (goto)      | transición desde `I` leyendo `X`                                              |
| `I_0, I_1, ..., I_n`     | estados de la colección canónica                                              |
| `PRIMEROS(α)` / `FIRST`  | conjunto de terminales que pueden iniciar una derivación de `α` (+ `ε` si `α` anulable) |
| `SIGUIENTES(A)` / `FOLLOW` | conjunto de terminales que pueden aparecer inmediatamente detrás de `A`      |
| `ACCIÓN[i, a]`           | celda de la tabla acción: estado `i`, terminal `a`                            |
| `GOTO[i, A]`             | celda de la tabla goto: estado `i`, no terminal `A`                           |
| `s_j`                    | "shift" al estado `j`                                                         |
| `r_k`                    | "reduce" por la producción número `k`                                         |
| `√` o `acc`              | aceptar                                                                       |
| celda vacía              | error                                                                         |
| SR                       | conflicto shift-reduce                                                        |
| RR                       | conflicto reduce-reduce                                                       |
| LR(0), SLR(1), LALR(1), LR(1) | las cuatro clases de parsers LR, de menos a más potentes                  |

---

## 21. Último consejo — cómo estudiarlo sin odiarlo

Este tema se entiende haciendo **muchos ejemplos pequeños a mano**. No empieces por la gramática de expresiones; empieza por una con 2 producciones y 3 estados. Luego subes. Te vas a equivocar al construir la cerradura y los `ir_a` varias veces; **no pasa nada**, cuando compruebes el resultado vas a entender por qué.

Cuando te enfrentes al examen:

1. **Dibuja una tabla** con columnas: `estado`, `ítems`, `transiciones`. Úsala de andamiaje.
2. Antes de tirarte al autómata, **numera las producciones** y verifica que entiendes cada una.
3. Si te sale un autómata con muchos estados (más de 8–10 para una gramática de 4 producciones), **algo va mal**. Revisa cerraduras y `ir_a`.
4. **Busca los ítems finales primero**: son los que provocan conflictos. Si un estado no tiene ninguno, no puede haber conflicto allí.
5. **Un último sanity check**: la gramática del examen (S → A | A b, A → a A | a) tiene **6 estados** y **2 conflictos SR**, y **es SLR(1)**. Si te la preguntan y sacas otros números, algo ha fallado.

Y ya está. Esto es todo el Tema 3.4 que necesitas para resolver el Problema 2 sin construir la tabla completa. Lo demás es práctica.

**Ahora vete a por esa gramática.**
