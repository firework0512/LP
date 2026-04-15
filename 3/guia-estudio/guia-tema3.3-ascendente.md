# Guía de Estudio — Tema 3.3. Análisis Sintáctico Ascendente (versión "para tontos")

> Lenguajes de Programación · 3º GII · UVa
> **Versión extendida, de cero**. Te explico todo como si nunca hubieras oído hablar de esto.

Antes de leer nada, una advertencia: **esto se entiende haciéndolo con boli y papel**, no leyéndolo con los ojos. Cada traza, cada pila, cada "desplaza/reduce" — **reprodúcelo a mano**. Si lo haces así, la guía te cuesta unas 2 horas y sales listo para enfrentarte al Tema 3.4 (que es el que de verdad cae en el examen). Si solo la lees por encima, ni te enteras.

Y otra cosa antes de empezar: el Tema 3.3 **no se examina directamente**, pero sin entenderlo el Tema 3.4 es chino mandarín. Es la base conceptual. Todo lo que veas aquí lo vas a volver a ver en 3.4 con estados y tablas — pero si ahora entiendes el "por qué", luego entenderás el "cómo".

---

## 0. ¿De qué va esto? (la analogía del puzle al revés)

Imagina que tienes un **puzle de 1000 piezas** ya montado, y yo te lo dejo encima de la mesa hecho trizas, pieza por pieza, alineadas en una fila. Tu tarea: volver a montarlo.

Tienes dos estrategias:

- **Estrategia "de arriba abajo"** (descendente, Tema 3.2): "Sé que el resultado final es una caja con un paisaje. Un paisaje tiene cielo, montaña y río. El cielo tiene nubes y sol. Las nubes son 15 piezas concretas…" Vas **partiendo de la idea completa** y bajando a los detalles hasta llegar a las piezas reales.
- **Estrategia "de abajo arriba"** (ascendente, este tema): "Tengo esta pieza. Al lado tengo otra que encaja. Las junto. Ahora tengo un trocito. Al lado hay otro trocito compatible. Lo pego. Y así voy juntando grupitos cada vez más grandes, hasta que al final me queda **una sola cosa**: el puzle entero."

El análisis sintáctico **ascendente** es exactamente eso: tienes una fila de **tokens** (las piezas que te ha dado el analizador léxico) y vas **juntando grupitos** que reconoces como "eso es la parte derecha de una regla" y los **sustituyes** por el no terminal de la izquierda. Grupito a grupito, reducción a reducción, el árbol crece desde las hojas (los tokens) hacia la raíz (el axioma `S`). Cuando al final te queda **un único símbolo `S`**, **aceptas**: la cadena pertenece al lenguaje.

Otra analogía: **LEGO al revés**. Si montar un LEGO normal es descendente ("instrucción 1: pon 4 piezas 2x2 aquí"), el análisis ascendente es "me das la figura acabada, la desmontas pieza a pieza, y yo voy anotando qué montas cada vez". La **secuencia de reducciones** que hace el parser ascendente es, literalmente, una derivación leída **al revés**.

Cuatro palabras clave que vas a ver mil veces en este tema:

| Palabra | Traducción corta | Analogía |
|---------|------------------|----------|
| **desplazar** (shift) | "empuja el siguiente token a la pila" | Coger otra pieza del montón y ponerla encima de tu montón de trabajo |
| **reducir** (reduce) | "sustituye un grupito de la cima de la pila por un no terminal" | Juntar varias piezas pequeñas en un bloque mayor |
| **manija** (handle, mango, pivote) | "el grupito que hay que reducir ahora mismo" | El conjunto concreto de piezas que toca pegar en este momento |
| **aceptar** (accept) | "he terminado, la cadena es válida" | El puzle está montado |

Si entiendes estas cuatro cosas, entiendes el 80% del tema. Lo demás son detalles.

---

## 1. Mapa del tema

```
 0. ¿De qué va? (puzle / LEGO al revés)
 1. Mapa del tema                          ← estás aquí
 2. Intuición: ascendente vs descendente   (la tabla comparativa)
 3. Derivación por la derecha (md)
    └── por qué el parser la reconstruye "al revés"
 4. Manija / mango / pivote (handle)
    └── qué es, cómo se ve, cómo se encuentra
 5. Algoritmo shift / reduce con pila + entrada
    ├── las 4 acciones (desplazar, reducir, aceptar, error)
    └── pseudocódigo del bucle principal
 6. Ejemplo trabajado completo (array [ num ptpt num ] of char)
    ├── traza paso a paso con pila, entrada y acción
    └── vista alternativa: secuencia de formas sentenciales
 7. Ejemplo que falla (decisión equivocada → bloqueo)
 8. Prefijos viables (el concepto-puente al Tema 3.4)
 9. Por qué hacen falta las tablas LR
10. Errores típicos
11. Checklist final
12. Glosario de notación
```

**Dónde encajan cada cosa**: las secciones 2–4 son **intuición y vocabulario**; la 5 es **el algoritmo**; las 6 y 7 son **ver el algoritmo en acción**; las 8–9 son **la motivación del Tema 3.4**. Si vas con prisa: 2, 4, 5, 6 son las imprescindibles; el resto completa el mapa.

---

## 2. Intuición: ascendente vs descendente

Vamos a empezar por lo más importante: **¿en qué se diferencia este tema del Tema 3.2?** El 3.2 estudia análisis descendente (LL(1), recursivo, con tabla predictiva). El 3.3 estudia análisis ascendente (LR, shift/reduce). Son **dos formas distintas** de resolver exactamente el mismo problema:

> "Dada una gramática `G` y una cadena `w`, decidir si `w ∈ L(G)` y, si lo está, construir su árbol sintáctico."

Pero **atacan el problema desde lados opuestos del árbol**:

```
    DESCENDENTE                  ASCENDENTE
    (Tema 3.2)                   (Tema 3.3)

         S                               S
         │                               ▲
         │  empieza aquí                 │  termina aquí
         ▼                               │
       [...]                           [...]
       /   \                           /   \
      /     \                         /     \
     a       B                       a       B
             │                               │
             ▼                               │
             c                               c
                                             ▲
                                             │
                                       empieza aquí
                                       (tokens)
```

La tabla comparativa que tienes que saber de memoria:

| Característica                        | Descendente (LL, top-down)                    | Ascendente (LR, bottom-up)                       |
|---------------------------------------|-----------------------------------------------|--------------------------------------------------|
| **Cómo crece el árbol**               | De la raíz hacia las hojas                    | De las hojas hacia la raíz                       |
| **Por dónde empieza**                 | Desde el axioma `S`                           | Desde la cadena de entrada `w`                   |
| **Operación principal**               | **Expandir** (sustituye un no terminal por su parte derecha) | **Reducir** (sustituye una parte derecha por su no terminal) |
| **Qué derivación construye**          | Derivación por la **izquierda** (mi)          | Derivación por la **derecha** invertida (md al revés) |
| **Qué pila usa**                      | Normalmente implícita (recursión) o explícita con símbolos pendientes | **Explícita**, con lo ya leído |
| **Recursión por la izquierda**        | **No tolera** (bucle infinito sin consumir tokens) | **Sí tolera** |
| **Prefijos comunes**                  | No tolera (hay que factorizar) | Sí los tolera (hasta cierto punto) |
| **Potencia**                          | Menor: `LL(k) ⊊ LR(k)`                        | Mayor: reconoce más lenguajes                    |
| **Facilidad de escribir a mano**      | Muy fácil (analizador recursivo)              | Incómodo a mano (tablas grandes)                 |
| **Generadores automáticos**           | ANTLR, JavaCC                                 | **yacc / bison / SLY**                           |
| **Tolerancia a gramáticas "crudas"** | Baja: exige factorizar y eliminar recursión izquierda | Alta: come casi cualquier gramática sin preparar |

**La frase que resume todo esto**, y que no puedes olvidar:

> El análisis **descendente** intenta **adivinar** qué regla aplicar antes de ver los tokens. El análisis **ascendente** **espera a verlos** y reconstruye qué regla se usó *después*.

Por eso el ascendente es más potente: **no tiene que adivinar nada**, solo reconocer. Y por eso tolera cosas que el descendente no soporta (recursión izquierda, por ejemplo).

### Idea visual: cómo avanzan los dos parsers

**Descendente**, con la regla `S → a B` y `B → c`, sobre la cadena `ac`:

```
paso 0:   S              ← empezamos con el axioma
paso 1:   a B            ← expandimos S → aB
paso 2:     B            ← casamos la 'a' con el token de entrada
paso 3:     c            ← expandimos B → c
paso 4:     ·            ← casamos la 'c', entrada vacía → OK
```

**Ascendente**, misma gramática, misma cadena:

```
paso 0:   a c            ← empezamos con los tokens
paso 1:   a B            ← reducimos c → B
paso 2:   S              ← reducimos aB → S; nos queda S → OK
```

Ambos construyen el mismo árbol; simplemente van de extremos opuestos.

---

## 3. Derivación por la derecha (md) y por qué el parser la reconstruye al revés

Esta sección es **teórica pero importantísima**. Es la razón por la que los analizadores LR funcionan. Léela despacio.

### 3.1. Recordatorio: derivación por la izquierda vs por la derecha

Dada una gramática, una **derivación** es una secuencia de pasos en los que vas sustituyendo no terminales por sus partes derechas hasta llegar a una cadena de solo terminales. Cuando en un paso tienes varios no terminales candidatos, tienes dos estrategias naturales:

- **Por la izquierda (mi = most-left, leftmost)**: en cada paso reescribes el no terminal **más a la izquierda** de la forma sentencial actual.
- **Por la derecha (md = most-right, rightmost)**: en cada paso reescribes el no terminal **más a la derecha**.

Ejemplo con `E → E + E | E * E | id` y cadena `id + id * id`:

```
Derivación por la IZQUIERDA (mi):
   E
 ⇒ E + E        (expandimos la E de más a la izquierda)
 ⇒ id + E       (la E de más a la izquierda es 'id')
 ⇒ id + E * E
 ⇒ id + id * E
 ⇒ id + id * id

Derivación por la DERECHA (md):
   E
 ⇒ E + E        (expandimos la E de más a la derecha, es decir, la segunda E)
 ⇒ E + E * E    (otra vez la de más a la derecha)
 ⇒ E + E * id
 ⇒ E + id * id
 ⇒ id + id * id
```

**Fíjate**: las dos derivaciones producen la misma cadena final, y usan las mismas reglas (en distinto orden). Pero la **secuencia de pasos intermedios es distinta**.

### 3.2. ¿Por qué los LR invierten la derivación por la DERECHA?

Aquí está la pregunta importante del tema. ¿Por qué el análisis ascendente reconstruye una derivación por la derecha **invertida**, y no una por la izquierda?

La respuesta corta: **porque el parser lee los tokens de izquierda a derecha**.

La respuesta larga, con dibujo:

```
        tokens ya leídos  │  tokens aún por leer
   ───────────────────────┼──────────────────────►
                         pila                entrada
```

El parser lee un token y lo empuja en la pila (o no). Tarde o temprano, la cima de la pila contiene **la parte derecha entera de alguna regla** y el parser **reduce**: sustituye esa parte derecha por su no terminal.

Ahora, pensemos: **justo antes** de reducir, la forma sentencial completa del momento es:

```
   [símbolos en la pila] [tokens que aún no se han leído]
          α β                     w
```

La manija (lo que se va a reducir) es `β`. **Todo lo que hay después de `β`** (es decir, `w`) son **terminales sin procesar**. Y eso tiene un nombre técnico: es **una cola de solo terminales a la derecha de la manija**.

Ahora la clave. Una **forma sentencial derecha** (lo que obtienes al hacer una derivación por la derecha) tiene exactamente esa propiedad: **todo lo que hay a la derecha del no terminal que se acaba de expandir son terminales**. Porque si derivamos siempre por la derecha, a la derecha nunca queda un no terminal pendiente.

Por tanto:

> La forma sentencial que tiene el parser ascendente en cada paso es **exactamente una forma sentencial derecha**. Y cada reducción lo lleva de una forma sentencial derecha a la **anterior** en la derivación por la derecha.

Leído al revés:

> Si concatenas pila + entrada paso a paso, obtienes una secuencia de formas sentenciales derechas que, en orden inverso, **es una derivación por la derecha** de `w` desde `S`.

**Si en lugar de eso intentaras invertir una derivación por la izquierda**, al leer los tokens de izquierda a derecha te quedaría **basura no procesada a la izquierda de la manija**. Tendrías que saltar hacia atrás, y la pila ya no te serviría. Por eso los LR van por la derecha: **es lo único que casa con "leer de izquierda a derecha + usar pila"**.

De aquí nace el nombre **LR(k)**:

- **L** = *Left to right*: leemos los tokens de izquierda a derecha.
- **R** = *Rightmost derivation*: reconstruimos una derivación por la derecha (invertida).
- **k** = número de tokens de *look-ahead* que podemos mirar para decidir (típicamente 0, 1, o excepcionalmente más).

### 3.3. Ejemplo: la misma derivación md leída al revés

Tomemos la gramática:

```
(1) S → c S A d
(2) S → d
(3) A → a B
(4) A → a
(5) B → a
(6) B → b
```

(Es la gramática que usa el PPT en el ejemplo con estados.) Consideremos la cadena `c d a d`. Una derivación **por la derecha** es:

```
S
⇒d  c S A d       (aplicamos 1: S → cSAd, la última S de la forma actual era S)
⇒d  c S a d       (aplicamos 4: A → a, expandimos la A de más a la derecha)
⇒d  c d a d       (aplicamos 2: S → d, expandimos la S de más a la derecha)
```

Ahora **léela del final al principio**:

```
c d a d
→ c S a d      (reducir 2: d → S)
→ c S A d      (reducir 4: a → A)
→ S            (reducir 1: cSAd → S)
```

Eso es **exactamente lo que hará el parser ascendente** cuando le demos la cadena `c d a d`. Y cada flecha `→` corresponde a **reducir** por una regla. La secuencia de reglas aplicadas, en ese orden, es `2, 4, 1` — y ese es el orden inverso al de la derivación por la derecha.

**Moraleja**: el parser ascendente no construye la derivación en el orden natural; la construye **del final al principio**, paso a paso, cada reducción añadiendo un paso más arriba en la secuencia.

---

## 4. Manija / mango / pivote (handle): el concepto más importante del tema

Las tres palabras (**manija**, **mango**, **pivote**) significan lo mismo. El PPT usa sobre todo "pivote", el libro de Aho usa "handle", y en castellano técnico se suele decir "manija" o "mango". En esta guía las voy a mezclar para que te acostumbres a las tres.

### 4.1. Intuición

La **manija** es, literalmente, **"el grupito que toca reducir ahora"**. Es un trozo contiguo de la forma sentencial actual tal que:

- coincide con la parte derecha `β` de alguna regla `A → β`,
- si lo sustituyes por `A`, obtienes **la forma sentencial derecha anterior** en la derivación.

Es decir, la manija es **el sitio donde acaba de aplicarse la última regla** (leyendo la derivación hacia delante) o, equivalentemente, **el sitio donde hay que deshacer la próxima reducción** (leyendo hacia atrás).

Analogía: si piensas que estás **desmontando un LEGO** desde arriba, la manija es **el bloquecito que toca soltar ahora mismo**, el que está en la superficie. No sirve agarrar uno del interior — tiene que ser uno que esté "a mano".

### 4.2. Definición formal

> Dada una forma sentencial derecha `αβw`, donde `w ∈ Σ*` (solo terminales), una **manija** es un par formado por:
> - una producción `A → β` de la gramática, y
> - una posición concreta de `β` dentro de `αβw`,
>
> tal que al sustituir esa ocurrencia de `β` por `A` obtenemos la forma sentencial derecha anterior en la derivación por la derecha, es decir:
>
> ```
>    S ⇒*d α A w ⇒d α β w
> ```

Lo importante de la definición: **a la derecha de la manija solo hay terminales**. Si hubiera un no terminal a la derecha de la manija, significaría que la derivación por la derecha no habría expandido esa posición todavía, y la manija estaría mal situada.

### 4.3. Dibujito

```
Forma sentencial derecha:
┌───────────────┬──────────┬───────────────────┐
│       α       │    β     │         w         │
│ (lo que haya  │ la       │ cola de SOLO      │
│  a la izqda,  │ manija,  │ terminales, aún   │
│  puede ser    │ = la     │ por leer)         │
│  lo que sea)  │ próxima  │                   │
│               │ reducción│                   │
└───────────────┴──────────┴───────────────────┘
                    │
                    │ A → β
                    ▼
┌───────────────┬──────────┬───────────────────┐
│       α       │    A     │         w         │
└───────────────┴──────────┴───────────────────┘
```

Fíjate que `α` puede tener una mezcla de terminales y no terminales, pero `w` es **siempre solo terminales**. Esa es la propiedad clave.

### 4.4. Cómo la ve el PPT (notación `═> mi`)

En las transparencias, una reducción aparece como una flecha con la etiqueta `═> mi` (reducción `i`) desde el pivote hasta el no terminal que lo sustituye. Por ejemplo:

```
array [ num ptpt num ] of char
         └─────┬─────┘
         pivote (= la manija)
               │
               │ ═> r6    (reducir por la regla 6: simple → num ptpt num)
               ▼
array [ simple ] of char
```

Es sencillamente "tachar el grupito y escribir encima el no terminal".

### 4.5. Ejemplo: identificar manijas a ojo

Toma la gramática:

```
(1) E → E + T
(2) E → T
(3) T → T * F
(4) T → F
(5) F → ( E )
(6) F → id
```

Y considera la forma sentencial derecha:

```
E + T * id
```

¿Cuál es la manija? Vamos a pensarlo. A la derecha de dónde sea que esté la manija solo puede haber terminales. Aquí, los terminales son `+`, `*`, `id`. Candidatos:

- ¿`E`? No, porque es un único no terminal — coincidiría con la regla `E → E`, que no existe.
- ¿`T`? No, porque es un único no terminal; **podría** coincidir con `E → T` (regla 2), pero entonces a la derecha de la manija (que sería el `T`) queda `* id`, que sí son terminales. Espera, **podría ser**. Pero no: si reducimos `T → E`, obtenemos `E + E * id`, que **no** es una forma sentencial derecha válida, porque el segundo `E` no fue el último no terminal expandido. Intuitivamente: si hay algo a la derecha del candidato, el candidato **no** es manija (a menos que la derivación encaje). Vamos a la siguiente.
- ¿`id`? Sí. Coincide con `F → id` (regla 6). Si sustituimos `id` por `F`, obtenemos `E + T * F`. ¿Es una forma sentencial derecha previa? Vamos a verlo: de `E + T * F` podemos aplicar `F → id` por la derecha y llegar a `E + T * id`. **Sí**. Es la manija correcta.

Resultado: la manija de `E + T * id` es **el `id` del final**, y la regla es **`F → id`**. La reducción nos lleva a `E + T * F`.

**Una propiedad que vale oro**: para encontrar la manija en gramáticas no ambiguas, te basta con **mirar el fondo de tu pila de trabajo**, porque lo que haya a la derecha (lo que queda en la entrada) son solo terminales por definición. No necesitas explorar el árbol entero. Esta es la razón por la que una pila basta para hacer el análisis.

### 4.6. Trampas habituales

1. **Confundir "parte derecha de alguna regla" con "manija".** No cualquier trozo que case con una parte derecha es manija. Solo es manija si al reducirlo obtienes la forma sentencial derecha **anterior correcta**. En gramáticas ambiguas puede haber varios candidatos; la manija "correcta" es la que sigue la derivación deseada.
2. **Pensar que la manija está siempre al principio o siempre al final.** No. Está donde la derivación por la derecha la puso. Pero **siempre** pasa que a su derecha solo hay terminales (porque estamos en forma sentencial derecha).
3. **Confundir "identificar" la manija con "encontrar" la manija.** Identificar en teoría (mirando toda la cadena) es fácil. Encontrarla **mientras** analizas, **sin haber leído toda la entrada**, es el problema duro que resuelve LR con estados.

---

## 5. El algoritmo shift/reduce con pila + entrada

Ahora que tenemos la idea (reducir manijas) y el vocabulario (manija, forma sentencial derecha), vamos al algoritmo concreto.

### 5.1. La estructura del analizador

Un analizador ascendente shift/reduce tiene tres componentes:

```
┌─────────────────────────────────┐       ┌─────────────────────────────────┐
│             PILA                │       │            ENTRADA              │
│ $ X1 X2 X3 ... Xn               │       │ a1 a2 a3 ... ak $               │
│         └─ cima                 │       │ └─ símbolo actual               │
│                                 │       │                                 │
│ Crece hacia la derecha.         │       │ Se consume de izquierda a       │
│ $ = fondo. Mezcla terminales    │       │ derecha. $ = fin de entrada.    │
│ y no terminales; forma un       │       │                                 │
│ **prefijo viable**.             │       │                                 │
└─────────────────────────────────┘       └─────────────────────────────────┘
                  │
                  │   (pila, símbolo_actual) → ACCIÓN
                  ▼
               ┌─────────────────┐
               │ TABLA DE CONTROL│   (en el Tema 3.3 está implícita,
               │                 │    en el Tema 3.4 se construye explícita)
               └─────────────────┘
```

Tres detalles clave:

- **El fondo de la pila** se marca con `$`. Crece hacia la derecha. Algunos libros la dibujan al revés (crece hacia arriba); en esta guía seguimos la convención del PPT: `$` a la izquierda, cima a la derecha.
- **El final de la entrada** se marca también con `$`. Ese marcador es **imprescindible**: sin él no podrías distinguir "la entrada ha terminado" de "aún queda algo".
- **Lo que hay en la pila** en cualquier momento es una mezcla de terminales (los tokens ya leídos pero aún no reducidos) y no terminales (los grupitos ya reducidos). Esa secuencia es, en todo momento, un **prefijo viable** (sección 8).

### 5.2. Las cuatro acciones

Un analizador shift/reduce solo puede hacer **cuatro cosas**:

#### (a) Desplazar (shift)

> Coger el símbolo actual de la entrada y empujarlo a la cima de la pila, avanzando el puntero de la entrada.

```
Antes:   pila = $ X1 X2 ...        entrada = a b c ... $
                                            ↑
Acción:  desplaza                           │
                                            ▼
Después: pila = $ X1 X2 ... a      entrada =   b c ... $
```

Analogía: "no sé aún qué hacer con esta pieza; la guardo en el montón por si luego me hace falta".

#### (b) Reducir (reduce por la regla `A → β`)

> Quitar `|β|` símbolos de la cima de la pila (que deben coincidir **exactamente** con `β`) y empujar en su lugar el no terminal `A`. El puntero de entrada **no se mueve**.

```
Antes:   pila = $ X1 X2 ... α β    entrada = w $     y existe A → β
Acción:  reduce por A → β
Después: pila = $ X1 X2 ... α A    entrada = w $     (entrada igual que antes)
```

Analogía: "este grupito de piezas forma un trozo más grande que ya reconozco; lo sustituyo por su nombre en mi montón".

**Punto crítico**: hay que quitar **exactamente** `|β|` símbolos. Si `β = X Y Z`, quitas tres. Si te equivocas en el número, la traza queda inservible.

#### (c) Aceptar (accept, √)

> Si la pila es `$ S` (solo el axioma) y la entrada es `$` (se acabó), **aceptar**. La cadena pertenece al lenguaje y la secuencia de reducciones realizadas es (en orden inverso) una derivación por la derecha de `w` desde `S`.

```
pila = $ S           entrada = $          →   OK (√)
```

Analogía: "el puzle está montado, enhorabuena".

#### (d) Error

> Ninguna de las tres acciones anteriores se puede aplicar en la configuración actual. La cadena no pertenece al lenguaje.

En el Tema 3.3 el error se detecta de forma informal ("no hay manera de reducir ni de desplazar con lo que queda"). En el Tema 3.4, el error es explícito: la casilla correspondiente de la tabla ACCIÓN está vacía (o marcada como "err").

### 5.3. Pseudocódigo del bucle principal

```
entrada: cadena w$ (terminada en $)
salida:  OK / ERROR

pila ← "$"
puntero ← inicio de w
repetir:
    sea a = símbolo actual de la entrada (el de la posición del puntero)
    sea X = cima de la pila
    consultar la TABLA para la configuración (estado_de_pila, a):

        caso DESPLAZAR:
            empujar a en pila
            avanzar puntero
        caso REDUCIR por A → β:
            quitar |β| símbolos de la pila (deben ser β)
            empujar A en pila
            (NO avanzamos puntero)
        caso ACEPTAR:
            devolver OK
        caso ERROR:
            devolver ERROR
```

En el Tema 3.3 la **TABLA** está "oculta": el parser la consulta a ojo, con pistas informales. En el Tema 3.4, la TABLA será **explícita** y se llamará **tabla ACCIÓN** (más otra tabla llamada **ir_a** para los gotos entre estados). Pero la estructura del bucle principal **es exactamente la misma**.

### 5.4. Dos preguntas que el Tema 3.3 deja abiertas

El PPT plantea explícitamente las dos preguntas que el Tema 3.3 **no** resuelve:

1. **¿Cuál es el pivote?** Es decir, ¿qué hay que reducir ahora mismo?
2. **¿Desplazar o reducir?** Si es reducir, **¿por qué regla concretamente?**

Y da una respuesta semi-formal:

> Conociendo la entrada ya leída (y las acciones ya realizadas), y (como mucho) el **siguiente símbolo** de entrada.

Es decir: la decisión se toma mirando **el estado actual de la pila** + **un único símbolo de look-ahead**. Esto es lo que luego, en el Tema 3.4, se formalizará como **"estado del DFA de prefijos viables"** (pila) + **"tabla ACCIÓN con look-ahead 1"** (siguiente símbolo).

Quédate con esta frase:

> El Tema 3.3 **plantea** el problema. El Tema 3.4 lo **resuelve**.

---

## 6. Ejemplo trabajado completo (gramática de tipos Pascal)

La gramática del PPT es la de **tipos simples de Pascal**, la misma que usa el libro de Aho. Numeramos las reglas:

```
(1) tipo   → simple
(2) tipo   → ^ simple                    (puntero a un simple)
(3) tipo   → array [ simple ] of tipo
(4) simple → integer
(5) simple → char
(6) simple → num ptpt num                (rango tipo 1..100 en Pascal)
```

Cadena de entrada (tras el análisis léxico):

```
array [ num ptpt num ] of char
```

Nuestro objetivo es analizarla ascendentemente y comprobar que pertenece al lenguaje.

### 6.1. Traza completa paso a paso

Vamos a llevar tres columnas: **pila** (con `$` al fondo, crece a la derecha), **entrada** (con `$` al final), y **acción**.

| Paso | Pila                              | Entrada                                 | Acción                                      |
|------|-----------------------------------|-----------------------------------------|---------------------------------------------|
| 0    | `$`                               | `array [ num ptpt num ] of char $`      | *inicial*                                   |
| 1    | `$ array`                         | `[ num ptpt num ] of char $`            | desplaza                                    |
| 2    | `$ array [`                       | `num ptpt num ] of char $`              | desplaza                                    |
| 3    | `$ array [ num`                   | `ptpt num ] of char $`                  | desplaza                                    |
| 4    | `$ array [ num ptpt`              | `num ] of char $`                       | desplaza                                    |
| 5    | `$ array [ num ptpt num`          | `] of char $`                           | desplaza                                    |
| 6    | `$ array [ simple`                | `] of char $`                           | **reduce 6** (`simple → num ptpt num`)      |
| 7    | `$ array [ simple ]`              | `of char $`                             | desplaza                                    |
| 8    | `$ array [ simple ] of`           | `char $`                                | desplaza                                    |
| 9    | `$ array [ simple ] of char`      | `$`                                     | desplaza                                    |
| 10   | `$ array [ simple ] of simple`    | `$`                                     | **reduce 5** (`simple → char`)              |
| 11   | `$ array [ simple ] of tipo`      | `$`                                     | **reduce 1** (`tipo → simple`)              |
| 12   | `$ tipo`                          | `$`                                     | **reduce 3** (`tipo → array [ simple ] of tipo`) |
| 13   | `$ tipo`                          | `$`                                     | **aceptar** (√)                             |

Esto coincide exactamente con la secuencia que aparece en el PPT: `desplaza, desplaza, desplaza, desplaza, desplaza, reduce 6, desplaza, desplaza, desplaza, reduce 5, reduce 1, reduce 3, OK`.

### 6.2. Comentario paso a paso (el "por qué" de cada decisión)

- **Pasos 1–5 (desplazar 5 veces seguidas).** Llegan los tokens `array [ num ptpt num`. Ninguno de ellos por sí solo (ni en grupo parcial) coincide con la parte derecha de ninguna regla. Solo nos queda empujarlos y seguir leyendo. Nota: `num` solo no es suficiente para reducir por `simple → num ptpt num`; hay que esperar a tener la terna completa.
- **Paso 6 (reduce 6).** Ahora sí: en la cima de la pila tenemos `num ptpt num`, que coincide exactamente con la parte derecha de la regla (6). Reducimos. En la pila queda `$ array [ simple`.
- **Pasos 7–9 (desplazar 3 veces).** Leemos `] of char`. De nuevo, no hay parte derecha completa en la cima. Seguimos desplazando.
- **Paso 10 (reduce 5).** La cima termina en `char`, que es la parte derecha de la regla (5). Reducimos `char` a `simple`.
- **Paso 11 (reduce 1).** La cima termina en `simple`, que es la parte derecha de la regla (1). Reducimos `simple` a `tipo`.
- **Paso 12 (reduce 3).** Ahora la cima completa es `array [ simple ] of tipo`, que es **literalmente** la parte derecha de la regla (3). Reducimos y en la pila queda solo `$ tipo`.
- **Paso 13 (aceptar).** La pila es `$ tipo` y la entrada es `$`. Estamos en la configuración de aceptación. OK.

### 6.3. Vista alternativa: la secuencia de formas sentenciales derechas

Si en cada paso concatenas pila + entrada (ignorando los `$`), obtienes una secuencia que merece mirarse despacio:

```
paso 5 → paso 6:    array [ num ptpt num ] of char        (antes de reduce 6)
paso 6 → paso 10:   array [ simple       ] of char        (tras reduce 6)
paso 10 → paso 11:  array [ simple       ] of simple      (tras reduce 5)
paso 11 → paso 12:  array [ simple       ] of tipo        (tras reduce 1)
paso 12 → paso 13:  tipo                                  (tras reduce 3)
```

Ahora **léela de abajo arriba**:

```
tipo
⇒ array [ simple ] of tipo          (aplicando regla 3)
⇒ array [ simple ] of simple        (aplicando regla 1)
⇒ array [ simple ] of char          (aplicando regla 5)
⇒ array [ num ptpt num ] of char    (aplicando regla 6)
```

Eso es **una derivación por la derecha válida** de `tipo` a `array [ num ptpt num ] of char`. ¿Por la derecha? Sí: fíjate que en cada paso se expande el no terminal más a la derecha. Primer paso: `tipo`, se expande `tipo → array [ simple ] of tipo` (y ahí, tras expandir, el `tipo` de la derecha queda pendiente). Segundo paso: se expande **ese** `tipo` (el de la derecha) a `simple`. Tercero: ese `simple` a `char`. Cuarto: el otro `simple` (el del corchete) a `num ptpt num`.

Y ese último punto es sutil pero importante: cuando llegamos a `array [ simple ] of char`, aún nos queda un no terminal por expandir (el `simple` del corchete). **A la derecha de él ya solo hay terminales**, así que la derivación sigue siendo "por la derecha". En la siguiente derivación lo expandimos.

**Esta es la frase que hay que llevarse grabada a fuego:**

> La secuencia de reducciones del analizador ascendente, **leída en orden inverso**, es exactamente una derivación por la derecha de `w` desde `S`.

---

## 7. Un ejemplo que falla: cómo se bloquea el parser

Toma la misma gramática y la misma cadena, pero haz **una decisión equivocada** en un paso concreto. El PPT muestra este ejemplo para que veas **por qué no puedes reducir a lo loco**.

Supón que, en el paso 6 de la traza anterior, en lugar de esperar a tener `num ptpt num`, el parser reduce **demasiado pronto**, justo después de `[`, creyendo que ya puede convertir el trozo en `simple` o en `tipo`. O, peor: supón que, tras tener `[ num ptpt num ] of char` en la pila, el parser reduce `simple → char` y luego `tipo → simple` (bien), pero **antes** se había equivocado reduciendo `tipo → simple` para el `simple` del corchete **demasiado pronto**. Veamos qué pasaría:

| Paso | Pila                               | Entrada                              | Acción                                      |
|------|------------------------------------|--------------------------------------|---------------------------------------------|
| 0    | `$`                                | `array [ num ptpt num ] of char $`   | inicial                                     |
| …    | `$ array [ simple`                 | `] of char $`                        | (igual que antes, hasta aquí todo bien)     |
| 7'   | `$ array [ tipo`                   | `] of char $`                        | **reduce 1 EQUIVOCADO** (`tipo → simple`)   |

Ahora el parser **está bloqueado**. ¿Por qué? En la pila tiene `$ array [ tipo` y en la entrada `] of char`. El siguiente paso lógico sería desplazar `]`, luego `of`, luego `char`, reducir `char → simple` y después `simple → tipo`, obteniendo `$ array [ tipo ] of tipo`. Pero **la gramática no tiene ninguna regla** con parte derecha `array [ tipo ] of tipo`. La regla 3 dice `array [ simple ] of tipo` — **`simple`**, no `tipo`. Imposible reducir. Imposible aceptar. **Error**.

```
  ┌──────────────────────────────┐
  │ Pila: $ array [ tipo ] of tipo │   ← no casa con ninguna regla
  │ Entrada: $                   │
  │                              │
  │ Ninguna acción es aplicable. │
  │                              │
  │            ERROR             │
  └──────────────────────────────┘
```

**Moraleja**: reducir cuando **no hay que reducir** es tan fatal como **no reducir cuando sí hay que hacerlo**. La decisión "desplazar o reducir, y si reducir, por qué regla" tiene que ser **la correcta** en cada paso, o el parser se queda clavado más adelante. Esto se llama un **conflicto shift/reduce** cuando hay dos alternativas válidas en la misma configuración.

Y aquí es donde nace la **necesidad de las tablas LR**: el parser del Tema 3.3 decide "a ojo", el del Tema 3.4 decide con una tabla precalculada que garantiza que **nunca** se equivoca.

### Algunas pistas (del PPT) de cómo decidir "a ojo"

El PPT, antes de introducir las tablas del 3.4, da pistas informales para este ejemplo:

- **Si en la cima hay `simple`:**
  - **reducir** por `tipo → simple` si el símbolo anterior (el justo antes en la pila) es `of`.
  - **NO reducir** por `tipo → simple` si el símbolo anterior es `[` (todavía queda cerrar el corchete).
- **Si el siguiente símbolo de entrada no es `]` ni `$`** (dependiendo del contexto): **error**.
- **Si en la cima está `num ptpt` y en la entrada viene `num`:** desplazar. Si viene otra cosa: error.

Estas pistas son, sin decirlo, **una tabla de decisión informal**. En el Tema 3.4 se formalizarán con los conjuntos de ítems y los `SIGUIENTES`.

---

## 8. Prefijos viables (el concepto-puente con el Tema 3.4)

Esta sección es **teórica pero clave** para que el Tema 3.4 tenga sentido. Si la entiendes, media pila conceptual del 3.4 ya la tienes.

### 8.1. Intuición

Pregunta: **¿qué cosas puede contener la pila en un momento dado de un análisis correcto?** Respuesta corta: **un prefijo viable**.

Vamos a pensarlo. Justo antes de una reducción, la forma sentencial completa es `αβw`, con manija `β` y resto `w` (solo terminales). En la pila está `α` + (lo que haya leído hasta ahora de `β`, que puede ser todo, parte, o nada). Es decir, en la pila podría haber:

```
α                    (aún no hemos empezado a leer la manija)
α β[0]               (primer símbolo de la manija leído)
α β[0..1]            (dos primeros símbolos leídos)
...
α β                  (manija completa leída: vamos a reducir)
```

Lo que **nunca** puede haber en la pila es algo que "pase de la manija", es decir, `α β γ` con `γ ≠ ε`. Porque si hubieras leído algo de `w`, ya estarías demasiado lejos: se te habría pasado el momento de reducir la manija.

**Definición informal:**

> Un **prefijo viable** de una gramática `G` es un prefijo de alguna forma sentencial derecha de `G` que **no se extiende más allá del final de alguna manija**.

**Definición formal:**

> Un prefijo `γ` es viable si existe una forma sentencial derecha `α β w` con manija `β` tal que `γ` es un prefijo de `α β` (ambos inclusive).

### 8.2. Ejemplo

Con la gramática de tipos, considera el paso 5 de la traza (justo antes del primer reduce):

```
pila:    $ array [ num ptpt num
```

Sin el `$`, el contenido es `array [ num ptpt num`. ¿Es un prefijo viable? Sí:

- La forma sentencial derecha `array [ num ptpt num ] of char` tiene manija `num ptpt num` (regla 6).
- `α = array [`, `β = num ptpt num`, `w = ] of char`.
- `α β = array [ num ptpt num`, que es justamente lo que tenemos en la pila (sin `$`).

Así que **sí**, `array [ num ptpt num` es un prefijo viable válido.

Ahora, contraejemplo: ¿podría la pila contener `array [ num ptpt num ] of`? Con la gramática de tipos, **no** en un análisis válido, porque implicaría haber reducido ya `simple → num ptpt num` pero no haberlo hecho. Dicho de otra forma: esa cadena **no** es prefijo de ninguna forma sentencial derecha sin pasar de la manija.

### 8.3. El hecho MÁGICO del tema 3.4 (propiedad clave)

Aquí viene **el resultado teórico más importante de todo el bloque 3.3 + 3.4**, y el que justifica por qué los analizadores LR son tan eficientes:

> **Teorema**: el conjunto de todos los prefijos viables de una gramática libre de contexto es un **lenguaje regular**.

¿Qué significa esto? Que existe un **autómata finito determinista (DFA)** que reconoce exactamente los prefijos viables de la gramática. No una pila, no un parser complicado: **un simple DFA**.

¿Y por qué es tan importante? Porque eso significa que, **aunque las gramáticas libres de contexto no sean regulares en general** (necesitan pila, por eso tenemos un parser con pila), **el conjunto de configuraciones posibles de la pila sí es regular**. Por lo tanto:

- Podemos representar "el estado actual de la pila" con un **único número de estado** del DFA.
- La tabla del parser LR pasa a depender de **(estado_actual, símbolo_actual)**, en lugar de "mirar toda la pila".
- El parser se vuelve **determinista en tiempo constante por token** (consulta en la tabla).

Este DFA es el famoso **"DFA de prefijos viables"** o **"DFA de ítems LR(0)"** que vas a construir en el Tema 3.4. Cada estado del DFA es **un conjunto de ítems `[A → α · β]`**, y cada ítem representa "voy por aquí en el reconocimiento de tal regla". Pero todo eso es materia del 3.4; aquí solo necesitas saber **que existe** y que por eso el algoritmo es eficiente.

### 8.4. La pila ya no es solo símbolos: ahora lleva estados

En el **Tema 3.3** la pila contiene terminales y no terminales. En el **Tema 3.4** pasa a contener, en realidad, **pares (símbolo, estado)**, o equivalentemente la secuencia alternada:

```
$ s0 X1 s1 X2 s2 ... Xn sn
```

donde los `si` son **estados del DFA de prefijos viables** y los `Xi` son los símbolos que había en la versión del 3.3. La cima de la pila ya no es solo "el símbolo de encima", sino **el estado `sn`**, porque el estado contiene toda la información que el parser necesita para decidir.

Para que veas la diferencia, aquí está la traza del ejemplo del PPT (gramática `S → c S A d | d`, `A → a B | a`, `B → a | b`, cadena `c d a d`), en las dos versiones:

**Versión "sin estados" (Tema 3.3, como hemos visto)**:

```
pila                 entrada     acción
─────────────────────────────────────────────────
$                    cdad$       inicial
$ c                  dad$        desplaza
$ c d                ad$         desplaza
$ c S                ad$         reduce 2: S → d
$ c S a              d$          desplaza
$ c S A              d$          reduce 4: A → a
$ c S A d            $           desplaza
$ S                  $           reduce 1: S → cSAd
                                 OK
```

**Versión "con estados" (Tema 3.4, es lo que tienes en el PPT)**:

```
pila                       entrada   acción
────────────────────────────────────────────────────────────────────
$ 0                        cdad$     inicial
$ 0 c 1                    dad$      desplaza 1
$ 0 c 1 d 2                ad$       desplaza 2
$ 0 c 1 S 4                ad$       reduce 2: S → d;   ir_a[1,S] = 4
$ 0 c 1 S 4 a 5            d$        desplaza 5
$ 0 c 1 S 4 A 6            d$        reduce 4: A → a;   ir_a[4,A] = 6
$ 0 c 1 S 4 A 6 d 10       $         desplaza 10
$ 0 S 3                    $         reduce 1: S → cSAd; ir_a[0,S] = 3
                                     OK
```

Fíjate en las dos operaciones nuevas que aparecen al pasar a la versión con estados:

- **Desplazar `j`**: no es solo "empujar el terminal". Es "empujar el terminal **y** empujar después el estado `j`".
- **Reducir `k: A → β; ir_a[h, A] = j`**: al reducir por una regla con `|β| = n`, se quitan **`2·n` elementos** de la pila (los `n` pares `(X, s)` de la parte derecha). El estado `h` que queda en la cima tras esos borrados se usa para consultar **`ir_a[h, A] = j`**, y luego se empuja el par `(A, j)`.

Todo esto se explica en detalle en la guía del Tema 3.4. Aquí basta con que veas que **apilar estados** es la única diferencia entre el analizador informal del 3.3 y el LR formal del 3.4.

---

## 9. ¿Por qué hacen falta las tablas LR? (motivación del Tema 3.4)

Si repasas los ejemplos anteriores, vas a ver que la decisión en cada paso ("desplazar o reducir, y si reducir, por qué regla") siempre se toma "a ojo": el PPT da pistas semiformales, pero no un algoritmo.

El problema es **doble**:

### 9.1. Problema 1: ¿desplazar o reducir?

Cuando la cima de la pila contiene algo que **podría** ser la parte derecha de una regla, tienes que decidir si **reducirla ya** o **seguir desplazando** por si la cosa se alarga más. Ejemplo clásico con expresiones:

```
pila = $ E + T
```

¿Reduzco ahora por `E → E + T`? Depende del siguiente token:

- Si el siguiente token es `+`, `)` o `$` → **reducir** (no hay nada más que expandir a la derecha del `T`).
- Si el siguiente token es `*` → **NO reducir**: el `T` aún puede crecer a `T * F`, y si reduces ya, te pierdes esa posibilidad.

**Este es el llamado "conflicto shift/reduce"**. Se resuelve en SLR(1) mirando los **SIGUIENTES** del no terminal de la regla candidata:

- Reducir por `A → β` solo si el símbolo actual está en `SIGUIENTES(A)`.

Ese criterio de "mirar `SIGUIENTES`" es **exactamente** lo que hace el parser SLR(1) del Tema 3.4.

### 9.2. Problema 2: si es reducir, ¿por qué regla?

A veces en la cima tienes algo que podría ser la parte derecha de **dos reglas distintas**. Por ejemplo:

```
pila = $ ... X
```

donde tanto `A → X` como `B → X` existen. ¿Reduces a `A` o a `B`? Depende del contexto (de qué había antes de `X` en la pila). Esto es un **"conflicto reduce/reduce"** y también se resuelve mirando los estados (el estado contiene solo los ítems compatibles con lo que haya antes).

### 9.3. La solución del Tema 3.4

La idea del parser LR es **precomputar** una tabla que, dado el estado actual (un número entero que resume toda la pila) y el símbolo actual de entrada, te diga **una y solo una** acción:

- **`sj`** = desplaza y pasa al estado `j`.
- **`rk`** = reduce por la regla `k`.
- **`acc`** = acepta.
- **casilla vacía** = error.

Cuando existe esa tabla sin casillas con más de una acción, la gramática es **LR(0)**, **SLR(1)**, **LALR(1)** o **LR(1)**, según el método que hayas usado para construirla (LR(0) es el más estricto, LR(1) el más permisivo).

```
   ┌─────────────┬──────────────┬──────────┬─────┐
   │             │     +        │    *     │  $  │
   ├─────────────┼──────────────┼──────────┼─────┤
   │  estado 0   │              │          │     │
   │  estado 1   │   s4         │   s5     │ acc │
   │  estado 2   │   r2         │   s5     │ r2  │
   │  ...        │              │          │     │
   └─────────────┴──────────────┴──────────┴─────┘
                    tabla ACCIÓN
```

> **Lo que tienes que entender del Tema 3.3**: que la decisión "desplazar o reducir" es difícil en general, que mirando solo la pila no basta, y que hace falta un mecanismo (la tabla LR) que resuma **toda la historia del análisis** en un **único número de estado** y que, combinado con el próximo símbolo, dé una respuesta determinista.

Esa tabla, y cómo se construye, es el corazón del Tema 3.4.

---

## 10. Errores típicos

Errores más frecuentes al aprender (y en el examen):

### 10.1. Errores conceptuales

1. **Confundir derivación por la izquierda con derivación por la derecha.** El análisis ascendente invierte la derivación **por la derecha**. Si haces la traza de un análisis LR y luego intentas casarla con una derivación por la izquierda, **no coincidirá nunca**. Siempre por la derecha.

2. **Creer que el parser "adivina" qué reducir.** No. En los analizadores LR bien construidos, cada configuración tiene **exactamente una acción posible**. Si hay dos, la gramática **no es** LR(k) para ese `k`, y hay conflicto. Si no hay ninguna, es error.

3. **Pensar que el analizador mira más de un token.** En LR(1), el look-ahead es **exactamente 1**. Ni 0 ni 2 ni variable. El Tema 3.3 dice literalmente "y (como mucho) el siguiente símbolo de entrada".

4. **Olvidar el `$` al final.** Sin el marcador de fin de entrada, no puedes detectar aceptación, y no puedes calcular `SIGUIENTES` del axioma (el `$` aparece como fin de cadena en `SIGUIENTES(S)` por convención).

5. **Reducir "cuanto antes" como heurística.** Mal. A veces hay que **esperar** a desplazar más para no equivocarte de manija. El criterio correcto es: reduce solo cuando la cima **sea** una manija, y para saberlo necesitas look-ahead.

6. **Creer que el análisis ascendente siempre reduce más que el descendente.** Ambos construyen el mismo árbol y, por tanto, la misma cantidad de pasos. Simplemente, los ejecutan en orden distinto.

### 10.2. Errores de procedimiento al hacer trazas

7. **Contar mal `|β|` al reducir.** Si la regla es `A → X Y Z`, tienes que quitar **tres** símbolos de la cima. Si quitas dos, o cuatro, o quitas `X Y Z` de en medio de la pila en lugar de la cima, la traza queda inservible.

8. **No poner `$` en la pila y en la entrada.** Es parte de la notación del curso. Y sin `$` en la pila, no tienes cómo distinguir "pila vacía" de "pila con solo un símbolo encima".

9. **Mezclar "pila con símbolos" y "pila con estados".** Ambas son válidas, pero en un mismo ejercicio quédate con una. En el Tema 3.3 usamos la primera, en el 3.4 la segunda.

10. **Avanzar el puntero de entrada al reducir.** **No**. Reducir **no consume entrada**, solo transforma la pila. Solo desplazar avanza el puntero.

---

## 11. Checklist final

### 11.1. Antes de hacer cualquier traza

- [ ] ¿He **numerado** las reglas de la gramática? (las reducciones se identifican por `rk`).
- [ ] ¿He puesto `$` al fondo de la pila y al final de la entrada?
- [ ] ¿Tengo claro qué va a ser la acción **inicial**? (siempre `$` vacío + entrada completa con `$`).

### 11.2. En cada paso de la traza

- [ ] ¿Sé si estoy **desplazando, reduciendo, aceptando o errando**?
- [ ] Si reduzco `A → β`, ¿he quitado **exactamente `|β|`** símbolos de la cima?
- [ ] Si reduzco, **no he movido** el puntero de la entrada.
- [ ] Si desplazo, he **empujado el token** en la pila **y** he **avanzado** el puntero.
- [ ] La nueva configuración (pila + entrada) ¿es una forma sentencial derecha plausible?

### 11.3. Al final de la traza

- [ ] ¿Me ha quedado `$ S` en la pila y `$` en la entrada? Entonces, **aceptar** (√).
- [ ] Si no: ¿es que la cadena no pertenece al lenguaje, o me equivoqué en alguna reducción?
- [ ] Si leo la secuencia de reducciones **de abajo hacia arriba**, ¿es una derivación por la derecha válida desde `S` a la cadena inicial?

### 11.4. Conceptos para defender oralmente

- [ ] Sé explicar **por qué** se invierte la derivación por la derecha y no la de la izquierda. (Porque el parser lee de izquierda a derecha y usa pila, y eso encaja con tener `w = solo terminales` a la derecha de la manija.)
- [ ] Sé identificar una **manija** en una forma sentencial derecha dada.
- [ ] Sé qué es un **prefijo viable** y por qué su conjunto es regular.
- [ ] Sé conectar el problema "¿cómo decido desplazar vs reducir?" con la construcción de las tablas del Tema 3.4 (estado del DFA + tabla `SIGUIENTES`).
- [ ] Sé distinguir "pila con símbolos" (3.3) de "pila con estados" (3.4) y sé traducir entre ambas.

### 11.5. Conexión con el Tema 3.4

Lo que de verdad se examina del 3.4 es construir la colección canónica LR(0), la tabla ACCIÓN/IR_A y decidir si una gramática es LR(0) y/o SLR(1). **Todo eso se apoya en**:

- Entender qué es **una manija** (→ por qué los ítems `[A → α ·]` "completos" disparan una reducción).
- Entender qué es **un prefijo viable** (→ por qué un estado del DFA representa el conjunto de ítems compatibles con lo que hay en la pila).
- Entender **por qué el look-ahead es `SIGUIENTES(A)`** en SLR(1) (→ para resolver el conflicto shift/reduce solo reduces si el próximo token puede legalmente seguir a `A`).

Si estos tres puntos los tienes sólidos tras el Tema 3.3, el 3.4 lo vas a entender **en una tarde**. Si no, vuelve a leer las secciones 4, 5 y 8.

---

## 12. Glosario de notación (para no perderte)

| Símbolo / palabra | Qué significa |
|--|--|
| `S` | Axioma de la gramática (no terminal inicial). |
| `w` | Cadena de entrada, formada por terminales. |
| `a`, `b`, `c`, … | Terminales concretos. |
| `A`, `B`, `C`, … | No terminales (auxiliares). |
| `α`, `β`, `γ`, … | Secuencias arbitrarias de terminales y/o no terminales. |
| `ε` | Cadena vacía. |
| `⇒` | "Deriva en un paso". |
| `⇒*` | "Deriva en cero o más pasos". |
| `⇒_d` o `⇒md` | Derivación por la **derecha** (rightmost). |
| `⇒_i` o `⇒mi` | Derivación por la **izquierda** (leftmost). |
| `L(G)` | Lenguaje generado por la gramática `G`. |
| `$` | Fondo de la pila **y** fin de la entrada. |
| `A → β` | Regla de producción. |
| `r k`, `reduce k` | Reducir por la regla número `k`. |
| `desplaza` / `shift` | Empujar el siguiente token de la entrada a la pila. |
| `reduce A → β` | Quitar `|β|` símbolos de la cima y empujar `A`. |
| `aceptar`, `accept`, `√`, `OK` | Fin correcto del análisis. |
| `error` | Fin con error: la cadena no está en `L(G)`. |
| **manija** / **mango** / **pivote** / **handle** | El trozo que toca reducir ahora mismo. Sinónimos. |
| **prefijo viable** | Prefijo de una forma sentencial derecha que no pasa del final de la manija. Lo que puede haber en la pila. |
| **forma sentencial derecha** | Forma sentencial obtenida haciendo derivaciones por la derecha. |
| **shift/reduce parser** | Analizador ascendente con cuatro acciones (desplazar, reducir, aceptar, error). |
| **LR(k)** | Analizador ascendente, Left-to-right, Rightmost derivation invertida, `k` símbolos de look-ahead. |
| **look-ahead** | Número de símbolos que el parser mira *por delante* del actual antes de decidir. |
| **tabla ACCIÓN** (Tema 3.4) | Tabla que, dado el estado de la pila y el símbolo actual, dice qué acción hacer. |
| **tabla `ir_a`** (Tema 3.4) | Tabla que, dado el estado actual y un no terminal `A`, dice a qué estado ir tras empujar `A`. |
| **conflicto shift/reduce** | La configuración admite tanto desplazar como reducir. Gramática no LR(k) por sí sola. |
| **conflicto reduce/reduce** | La configuración admite reducir por dos reglas distintas. Gramática no LR(k). |
| **`SIGUIENTES(A)`** | Conjunto de terminales que pueden aparecer inmediatamente después de `A` en alguna forma sentencial. Se usa en SLR(1) para decidir si reducir. |
| **`$accept : S $`** o **`S' → S $`** | Regla de la **gramática aumentada**: se añade un nuevo axioma que produce el antiguo seguido del marcador de fin. Así la aceptación se detecta de forma limpia. |

---

## Cierre

Este tema es **corto pero denso**. Todo lo importante cabe en cinco ideas:

1. **Ascendente** = construir el árbol **de abajo a arriba** juntando grupitos.
2. El proceso invierte una **derivación por la derecha**, porque leemos de izquierda a derecha y usamos pila.
3. En cada paso hay que encontrar **la manija**, que es el grupito que toca reducir ahora.
4. El analizador usa **pila + entrada** y solo cuatro acciones: **desplaza, reduce, acepta, error**.
5. El problema "¿desplazar o reducir?" se resuelve con **estados + look-ahead** — y eso es lo que construye el Tema 3.4.

Si te quedas con eso, tienes toda la base para entender el 3.4 sin que te suene a chino. Y si no, vuelve a la sección 4 (manija) y a la 6 (ejemplo trabajado), que son las que fijan la intuición.

Ahora: **coge un boli, haz la traza del ejemplo del PPT tú solo sin mirar la tabla, y luego pasa al Tema 3.4**. Ánimo.
