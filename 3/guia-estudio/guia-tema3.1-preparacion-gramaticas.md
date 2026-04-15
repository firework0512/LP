# Guía de Estudio — Tema 3.1. Preparación de Gramáticas (versión "para tontos")

> Lenguajes de Programación · 3º GII · UVa
> **Versión extendida, de cero**. Te explico todo como si nunca hubieras oído hablar de esto.

Antes de leer nada, una advertencia: **esto se entiende haciéndolo con boli y papel**, no leyéndolo con los ojos. Cada vez que encuentres un ejemplo, para de leer y **reprodúcelo a mano**. Si lo haces así, esta guía te cuesta unas 2 horas y te deja listo. Si solo la lees por encima, no te va a servir.

---

## 0. ¿Qué vamos a hacer en este tema y por qué?

Imagina que tienes la receta de una tarta, pero la receta es **chapucera**:

- Menciona ingredientes que luego no usas ("media cebolla" → nunca aparece otra vez).
- Tiene pasos inútiles ("calienta el horno a 180°" → y nunca lo enciendes).
- Tiene instrucciones circulares ("haz la masa = prepara la masa = amasa la masa").
- Algunas instrucciones son recursivas de una forma rara que te deja en bucle.
- Tiene pasos con "prefijos comunes" que te confunden ("si hay huevos, bate los huevos; si hay huevos, rompe los huevos"; ¿cuál hago?).

La receta puede ser **correcta en el fondo** (si la ejecutaras con paciencia, saldría la tarta), pero es **inútil para una máquina** que lee paso a paso y tiene que decidir rápido.

Eso es exactamente lo que pasa con las gramáticas cuando se las damos a un analizador sintáctico automático (parser). La gramática puede ser correcta pero **"sucia"**, y los parsers LL(1) / LR(0) / SLR(1) exigen cierta **higiene** antes de ponerse a trabajar. El Tema 3.1 son **los cinco algoritmos de limpieza** que hay que aplicarle a una gramática "cruda" para dejarla usable.

### Los cinco algoritmos, de un vistazo

| Nº | Algoritmo | ¿Qué hace? | Analogía |
|----|-----------|------------|----------|
| 1 | **Eliminar símbolos inútiles** | Quita auxiliares que no aportan nada al lenguaje | Tachar ingredientes que no usas |
| 2 | **Eliminar reglas ε** | Quita reglas que producen "cadena vacía" | Quitar el paso "no hagas nada" |
| 3 | **Eliminar reglas simples** | Quita reglas del tipo `A → B` (puro renombrar) | Quitar "la masa = la masa = la masa" |
| 4 | **Eliminar recursión izquierda** | Convierte `A → Aα` en una forma no-bucle | Cambiar "repite hasta saciedad" por "hazlo N veces" |
| 5 | **Factorizar por la izquierda** | Separa prefijos comunes en reglas distintas | "Si hay huevos, haz X" + "haz X {batir|romper}" |

Y una cosa **fundamental**: **el orden importa**. Hay que aplicarlos en ese orden exacto. Si los cambias, te salen cosas raras. Lo explico en la sección 2.

---

## 1. Antes de empezar: ¿qué es una gramática "sucia"?

Vamos a ver los cinco tipos de "suciedad" con ejemplos mínimos, para que sepas reconocerlos antes de estudiar cómo arreglarlos.

### Suciedad 1: símbolos inútiles

```
S → a A
A → b
C → c          ← ¿quién llama a C? Nadie. Es basura.
```

Aquí `C` está declarado pero **nunca** se usa desde `S`. Es un auxiliar "huérfano". No afecta al lenguaje (nadie lo invoca), pero está ahí ensuciando.

Otro caso: un auxiliar que **sí** es llamado pero que **nunca** logra producir una cadena real:

```
S → a B
B → B b         ← B solo sabe llamarse a sí mismo con una b. Nunca "acaba".
```

`B` es inútil porque no puede generar ninguna sentencia: cualquier derivación parte de `B b` y añade más `b` indefinidamente, pero nunca llega a una cadena pura de terminales. Por tanto `S → aB` tampoco sirve de nada (porque nunca terminaremos).

### Suciedad 2: reglas ε

```
A → ε
```

Esto significa "`A` puede ser la cadena vacía". No es malo en sí, pero complica mucho los algoritmos posteriores. Hay que quitarlas con cuidado, sin perder el lenguaje.

### Suciedad 3: reglas simples

```
E → T
T → F
F → id
```

`E` es `T`, `T` es `F`, `F` es `id`. Para "sacar" un `id` partiendo de `E` tenemos que ir `E ⇒ T ⇒ F ⇒ id`. Tres pasos **sin producir nada nuevo**. Son solo renombrados. El parser pierde tiempo.

### Suciedad 4: recursión por la izquierda

```
E → E + T | T
```

Para un LL(1), esta regla es **veneno**. El parser descendente intenta expandir `E`, elige `E → E + T`, queda con `E + T` a la vista, ve que tiene que expandir `E` otra vez, elige `E → E + T`, queda con `E + T + T`, ve que tiene que expandir `E`... **bucle infinito**, sin consumir ningún token.

LR(0) / SLR(1) sí aceptan esto sin problemas, así que solo es "suciedad" si el examen te pide LL(1).

### Suciedad 5: prefijos comunes (no factorizado)

```
S → if E then S else S
S → if E then S
```

Las dos reglas empiezan por **el mismo prefijo** `if E then S`. Un parser LL(1) que solo mira **un** token a la vista ve `if` y no sabe **cuál de las dos** reglas aplicar, porque ambas empiezan igual.

---

## 2. El orden obligatorio (y por qué)

Los cinco algoritmos hay que aplicarlos **en este orden**:

```
  1. Inútiles    →    2. ε    →    3. Simples    →    4. Recursión izq    →    5. Factorizar
  (terminables                                                                                
   + accesibles)                                                                              
```

Mnemotecnia: **"IεSRF"** (o "**I**-**ε**-**S**-**R**-**F**" si lo prefieres deletrear).

**¿Por qué este orden y no otro?** Porque **cada algoritmo necesita que los anteriores ya se hayan hecho**:

- El algoritmo de **reglas simples** (paso 3) exige como entrada una gramática **sin ε**. Literalmente el PDF lo dice: "Entrada: una gramática sin ε". Si aún te quedan reglas ε, el algoritmo de simples produce resultados incorrectos.
- El algoritmo de **recursión por la izquierda** (paso 4) exige una gramática **sin ε, sin símbolos inútiles y sin reglas simples**. También lo dice literal el PDF.
- Si haces **factorización** (paso 5) antes que eliminar recursión izquierda, cada vez que transformes la recursión vas a introducir nuevos prefijos comunes y tendrás que volver a factorizar. Doble trabajo.
- Si eliminas **ε antes** que inútiles, generas miles de combinaciones nuevas (el algoritmo de ε crea `2^k` reglas por cada regla original) y luego las tiras. Pérdida de tiempo.

**Regla mental:** primero **tiras basura**, luego **transformas**. Dentro de "tirar basura" vas de lo más grueso (símbolos enteros) a lo más fino (reglas).

---

## 3. Definiciones que tienes que saber antes de empezar

Son 5 palabras que vas a ver todo el rato. No hace falta memorizarlas a pelo: léelas y vuelve a ellas cuando aparezcan en los algoritmos.

| Palabra | Definición | Ejemplo |
|---------|------------|---------|
| **`A` es terminable** | Existe alguna derivación `A ⇒* x` con `x` formada **solo por terminales**. Traducción: "a partir de `A` puedo llegar a una cadena real". | En `A → a`, `A` es terminable. En `A → Ab`, `A` **no** es terminable (no se acaba nunca). |
| **`A` es accesible** | Existe alguna derivación `S ⇒* α A β`. Traducción: "partiendo del axioma, puedo llegar a una forma sentencial que contenga `A`". | Si `S → aB` y `B → b`, `B` es accesible. Si nadie menciona `C`, `C` es inaccesible. |
| **`A` es útil** | `A` es **terminable Y accesible**. Es lo que queremos que sean todos los auxiliares. | Si tiras los no terminables y luego los inaccesibles, lo que sobra son útiles. |
| **`A` es anulable** | Existe alguna derivación `A ⇒* ε`, es decir, `A` puede desaparecer. | Si `A → ε`, `A` es anulable. Si `B → C D` y `C`, `D` son anulables, también `B`. |
| **Regla simple** | Regla de la forma `A → B` donde `B` es **un único auxiliar** y nada más. | `E → T` es simple. `E → (T)` no lo es (tiene terminales alrededor). |

Y una propiedad **muy importante** del PDF:

> Si en una gramática **todos los auxiliares son terminables**, entonces **todo símbolo accesible es útil**.

Dicho en cristiano: **si primero te aseguras de que nadie es "inútil por no terminar"**, luego al borrar los inaccesibles ya no te quedan sorpresas. **Por eso el orden es terminables → accesibles y no al revés**.

---

## 4. Algoritmo 1 — Eliminar símbolos inútiles

### 4.1. La idea básica

Un símbolo es **inútil** si:
- no se puede llegar a una cadena real desde él (**no terminable**), o
- no se puede llegar a él desde el axioma (**inaccesible**).

Los vamos a quitar **en dos fases**: primero los no terminables, luego los inaccesibles. **Ese orden no se negocia.**

### 4.2. Fase 1: marcar los terminables (y tirar el resto)

**Algoritmo en cristiano:**

```
marca todos los A que tengan una regla A → (solo terminales).
repite:
    si B tiene una regla B → α donde α está formada solo por
    "cosas buenas" (terminales o auxiliares ya marcados), marca B.
hasta que ninguna ronda añada nada nuevo.
```

Los que **no** se hayan marcado al final son **no terminables**. Se borran, junto con cualquier regla que los mencione.

### 4.3. Ejemplo mínimo (para calentar)

```
Gramática:
S → A B
A → a
B → B b       ← B es problema: siempre llama a B, nunca termina
```

**Ronda inicial:** ¿quién tiene regla con solo terminales?
- `S → AB`: no, tiene `A` y `B`.
- `A → a`: **sí** (`a` es terminal). Marcamos `A`.
- `B → Bb`: no, tiene `B`.

Marcados: `{A}`.

**Ronda 2:** ¿quién tiene regla con "terminales + marcados"?
- `S → AB`: tiene `A` (marcado) y `B` (no marcado). **No** cuenta — tiene que ser todo bueno.
- `B → Bb`: tiene `B` (no marcado) y `b` (terminal). No cuenta.

No añadimos nadie. Punto fijo alcanzado. **Marcados finales: `{A}`**.

**No terminables:** `S` y `B`. Los tiramos, **y también las reglas que los mencionen**.

Resultado: nos quedamos con `A → a` y... ya no hay `S`. La gramática ha quedado **vacía desde el punto de vista del axioma**. Eso nos dice que la gramática original generaba el lenguaje vacío (no había cadena alguna en `L(G)`), lo cual tiene sentido: `B` no podía producir nada, así que `S → AB` nunca completaba.

### 4.4. Fase 2: marcar los accesibles (y tirar el resto)

**Algoritmo en cristiano:**

```
marca S.
repite:
    para cada auxiliar A ya marcado,
        marca todos los auxiliares que aparezcan en los lados
        derechos de las reglas de A.
hasta que ninguna ronda añada nada nuevo.
```

Los que **no** estén marcados son **inaccesibles**. Se tiran.

### 4.5. Ejemplo mínimo

```
S → a A
A → b
C → c        ← C está aquí, pero nadie lo invoca desde S
```

- Marcamos `S`.
- Regla de `S` → `S → aA`. El único auxiliar que aparece es `A`. Marcamos `A`.
- Regla de `A` → `A → b`. No hay auxiliares en el lado derecho. Nada más que marcar.
- Fin. Marcados: `{S, A}`.

**Inaccesibles:** `{C}`. Lo tiramos.

Resultado:
```
S → a A
A → b
```

### 4.6. Ejemplo grande (el del PDF, página 4)

Gramática de partida — **fíjate bien, es fea**:

```
S → E + T                   G → G | G G | F
E → E | Z + F | T           T → T * i | i
F → F | F P | P             Q → E | E + F | T | Z
P → G                       Z → i
```

Tenemos **9 auxiliares**: `S, E, F, G, P, Q, T, Z`.

#### Fase 1: terminables

**Ronda 1** — reglas con **solo** terminales en la parte derecha:
- `T → i` → **sí**. Marcamos `T`.
- `Z → i` → **sí**. Marcamos `Z`.
- (El resto tiene auxiliares o cosas mixtas.)

Marcados tras ronda 1: `{T, Z}`.

**Ronda 2** — reglas con terminales y/o marcados:
- `E → T` (la alternativa "solo `T`") → `T` está marcado. Marcamos `E`.
- `Q → T` → `T` marcado. Marcamos `Q`.
- (Ojo: `Q → Z` también funcionaría, mismo resultado.)

Marcados tras ronda 2: `{T, Z, E, Q}`.

**Ronda 3:**
- `S → E + T` → `E` marcado, `+` terminal, `T` marcado. Marcamos `S`.
- ¿Algún otro? `Q → E + F`: `E` marcado, `+` terminal, **`F` no marcado**. No cuenta.

Marcados tras ronda 3: `{T, Z, E, Q, S}`.

**Ronda 4:** ¿podemos marcar alguno de `{G, F, P}`?
- `G → G | GG | F`: todas las alternativas mencionan solo `G` o `F`, ninguno marcado. **No**.
- `F → F | FP | P`: solo auxiliares no marcados. **No**.
- `P → G`: solo `G`, no marcado. **No**.

No se añade nadie. **Punto fijo**. Los no terminables son **`{G, F, P}`**.

**Tiramos `G, F, P` y las reglas que los usan**:

```
S → E + T                   (se queda)
E → T                       (alternativas E|Z+F desaparecen porque mencionan a F)
                            (ojo: el "E → E" no aparece, porque era una regla simple)
T → T * i | i               (se queda)
Q → E | T | Z               (Q → E+F desaparece porque menciona a F)
Z → i                       (se queda)
```

Wait — ojo con `E → E`. En la gramática original tenía `E → E | Z + F | T`. La alternativa `E → E` es "innecesaria" (no produce nada) y la alternativa `E → Z+F` menciona `F` (tirada). Solo queda `E → T`.

Resultado tras fase 1:

```
S → E + T
E → T
T → T * i | i
Q → E | T | Z
Z → i
```

#### Fase 2: accesibles desde S

- Marcamos `S`.
- Reglas de `S`: `S → E + T` → marca `E`, `T`.
- Reglas de `E`: `E → T` → `T` ya marcado, nada nuevo.
- Reglas de `T`: `T → T * i | i` → `T` ya marcado, `i` es terminal. Nada nuevo.
- Punto fijo. Marcados: `{S, E, T}`.

**Inaccesibles:** `{Q, Z}`. Los tiramos.

#### Resultado final

```
S → E + T
E → T
T → T * i | i
```

Con esto la gramática está **limpia de símbolos inútiles**. Observa que, aunque `Q` y `Z` sí eran terminables, el hecho de no ser accesibles los descalifica.

### 4.7. Trampas habituales

- **Hacer accesibles primero y terminables después.** La propiedad "todo accesible es útil" solo vale **después** de eliminar los no terminables. Si lo haces al revés, no tienes la garantía.
- **Olvidar borrar alternativas concretas.** Si una regla es `Q → E | E + F | T | Z` y `F` es no terminable, **no tiras toda la regla de `Q`**, solo la alternativa `E + F`. Las otras se quedan.
- **Contar mal "cuenta solo si todo es bueno".** En la ronda de marcado, una regla cuenta **solo** si **toda** su parte derecha es terminales o auxiliares ya marcados. Si queda aunque sea un auxiliar no marcado, **no** cuenta.

---

## 5. Algoritmo 2 — Eliminar reglas ε

### 5.1. La idea

Una regla ε es una de la forma `A → ε`, es decir, "`A` puede desaparecer". No son malas por sí solas, pero complican enormemente los algoritmos posteriores (el de simples, el de recursión, el cálculo de CABECERAS, la TASP...). Nuestro objetivo: **dejar la gramática sin reglas ε** pero **sin cambiar el lenguaje que genera**.

**Idea:** si `A` puede desaparecer, entonces cada vez que `A` aparezca en un lado derecho de otra regla, tenemos que **generar las dos versiones**: una "con `A`" y otra "sin `A`". Así el efecto de "`A` puede ser ε" queda horneado en las demás reglas, y ya no necesitamos la regla `A → ε`.

### 5.2. Paso previo: calcular qué auxiliares son anulables

Un auxiliar `A` es **anulable** si puede derivar a ε, es decir, existe alguna cadena de reglas que hace que `A` se convierta en nada.

```
marca A si A → ε.
repite:
    marca B si B → α donde α está formada solo por auxiliares anulables ya marcados.
hasta punto fijo.
```

**Ejemplo:**
```
A → ε            ← A es anulable (directo)
B → A A          ← α = AA, solo auxiliares anulables. B anulable.
C → B A b        ← α tiene la 'b' (terminal), NO anulable.
```

Anulables: `{A, B}`.

### 5.3. El algoritmo de eliminación (en cristiano)

**Para cada regla original `A → X₁ X₂ X₃ … Xₙ` (no ε):**

1. Identifica cuáles de los `Xᵢ` son **auxiliares anulables**.
2. **Genera todas las combinaciones** de dejar cada uno "puesto" o "borrado". Si hay `k` auxiliares anulables, hay `2^k` combinaciones.
3. **No añadas** la combinación totalmente vacía (nunca generes `A → ε`).
4. Todas esas combinaciones son las nuevas reglas de `A` en la gramática nueva.

**Caso especial del axioma:** si el propio `S` (el axioma) es anulable, entonces la cadena vacía estaba en el lenguaje original. Para no perderla, **inventa un nuevo axioma** `S'` y añade:

```
S' → S | ε
```

Ahora `S'` es el nuevo axioma. `S'` no aparece en ninguna otra regla, así que la única regla ε que queda (`S' → ε`) está aislada y controlada.

### 5.4. Ejemplo mínimo (entender combinaciones)

```
A → ε
B → b
S → A B A
```

Anulables: `{A}`. `B` no es anulable. `S` no es anulable (tiene `B` en medio).

Procesamos `S → A B A`. Anulables en la parte derecha: los dos `A`s. Hay `2² = 4` combinaciones:

| Combinación | ¿Qué queda? |
|---|---|
| Dejo ambos `A` | `A B A` |
| Borro el primer `A` | `B A` |
| Borro el segundo `A` | `A B` |
| Borro los dos | `B` |

Las cuatro son válidas (ninguna queda vacía). Nueva regla para `S`:

```
S → A B A | B A | A B | B
```

¿Y las reglas de `A` y `B`? La regla `A → ε` **se borra** (es lo que estamos eliminando). `B → b` se queda tal cual. La regla `A` original ya no tiene alternativas... ¡pero `A` aparece todavía en los lados derechos de `S`! ¿Qué hacemos?

**Momento incómodo**: si `A → ε` era la única regla de `A`, entonces `A` se queda sin reglas y hay que tirarla. Pero aquí la nueva regla de `S` ya tiene versiones "sin A", así que al tirar `A` quedan las combinaciones de `S` que **no** mencionan `A`:

```
S → B
```

(En general, si `A` se queda sin reglas no-ε, también tienes que borrar las reglas nuevas que mencionan `A`. Pero si `A` tiene otras reglas no-ε como `A → a`, se quedan y `A` no desaparece.)

### 5.5. Ejemplo del PDF: S con anulable

```
Gramática original:
S → a S b S | ε
```

Aquí `S` es directamente anulable (por `S → ε`). Aplicamos el algoritmo a `S → aSbS` (la otra alternativa):

Parte derecha: `a, S, b, S`. Anulables en el derecho: los dos `S`s. 4 combinaciones:

| Combinación | Resultado |
|---|---|
| Ambos `S` puestos | `a S b S` |
| Borro el primer `S` | `a b S` |
| Borro el segundo `S` | `a S b` |
| Borro los dos | `a b` |

Ninguna queda vacía. Nueva regla de `S`:

```
S → a S b S | a b S | a S b | a b
```

**Y como el original `S` era anulable**, introducimos un nuevo axioma `S'`:

```
S' → S | ε
S  → a S b S | a b S | a S b | a b
```

Observa: `S'` no aparece en ningún lado derecho, así que la regla ε de `S'` está aislada. La gramática es ahora "sin ε" en el sentido técnico del curso: **cualquier regla ε involucra exclusivamente al nuevo axioma**.

**Comprobación rápida:** ¿genera el lenguaje original? Sí. La cadena vacía la obtienes con `S' → ε`. La cadena `ab` con `S' → S → ab`. Etc.

### 5.6. Trampas habituales

- **Olvidar añadir `S'` cuando `S` era anulable.** Pierdes la cadena vacía y el lenguaje resultante es distinto.
- **Generar `A → ε` accidentalmente.** La regla dice explícitamente "sin añadir nunca la regla `A → ε`". Cuidado con la combinación donde borras todos los anulables y dejas el lado derecho vacío: esa **no** se añade.
- **Calcular mal los anulables.** El punto fijo tiene que estabilizarse. Si te rindes tras una ronda, puedes perder anulables "indirectos" (los que solo llegan a ε a través de otros anulables).
- **Confundir `2^k` con `k`.** Si en una regla hay 3 anulables, son 8 combinaciones, no 3.

---

## 6. Algoritmo 3 — Eliminar reglas simples

### 6.1. La idea

Una **regla simple** es `A → B`, donde `B` es un único auxiliar. Son reglas de puro "renombrar", no producen ningún símbolo terminal real. Queremos quitarlas.

**Estrategia:** si `A` puede renombrarse a `B`, entonces todo lo que `B` sabe hacer directamente, lo va a saber hacer `A` directamente. Duplicamos las reglas "de verdad" de `B` como reglas de `A`, y borramos la regla simple `A → B`.

### 6.2. El conjunto `N_A`

Para cada auxiliar `A`, definimos:

```
N_A = { B ∈ Σ_A  /  A ⇒* B  usando solo reglas simples }
```

En cristiano: "los auxiliares a los que `A` puede llegar siguiendo una cadena de **reglas simples**".

**Dos observaciones:**
1. **`A ∈ N_A` siempre**. Porque `A ⇒* A` en cero pasos (reflexividad). Este es un punto fácil de olvidar.
2. El cálculo es un **cierre transitivo**: si `A → B` y `B → C`, entonces `C ∈ N_A` aunque no exista la regla `A → C` directamente.

### 6.3. El algoritmo (en cristiano)

**Requisito:** gramática **sin ε** (por eso va después del paso 2).

```
para cada auxiliar A:
    calcula N_A (cierre de A por reglas simples, incluyéndolo)
    en la gramática nueva, las reglas de A son:
        para cada B en N_A:
            para cada regla B → α en la gramática original:
                si α NO es una sola regla simple,
                    añadir A → α a las reglas nuevas de A
```

Es decir: `A` hereda **todas las reglas no-simples** de cualquier `B` al que pueda llegar via renombrados.

### 6.4. Ejemplo mínimo

```
A → B
B → C
C → a | b
```

- `N_A = {A, B, C}` (A se renombra a B, B se renombra a C).
- `N_B = {B, C}`.
- `N_C = {C}`.

Reglas **no simples** de cada auxiliar:
- `A`: ninguna (todas son simples).
- `B`: ninguna (todas son simples).
- `C`: `C → a` y `C → b`.

Construimos la gramática nueva:
- Reglas de `A` = reglas no-simples de `{A, B, C}` = `a`, `b`. → `A → a | b`.
- Reglas de `B` = reglas no-simples de `{B, C}` = `a`, `b`. → `B → a | b`.
- Reglas de `C` = reglas no-simples de `{C}` = `a`, `b`. → `C → a | b`.

Resultado:
```
A → a | b
B → a | b
C → a | b
```

Ya no hay ninguna regla simple. `B` y `C` siguen existiendo, aunque después posiblemente queden inaccesibles si no se usan (otro pase del algoritmo 1 los limpiaría).

### 6.5. Ejemplo del PDF (expresiones aritméticas)

```
E → E + T | T
T → T * F | F
F → ( E ) | n
```

**Reglas simples:** `E → T` y `T → F`. Las otras son no-simples.

**Cálculo de `N`:**
- `N_E = {E, T, F}` (E → T simple; T → F simple; transitividad).
- `N_T = {T, F}`.
- `N_F = {F}`.

**Reglas no simples** de cada auxiliar:
- `E`: `E → E + T`.
- `T`: `T → T * F`.
- `F`: `F → (E)`, `F → n`.

**Construcción de la nueva gramática:**

- Reglas de `E` = no-simples de `{E, T, F}` = `E + T`, `T * F`, `(E)`, `n`.
  ```
  E → E + T | T * F | (E) | n
  ```
- Reglas de `T` = no-simples de `{T, F}` = `T * F`, `(E)`, `n`.
  ```
  T → T * F | (E) | n
  ```
- Reglas de `F` = no-simples de `{F}` = `(E)`, `n`.
  ```
  F → (E) | n
  ```

**Gramática final:**
```
E → E + T | T * F | (E) | n
T → T * F | (E) | n
F → (E) | n
```

¿Ves cómo la jerarquía `E/T/F` se ha "aplanado"? `E` ahora sabe hacer todo directamente. El lenguaje es el mismo.

### 6.6. Trampas habituales

- **Olvidar que `A ∈ N_A`.** Entonces no heredas tus propias reglas no-simples y pierdes reglas buenas.
- **Copiar también las reglas simples.** El algoritmo explícitamente dice "si **no es simple**". Las simples no se copian (se quedan fuera).
- **Olvidar el cierre transitivo.** Si `A → B` y `B → C`, entonces `C ∈ N_A`. No te limites a los vecinos directos.
- **Aplicar el algoritmo a una gramática que aún tiene ε.** Los resultados son erróneos. Primero ε, luego simples.

---

## 7. Algoritmo 4 — Eliminar recursión por la izquierda

### 7.1. ¿Qué es y por qué duele?

Recordatorio: una gramática tiene **recursión directa por la izquierda** si hay una regla `A → Aα`, y **recursión indirecta por la izquierda** si `A ⇒⁺ Aα` pasando por varios pasos.

**Por qué duele**: los parsers LL(1) entran en **bucle infinito** intentando expandir `A`, porque en cada expansión vuelve a aparecer `A` al principio y el token en la entrada sigue siendo el mismo.

**Solución:** convertir recursión izquierda en recursión **derecha**, que LL(1) sí tolera sin problemas (el token se consume antes de volver a recursar).

### 7.2. Caso directo simple: la transformación mágica

Tenemos:
```
A → A α | β           (α y β no vacíos; A no es prefijo de β)
```

Significa: "una `A` es una `A` seguida de `α`, o bien es una `β`". Las cadenas que genera son:

```
β
β α
β α α
β α α α
...
```

O sea, `β` seguida de cero o más `α`s. Esto lo podemos escribir **sin recursión izquierda** así:

```
A  → β A'
A' → α A' | ε
```

Lee en voz alta: "una `A` es una `β` seguida de una cola; la cola es `α` seguida de más cola, o nada". La cola es **recursiva por la derecha**, que es inofensivo.

**Verificación con ejemplo:** `E → E + T | T`. Aquí `A = E`, `α = +T`, `β = T`. Aplicamos la transformación:

```
E  → T E'
E' → + T E' | ε
```

Genera exactamente lo mismo que antes (`T`, `T+T`, `T+T+T`, …) pero sin recursión izquierda. Comprobación:
```
E ⇒ T E' ⇒ T + T E' ⇒ T + T + T E' ⇒ T + T + T     (E' → ε al final)
```
Cuadra.

### 7.3. Caso directo general: varias alternativas

Si hay varias recursivas y varias no recursivas:

```
A → A α₁ | A α₂ | … | A α_p | β₁ | β₂ | … | β_q
```

La transformación es:

```
A  → β₁ A' | β₂ A' | … | β_q A'
A' → α₁ A' | α₂ A' | … | α_p A' | ε
```

**Idea:** igual que antes, solo que ahora puedes empezar con cualquier `β_j` y encadenar cualquier `α_i` en la cola. El ε final garantiza que puedes parar.

### 7.4. Caso indirecto: el algoritmo con numeración

A veces la recursión no está en una sola regla, sino que aparece al encadenar dos o más auxiliares. Ejemplo:

```
A₁ → A₂ a | b
A₂ → A₁ c | d
```

`A₁` no tiene recursión directa (sus reglas empiezan por `A₂` o `b`, no por `A₁`), pero:

```
A₁ ⇒ A₂ a ⇒ A₁ c a       ← apareció A₁ al principio
```

Recursión **indirecta**. Hay que quitarla.

**Algoritmo (en cristiano):**

```
Entrada: gramática sin ε, sin símbolos inútiles, sin reglas simples.

Numera los auxiliares como A_1, A_2, ..., A_n (en el orden que quieras,
                                                pero una vez elegido, respétalo).

para i := 1 hasta n:
    para j := 1 hasta i-1:
        para cada regla A_i → A_j α (que empieza por un auxiliar "anterior"):
            sustitúyela por A_i → β_k α  para cada regla actual  A_j → β_k
            (es decir, sustituye el A_j inicial por todas sus expansiones actuales)
    
    # Tras el bucle interno, las reglas de A_i solo empiezan por:
    #   - terminales,
    #   - A_i (recursión directa), o
    #   - auxiliares A_k con k > i (posteriores).
    
    elimina la recursión directa de A_i con el algoritmo del 7.2-7.3
    (introduciendo un nuevo auxiliar A_i').
```

**Clave conceptual:** el algoritmo **transforma** recursión indirecta en recursión directa (sustituyendo los auxiliares "anteriores" por sus expansiones) y **luego** elimina esa directa con la transformación de 7.2. Después del bucle externo, **nadie** tiene recursión por la izquierda (ni directa ni indirecta).

### 7.5. Ejemplo completo

```
A₁ → A₂ a | b
A₂ → A₁ c | d
```

Numeramos: `A₁`, `A₂` (ya venían así). Aplicamos el algoritmo.

**Iteración `i = 1`:**
- Bucle interno: `j` va de 1 a 0. **No se ejecuta** (rango vacío).
- ¿Recursión directa en `A₁`? Sus reglas: `A₁ → A₂ a | b`. `A₂ a` empieza por `A₂` (que es **posterior** en la numeración, `2 > 1`), `b` es terminal. Ninguna empieza por `A₁`. **No hay recursión directa**. No hacemos nada.

Estado tras `i = 1`:
```
A₁ → A₂ a | b
A₂ → A₁ c | d
```
Sin cambios.

**Iteración `i = 2`:**
- Bucle interno: `j = 1`.
  - ¿Alguna regla de `A₂` empieza por `A₁`? Sí: `A₂ → A₁ c`.
  - Sustituimos expandiendo `A₁` con sus reglas **actuales**: `A₁ → A₂ a | b`. Por cada una de esas dos alternativas, generamos una nueva regla para `A₂`:
    - `A₂ → A₂ a c` (del `A₁ → A₂ a` seguido de `c`)
    - `A₂ → b c` (del `A₁ → b` seguido de `c`)
  - La regla original `A₂ → A₁ c` se **reemplaza** por esas dos. La regla `A₂ → d` se queda.
  
  Estado actual de `A₂`:
  ```
  A₂ → A₂ a c | b c | d
  ```

- ¿Recursión directa en `A₂`? Sí: `A₂ → A₂ a c`. Aplicamos la transformación del 7.3:
  - `A = A₂`, recursivas: `α₁ = a c`. No recursivas: `β₁ = b c`, `β₂ = d`.
  - Nuevas reglas:
    ```
    A₂  → b c A₂' | d A₂'
    A₂' → a c A₂' | ε
    ```

**Gramática final** (sin recursión por la izquierda):
```
A₁  → A₂ a | b
A₂  → b c A₂' | d A₂'
A₂' → a c A₂' | ε
```

**Verificación:** la cadena `bca` estaba en el lenguaje original (`A₁ ⇒ A₂ a ⇒ A₁ c a ⇒ b c a`). ¿Sigue estando? Sí:
```
A₁ ⇒ A₂ a ⇒ b c A₂' a ⇒ b c a       (tomando A₂' → ε)
```
Perfecto.

### 7.6. Trampas habituales

- **Confundir `α` y `β`.** `α` es la "cola recursiva" (lo que acompaña a la `A` repetida). `β` es la parte "no recursiva" (por donde empezamos). No los mezcles.
- **Olvidar el `ε` en la cola.** Sin `A' → ε`, la cadena nunca termina.
- **Usar reglas "antiguas" en la sustitución.** El PDF dice "reglas **actuales**": cuando expandes `A_j`, usas sus reglas en el estado actual del proceso, no las originales.
- **Numerar mal.** Cualquier numeración funciona, pero algunas generan muchas más sustituciones que otras. No te angusties por ello: en un examen con 2-3 auxiliares da igual.
- **Saltarte la eliminación directa tras el bucle interno.** El algoritmo tiene **dos partes por cada `i`**: (a) sustituir auxiliares anteriores, (b) eliminar la recursión directa. Si solo haces (a), te queda recursión directa sin quitar.

---

## 8. Algoritmo 5 — Factorización por la izquierda

### 8.1. La idea

Si dos (o más) reglas de un mismo auxiliar comparten un **prefijo común** en sus lados derechos, el parser LL(1) no puede decidir cuál aplicar mirando solo un token: ambas empiezan igual.

**Solución:** sacar el prefijo común fuera y dejar que un nuevo auxiliar decida qué va "después" del prefijo.

### 8.2. La transformación mágica

Tenemos:
```
A → α β₁ | α β₂ | … | α β_p
```

donde `α` es el prefijo común (no vacío) y `β_1, …, β_p` son las "colas" distintas.

Se sustituye por:
```
A   → α A_1
A_1 → β_1 | β_2 | … | β_p
```

Leído en cristiano: "primero genera `α`, luego delega la elección de qué viene después al nuevo auxiliar `A_1`". Ahora el parser **primero** emite `α` sin dudar, y **cuando tenga que decidir** (al llegar a `A_1`), verá un token distinto según la alternativa, y podrá elegir bien.

### 8.3. Ejemplo clásico: el if-then-else

```
S → if E then S else S | if E then S | a
```

Las dos primeras reglas comparten el prefijo `if E then S`. Factorizamos:

```
S   → if E then S S_1 | a
S_1 → else S | ε
```

Ahora:
- Si el parser ve `if`, sabe que aplica `S → if E then S S_1` y procede.
- Cuando llegue a `S_1`, mira el siguiente token: si es `else`, aplica `S_1 → else S`; si no, aplica `S_1 → ε`.

⚠️ **Nota importante:** esta gramática factorizada **sigue teniendo un problema de ambigüedad** (el famoso **dangling else**), porque cuando hay `else` anidados no está claro a qué `if` se asocian. Factorizar es **necesario pero no siempre suficiente** para que algo sea LL(1). La ambigüedad se arregla con otras técnicas (precedencia, reescritura).

### 8.4. Otro ejemplo: palabras que empiezan igual

```
A → read id | read list | read array
```

Las tres empiezan por `read`. Factorizamos con `α = read`:

```
A   → read A_1
A_1 → id | list | array
```

### 8.5. ¿Y si tras factorizar aparecen nuevos prefijos comunes?

Ocurre a veces. Simplemente **repites el algoritmo** sobre el auxiliar nuevo `A_1`. Iteras hasta que no queden prefijos compartidos.

### 8.6. Trampas habituales

- **Factorizar un prefijo trivial (`ε`).** No cuenta. El prefijo común tiene que ser al menos un símbolo.
- **Dejar de factorizar a medias.** Tras factorizar, mira si el auxiliar nuevo tiene también prefijos comunes. Si sí, sigue.
- **Confundir factorización con eliminación de recursión izquierda.** Son problemas distintos. Una gramática puede necesitar uno, el otro, o ambos.
- **Olvidarte de que los auxiliares nuevos (`A_1`, `S_1`, …) también van a aparecer** en las tablas posteriores (CABECERAS, SIGUIENTES, TASP).

---

## 9. Poniéndolo todo junto: pipeline completo

Imagina que te dan esta gramática "cruda":

```
S → a A b | a A c
A → A d | ε
B → b B          ← ¿accesible?
```

Aplicamos **todos los algoritmos en orden**:

### Paso 1: inútiles

**Terminables:** `A → ε` → `A` terminable. Luego `S → aAb` → `S` terminable (porque `A` ya lo es y el resto son terminales). `B → bB` → depende de `B`, que nunca se marcó. **`B` no terminable**.

Tiramos `B`:
```
S → a A b | a A c
A → A d | ε
```

**Accesibles:** marcamos `S`, luego `A`. Ya no queda `B`. Accesibles: `{S, A}`. Todo está accesible. Nada que tirar.

Resultado tras paso 1:
```
S → a A b | a A c
A → A d | ε
```

### Paso 2: ε

**Anulables:** `A → ε` → `A` anulable directamente. Ronda 2: `S → aAb` no (terminales por medio). `S → aAc` no. Fin. Anulables: `{A}`.

Procesamos cada regla:
- `S → a A b`: anulables en el lado derecho: `A`. Combinaciones: `aAb`, `ab`. Añadimos ambas.
- `S → a A c`: combinaciones: `aAc`, `ac`. Añadimos ambas.
- `A → A d`: anulables: `A`. Combinaciones: `Ad`, `d`. **No** hay regla ε, así que no se añade nada vacío.
- `A → ε`: **se borra**.

`S` no es anulable, así que no hace falta `S'`.

Resultado tras paso 2:
```
S → a A b | a b | a A c | a c
A → A d | d
```

### Paso 3: reglas simples

Miramos si hay reglas de la forma `X → Y` (un único auxiliar). No hay ninguna. **Nada que hacer.**

### Paso 4: recursión izquierda

Recursión directa en `A`: `A → A d`. Aplicamos el caso directo:
- `α = d`, `β = d`. Espera, eso no está bien. Relee las reglas: `A → A d | d`. Aquí `α = d` y `β = d`. Aplicamos:
  ```
  A  → d A'
  A' → d A' | ε
  ```

¿Y `S`? `S → a A b | a b | a A c | a c`. Ninguna empieza por `S`. No hay recursión directa para `S`. Tampoco indirecta (revisa: de `S` se puede llegar a `A`, pero no se puede volver a `S`).

Resultado tras paso 4:
```
S  → a A b | a b | a A c | a c
A  → d A'
A' → d A' | ε
```

### Paso 5: factorización

Miramos los lados derechos de `S`. Todas empiezan por `a`. Hay más: `aAb` y `ab` comparten prefijo `a`; `aAc` y `ac` también. Pero en realidad **las cuatro** comparten el prefijo `a`. Factorizamos:

```
S  → a S_1
S_1 → A b | b | A c | c
```

Ahora en `S_1` hay dos grupos de prefijos comunes:
- `A b` y `A c` comparten `A`.
- `b` (solo). 
- `c` (solo).

Podríamos factorizar `A b | A c` por el prefijo `A`:
```
S_1 → A S_2 | b | c
S_2 → b | c
```

Ya no hay más prefijos comunes. Fin.

**Gramática totalmente preparada:**
```
S   → a S_1
S_1 → A S_2 | b | c
S_2 → b | c
A   → d A'
A'  → d A' | ε
```

Y ya puedes calcular CABECERAS, SIGUIENTES y construir la TASP para saber si es LL(1).

---

## 10. Checklist y consejos finales

### Lo que tienes que saber hacer sin pensar

- [ ] Recitar el **orden obligatorio**: Inútiles → ε → Simples → Recursión izq → Factorizar.
- [ ] **Terminables**: marcar auxiliares cuyas reglas tienen solo terminales, y propagar hasta punto fijo.
- [ ] **Accesibles**: BFS desde `S` por las reglas, marcando auxiliares.
- [ ] Calcular **anulables** y aplicar el algoritmo de eliminación de ε con las `2^k` combinaciones.
- [ ] Recordar el caso especial **`S' → S | ε`** cuando `S` es anulable.
- [ ] Calcular `N_A` (cierre transitivo, incluido `A` mismo) para eliminar reglas simples.
- [ ] Transformar `A → Aα | β` en `A → βA'; A' → αA' | ε`.
- [ ] Aplicar el algoritmo indirecto con numeración, sustituyendo por las reglas **actuales**.
- [ ] Factorizar prefijos comunes **de forma repetida** hasta que no queden.

### Los cinco errores más frecuentes en examen

1. **Olvidar que el orden importa.** Si eliminas simples antes de ε, los resultados son erróneos.
2. **Olvidar `S'`** cuando el axioma era anulable — pierdes la cadena vacía del lenguaje.
3. **Incluir tu propio `A` en `N_A`** (o más bien, **olvidarlo**). `A ∈ N_A` siempre.
4. **Confundir recursión directa con indirecta** y aplicar mal el algoritmo.
5. **Dejar de factorizar a medias**, cuando el nuevo `A_1` tiene también prefijos comunes.

### El truco de la noche anterior

Coge una gramática de los ejercicios y **haz el pipeline completo a mano** sin mirar. Si al acabar:
- ya no hay símbolos inútiles
- ya no hay reglas ε
- ya no hay reglas simples
- ya no hay recursión por la izquierda
- ya no hay prefijos comunes

entonces **puedes calcular CABECERAS, SIGUIENTES y construir la TASP**. Esa es la secuencia que se evalúa en el examen.

---

## 11. Glosario de notación (para no perderte)

| Símbolo/palabra | Significado |
|---|---|
| `G = (Σ_T, Σ_A, P, S)` | Gramática: terminales, auxiliares, producciones, axioma |
| `Σ_T*` | Cadenas formadas solo por terminales (posiblemente vacías) |
| `Σ⁺` | Cadenas **no vacías** (al menos un símbolo, da igual cuál) |
| `ε` | Cadena vacía |
| `A ⇒* x` | De `A` puedes llegar a `x` en cero o más pasos |
| `A` terminable | Existe `A ⇒* x` con `x ∈ Σ_T*` |
| `A` accesible | Existe `S ⇒* αAβ` |
| `A` útil | Terminable **y** accesible |
| `A` anulable | Existe `A ⇒* ε` |
| Regla simple | `A → B`, un único auxiliar en el lado derecho |
| `N_A` | `{B ∈ Σ_A : A ⇒* B}` por reglas simples (incluye `A`) |
| `P` | Producciones originales |
| `P'` | Producciones tras una transformación |
| `A'`, `A₁`, `S'` | Auxiliares nuevos introducidos por los algoritmos |

---

## 12. Último consejo

Este tema es **puramente mecánico**: son cinco algoritmos, cada uno con pasos muy concretos y una trampa típica. **No hay nada que "intuir"**: se aplica el algoritmo y punto. Lo único importante es:

1. **Saber el orden** (IεSRF).
2. **Saber qué hace cada algoritmo** (y recordarlo con una frase corta).
3. **Hacerlo a mano varias veces** para automatizarlo.

En el examen no te van a pedir "ejecuta los cinco algoritmos en orden" — eso sería demasiado largo para 30 minutos. Pero **sí** te pueden dar una gramática "ligeramente sucia" y esperar que **tú mentalmente identifiques** las patologías (recursión izquierda, prefijos comunes) y justifiques por qué no es LL(1). Para eso necesitas reconocer los cinco patrones de suciedad al vuelo.

**Si has leído hasta aquí y has hecho los ejemplos a mano, ya tienes el tema dominado.** Pasa ahora a la guía de 3.2 (CABECERAS, SIGUIENTES y TASP), que es la que de verdad cae en el Problema 1 del examen.
