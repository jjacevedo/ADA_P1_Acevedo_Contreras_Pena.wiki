# Informe Técnico — Práctica 1 (Fuerza Bruta y Backtracking)

Estructura según la Sección 12 del enunciado (18 secciones).

Ver también: **[Uso de Inteligencia Artificial](Uso-de-Inteligencia-Artificial)** y **[Contribuciones individuales](CONTRIBUCIONES-INDIVIDUALES)**.

---

## 1. Portada

- **Título:** Práctica 1 — Fuerza Bruta y Backtracking
- **Curso:** Análisis y Diseño de Algoritmos, EAFIT
- **Integrantes (orden alfabético):** Acevedo Otálvaro, Juan José · Contreras, Jerónimo · Peña Rojas, Juan Esteban
- **Fecha de entrega:** *(completar con la fecha confirmada por el curso)*

## 2. Introducción

Esta práctica trabaja el mismo problema desde dos lados opuestos. En el
módulo FB actuamos como un atacante que no conoce una contraseña y
necesita medir cuánto cuesta encontrarla probando todo el espacio
posible. En el módulo BT actuamos como quien diseña una política de
contraseñas y necesita generar (o contar) las contraseñas válidas sin
generar primero todo el espacio y filtrar al final.

La idea detrás de juntar los dos módulos es notar la diferencia entre
"explorar todo sin ninguna estructura" (fuerza bruta) y "explorar
descartando ramas apenas se sabe que no llevan a nada" (backtracking
con poda). Este documento cubre el modelamiento de cada problema, el
diseño de los algoritmos, su pseudocódigo, el análisis de complejidad,
los casos de prueba usados, la experimentación real corrida sobre
nuestras propias instancias, y la comparación entre enfoques que pide
el enunciado.

## 3. Contexto del problema

Un sistema nunca guarda una contraseña en texto plano, guarda su hash
(en este caso SHA-256). Si a un atacante se le filtra la base de hashes,
la única forma garantizada de recuperar una contraseña dentro de un
espacio conocido es probar cada candidato, calcular su hash y
compararlo. Eso es fuerza bruta pura, y es exactamente lo que mide el
módulo FB: cuánto cuesta ese ataque a medida que crece el alfabeto o la
longitud de la contraseña.

El módulo BT ataca el problema desde el otro extremo: si una empresa
exige que las contraseñas cumplan cierta política (mínimo de dígitos,
de mayúsculas, sin caracteres repetidos seguidos), ¿cómo se generan o
cuentan las contraseñas válidas sin primero generar todo Σⁿ y filtrar?
La respuesta es construir la contraseña carácter por carácter y
abandonar una rama en cuanto se sabe que ya no puede cumplir la
política — eso es backtracking con poda.

## 4. Fundamentación teórica

**Fuerza bruta:** un algoritmo de fuerza bruta genera y evalúa
sistemáticamente todos los candidatos de un espacio de soluciones, sin
usar ninguna propiedad del problema para descartar candidatos antes de
evaluarlos. Es aplicable cuando el espacio es finito y enumerable y no
existe una propiedad estructural que permita saltarse candidatos. Su
costo crece con `|Σ|ⁿ` — cada carácter adicional multiplica el costo
por el tamaño del alfabeto, no lo suma.

**Backtracking:** es también una técnica de búsqueda exhaustiva sobre
un árbol de estados parciales, pero construye la solución de forma
incremental y abandona una rama ("la poda") tan pronto una función de
factibilidad determina que ningún candidato de esa rama puede llegar a
ser válido. La diferencia con fuerza bruta no está en la garantía de
completitud — ambas la tienen — sino en el orden de exploración y en
usar información parcial para no explorar subárboles completos. Es
importante no confundir esto con un cambio de complejidad: en el peor
caso (una política casi vacía) backtracking explora un árbol de tamaño
comparable al de la enumeración completa. Lo que la poda reduce es el
número de nodos *efectivamente* visitados frente al tamaño teórico del
árbol, y eso es justamente lo que este informe cuantifica en la
Sección 14.

## 5. Modelamiento

**FB.** Espacio de búsqueda: para un alfabeto Σ (A1 = 26 símbolos o A2
= 36 símbolos) y longitud fija `n`, el espacio de candidatos tiene
tamaño `|Σ|ⁿ`. Un candidato es solución si y solo si
`SHA256(candidato) = hashObjetivo`.

**BT.** Alfabeto de 67 caracteres (26 minúsculas, 26 mayúsculas, 10
dígitos, 5 símbolos `!@#$%`). Estado parcial: el prefijo construido
hasta el momento, junto con cuántos caracteres de cada tipo lleva
(minúscula/mayúscula/dígito/símbolo). Estado inicial: cadena vacía.
Estados terminales: cadenas de longitud `n`. La política del equipo
(derivada de la semilla 2124, ver Sección 10) es:

```text
minLower = 2 + (2124 mod 3) = 2
minUpper = 1 + (2124 mod 2) = 1
minDigit = 1 + (2124 mod 3) = 1
minSymbol = 1
```

Como `2124 mod 3 = 0` y `2124 mod 2 = 0`, la fórmula del enunciado da
exactamente `minLower=2, minUpper=1, minDigit=1, minSymbol=1` — la
suma (5) no supera `n=8`, así que no hace falta reducir nada. También
se prohíben dos caracteres iguales consecutivos, para todas las
instancias.

## 6. Diseño algorítmico

**FB — enumeración exhaustiva.** Se trata cada candidato como un
"odómetro" de base `|Σ|`: se arranca en `Σ[0]Σ[0]...Σ[0]` y en cada
paso se incrementa la posición más a la derecha, propagando acarreo
cuando una posición se desborda — igual que contar en base `|Σ|`. Esto
visita cada cadena de `Σⁿ` exactamente una vez, sin omisiones ni
repeticiones, porque hay una biyección entre los enteros de `0` a
`|Σ|ⁿ-1` (en base `|Σ|`) y las cadenas de `Σⁿ`.

**BT — construcción incremental con dos podas.** La contraseña se
construye carácter por carácter. En cada nodo se aplican dos podas
antes de bajar a un hijo:

1. **Poda por consecutivos:** si la política prohíbe repetir el último
   carácter y el candidato a agregar lo repite, se descarta sin bajar
   a esa rama.
2. **Poda por factibilidad:** con los caracteres que faltan por poner
   (`restante`), se calcula cuánto le falta al prefijo para cumplir
   cada mínimo de la política. Si lo que falta supera lo que queda por
   poner, ningún candidato de esa rama puede ser válido — se poda.

Los conteos de tipo se llevan de forma incremental (se actualiza solo
el tipo del carácter agregado en cada paso, en vez de recontar todo el
prefijo en cada nodo), lo que baja el costo de la poda de O(n) a O(1)
por nodo.

## 7. Pseudocódigo

### 7.1 FB — Búsqueda exhaustiva

```text
función busquedaExhaustiva(Σ, n, hashObjetivo):
    idx ← arreglo de n ceros
    candidatosEvaluados ← 0

    mientras verdadero:
        candidato ← Σ[idx[0]] Σ[idx[1]] ... Σ[idx[n-1]]
        candidatosEvaluados ← candidatosEvaluados + 1

        si SHA256(candidato) = hashObjetivo:
            retornar (encontrada=verdadero, candidato, candidatosEvaluados)

        pos ← n - 1
        mientras pos ≥ 0:
            idx[pos] ← idx[pos] + 1
            si idx[pos] < |Σ|:
                romper el ciclo interno
            idx[pos] ← 0
            pos ← pos - 1

        si pos < 0:
            retornar (encontrada=falso, candidatosEvaluados)
```

### 7.2 FB — Ataque por diccionario

```text
función ataquePorDiccionario(archivo, hashObjetivo):
    candidatosEvaluados ← 0

    para cada línea candidato en archivo:
        candidatosEvaluados ← candidatosEvaluados + 1
        si SHA256(candidato) = hashObjetivo:
            retornar (encontrada=verdadero, candidato, candidatosEvaluados)

    retornar (encontrada=falso, candidatosEvaluados)
```

### 7.3 BT — Backtracking con poda

```text
función backtrack(prefijo, n, política, lower, upper, digit, symbol):
    nodosVisitados ← nodosVisitados + 1

    si |prefijo| = n:
        si lower≥política.minLower y upper≥política.minUpper
           y digit≥política.minDigit y symbol≥política.minSymbol:
            soluciones ← soluciones + 1
        retornar

    restante ← n - |prefijo| - 1

    para cada carácter c en Σ:
        si política.noConsecutivos y prefijo no vacío y último(prefijo) = c:
            nodosPodados ← nodosPodados + 1
            continuar con el siguiente c

        (lower', upper', digit', symbol') ← (lower,upper,digit,symbol) + tipo(c)

        faltante ← max(0, política.minLower - lower')
                  + max(0, política.minUpper - upper')
                  + max(0, política.minDigit - digit')
                  + max(0, política.minSymbol - symbol')

        si faltante > restante:
            nodosPodados ← nodosPodados + 1
            continuar con el siguiente c

        prefijo.agregar(c)
        backtrack(prefijo, n, política, lower', upper', digit', symbol')
        prefijo.quitarUltimo()
```

### 7.4 BT — Enumeración exhaustiva sin poda (para comparar)

```text
función exhaustivo(prefijo, n, política):
    nodosVisitados ← nodosVisitados + 1

    si |prefijo| = n:
        si prefijo cumple política:
            soluciones ← soluciones + 1
        retornar

    para cada carácter c en Σ:
        prefijo.agregar(c)
        exhaustivo(prefijo, n, política)
        prefijo.quitarUltimo()
```

## 8. Implementación

- FB reutiliza una sola estructura `SearchResult` (encontrada,
  contraseña, candidatos evaluados, tiempo) tanto para fuerza bruta
  como para diccionario — misma interfaz, sin duplicarla.
- BT lleva los conteos de tipo de carácter como parámetros de la
  recursión (`lower, upper, digit, symbol`), en vez de recalcularlos
  en cada nodo — es lo que baja la poda de O(n) a O(1) por nodo.
- Un solo `main.cpp` expone los comandos de ambos módulos (`hash,
  verify-ref, search, dict, gen-instances, bt, bt-compare`), como pide
  la Sección 11 del enunciado.
- SHA-256 vía `picosha2` (third_party, MIT) — no se implementó desde
  cero, como exige la Sección 10.
- La CLI captura las excepciones del programa (alfabeto inválido,
  archivo de diccionario inexistente) y las convierte en un mensaje de
  error controlado en vez de terminar abruptamente.

## 9. Análisis de complejidad

**FB.** Tiempo: `O(|Σ|ⁿ)` en el peor caso — se generan y evalúan las
`|Σ|ⁿ` cadenas, y el costo de hashear un candidato es O(1) para las
longitudes acotadas de este trabajo. Espacio: `O(n)`, solo se guarda el
candidato actual, nunca el espacio completo. Esto se confirma en la
práctica: los candidatos evaluados coinciden exactamente con `|Σ|ⁿ` en
las 7 configuraciones de peor caso corridas (Sección 11).

**BT.** El árbol completo (sin podar) tiene `Σ_{k=0}^{n} |Σ|^k` nodos,
con `|Σ|=67`. El peor caso de backtracking conserva esa misma cota
exponencial — una política sin restricciones efectivas no poda nada,
como se ve en la política `none` (Sección 14, reducción de apenas
2.94%). Lo que cambia con una política restrictiva es cuánto de ese
árbol se visita de verdad: con la política `team` en `n=3`, la
instancia es imposible (`2+1+1+1=5 > 3`) y se poda desde la raíz —
reducción del 99.9997%. Espacio: `O(n)` por la profundidad de la pila
de recursión.

## 10. Casos de prueba

**Instancia de referencia FB** (común al curso): `abc12`, A2, n=5, hash
`8d51feb34e3e69f6fa6dffc577e2c60490cf9a7fcd835f9f6af1505b71d74773`.
Verificada con `verify-ref`: encontrada, 50,249 candidatos evaluados.

**Semilla del equipo:** apellidos Acevedo, Contreras, Peña (ya en orden
alfabético), normalizados sin tildes/mayúsculas → `acevedocontreraspena`
→ suma de códigos ASCII mod 100000 → **2124**. Orden de alfabetos para
las 5 instancias de FB (A1,A2,A1,A2,A1) confirmado oficialmente por el
profesor en el foro del curso.

| n | Alfabeto | Contraseña | SHA-256 |
|---|---|---|---|
| 4 | A1 | `slaz` | `d477fe9fdf5725d7ff091744b9662732735b32165ba8978fa116f176b5a25dfc` |
| 4 | A2 | `y70p` | `dc319045ebdcd8bd3af2e6459de2975233a05e371cd5e7ec3f8b88a5a43473a0` |
| 5 | A1 | `ixuxs` | `c16a61c136f28aa6f95c87747ab2f4a13ab7106babf6f62db7873200960c8bae` |
| 5 | A2 | `bgdaf` | `d6809ac7b6f13c1d90add5ef7fb3f2b8599b112809c50ed19251d9d68c14517f` |
| 6 | A1 | `ixmbgr` | `70bebf0bcde96437c8891522b46033087e12f7bfad3421cd1f068b3ee820b8c1` |

**Política del equipo para BT:** `minLower=2, minUpper=1, minDigit=1,
minSymbol=1`, sin consecutivos iguales, derivada de la misma semilla
(Sección 5). La **instancia de referencia común de BT** que pide la
Sección 9.2 del enunciado (esa misma política, `n=6`, alfabeto
completo) coincide exactamente con la variante `team, n=6` que ya se
corrió para este equipo (Sección 11) — no hizo falta correrla aparte.

**Verificación automatizada:** `tests/test_fb.py`, `tests/test_bt.py`.
Ambos compilan el binario y corren la CLI real, no simulan resultados.

## 11. Experimentación

### 11.1 FB — peor caso (7 configuraciones)

| Alfabeto | n | Candidatos | Tiempo |
|---|---|---|---|
| A1 | 3 | 17,576 | 35.1 ms |
| A1 | 4 | 456,976 | 540.8 ms |
| A1 | 5 | 11,881,376 | ~14.6 s |
| A1 | 6 | 308,915,776 | 683.4 s (~11.4 min) |
| A2 | 3 | 46,656 | 57.2 ms |
| A2 | 4 | 1,679,616 | ~2.0 s |
| A2 | 5 | 60,466,176 | ~74.3 s |

Candidatos evaluados = exactamente `|Σ|ⁿ` en los 7 casos, sin
excepción. (`results/tiempos_fb.csv`, reproducible con
`run_experiments.sh`.)

### 11.2 FB — instancias propias del equipo

| n | Alfabeto | Contraseña | Candidatos hasta encontrarla | Tiempo | % del espacio |
|---|---|---|---|---|---|
| 4 | A1 | `slaz` | 323,830 | 390.7 ms | 70.9% |
| 4 | A2 | `y70p` | 1,163,464 | 1.41 s | 69.3% |
| 5 | A1 | `ixuxs` | 4,074,193 | 5.02 s | 34.3% |
| 5 | A2 | `bgdaf` | 1,963,446 | 2.41 s | 3.2% |
| 6 | A1 | `ixmbgr` | 105,773,218 | 4.05 min | 34.2% |

### 11.3 BT — comparación con y sin poda (5 configuraciones + n=6)

| Política | n | Nodos árbol completo | Nodos con poda | Reducción | Soluciones | Tiempo con poda | Tiempo sin poda |
|---|---|---|---|---|---|---|---|
| `none` | 3 | 305,320 | 296,342 | 2.94% | 291,852 | 4.85 ms | 5.25 ms |
| `relaxed` | 3 | 305,320 | 230,742 | 24.43% | 226,252 | 6.72 ms | 7.90 ms |
| `team` | 3 | 305,320 | 1 | 99.9997% | 0 | 0.0001 ms | 6.41 ms |
| `relaxed` | 4 | 20,456,441 | 16,934,574 | 17.22% | 16,638,232 | 284.8 ms | 475.9 ms |
| `team` | 5 | 1,370,581,548 | 56,389,826 | 95.89% | 51,916,800 | 2.55 s | 37.00 s |

`team, n=6` (instancia de referencia común de BT) y `none, n=6` se
corrieron aparte por su costo: 345.76 s (~5.76 min) y 1,388.04 s
(~23.13 min) respectivamente. `soluciones_iguales=1` en todas las
comparaciones — la poda nunca cambia el conteo de soluciones, solo el
costo de encontrarlas. (Fuente completa: `report/QA_FB_BT.md`,
Secciones 11–14.)

**Validación independiente de dos casos** (fuera del propio programa,
por conteo combinatorio):
- `team, n=5`: `C(5,2)·3!·26³·10·5 − (casos con las 2 minúsculas
  repetidas seguidas) = 52,728,000 − 811,200 = 51,916,800` ✓ coincide
  exacto con lo que produjo el programa.
- `relaxed, n=3`: `67³ − 41³ = 231,842` cadenas con al menos una
  minúscula, menos `5,590` que violan la regla de no-consecutivos =
  `226,252` ✓ coincide exacto.

## 12. Resultados

Resultados detallados en la Sección 11. Archivos de respaldo:
`results/tiempos_fb.csv`, `results/comparacion_fb_diccionario.csv`,
`results/instancias_txt/` (FB); `report/QA_FB_BT.md` (BT — las
corridas de BT quedaron documentadas ahí; pasarlas también a
`results/bt_resultados.csv` y `results/bt_comparacion.csv` es una
tarea pendiente del equipo, no afecta la validez de los números).

## 13. Análisis de resultados

**FB.** Los candidatos evaluados coinciden exactamente con `|Σ|ⁿ` en
los 7 casos de peor caso — confirma que la enumeración no omite ni
repite candidatos. El factor de crecimiento medido al subir `n` en 1
va de ×15.4 a ×46.7 en A1 (teórico ×26) y ronda ×36 en A2 (teórico
×36); la desviación en `n` pequeño se debe al costo fijo de arrancar
el proceso, que pesa más cuando el tiempo total es de milisegundos.

**BT.** El caso `team, n=3` (99.9997% de reducción) muestra el efecto
más extremo de la poda: como la política exige al menos 5 caracteres,
la imposibilidad se detecta en la raíz sin generar ni un solo hijo. El
caso `team, n=5` es el más representativo del uso real: 95.89% de
reducción, ~14.5 veces más rápido con poda, y exactamente las mismas
51,916,800 soluciones que sin poda — la poda ahorra tiempo, no cambia
el resultado. La política `none` (2.94% de reducción) confirma lo que
dice la teoría: una política casi vacía no le da a la poda casi nada
que descartar, y el árbol explorado se acerca al tamaño teórico
completo.

## 14. Comparación algorítmica

**FB vs. diccionario.** El diccionario oficial (500 palabras) responde
en menos de 1.5 ms siempre, sin importar el alfabeto o la longitud de
la contraseña buscada, porque nunca genera candidatos: solo recorre una
lista fija. Ninguna de las 5 instancias reales del equipo estaba en la
lista (0/5 — se generan por LCG, no son palabras comunes), así que el
ataque por diccionario habría fallado en los 5 casos aunque la fuerza
bruta sí los encontró todos. Como control, `access123` (que sí está en
la lista, en la posición 484 de 500) se encuentra en menos de 1 ms
incluso teniendo que recorrer casi todo el archivo — la ventaja del
diccionario es la velocidad, su límite es que no es exhaustivo.

**BT con poda vs. sin poda.** Ver tabla completa en la Sección 11.3. En
las 5 configuraciones comparadas, el número de soluciones es idéntico
entre ambas versiones — verificación de correctitud exigida por la
Sección 8.2 del enunciado. La reducción del espacio de búsqueda va
desde casi nula (`none`, 2.94%) hasta casi total (`team, n=3`,
99.9997%), dependiendo de qué tan restrictiva sea la política.

## 15. Conclusiones

Fuerza bruta se comporta exactamente como predice la teoría: el costo
crece como `|Σ|ⁿ`, confirmado candidato por candidato en las 7
configuraciones medidas, y ese crecimiento deja de ser manejable en un
computador personal alrededor de `n=6` para A1 (11.4 minutos) — mucho
antes para A2, por tener una base mayor. El ataque por diccionario es
entre cientos y cientos de miles de veces más rápido, pero solo sirve
si la contraseña real está en la lista; en nuestras 5 instancias
propias nunca fue el caso, porque se generan por semilla, no por
patrones comunes.

Backtracking con poda no cambia el orden de complejidad del problema
— en el peor caso sigue siendo exponencial, como se ve en `none, n=6`
tardando 23 minutos — pero para políticas restrictivas como la del
equipo, la poda reduce el trabajo real hasta en un 95-99%, sin cambiar
el número de soluciones encontradas. Esa es la diferencia central que
pedía demostrar la práctica: la poda no evita el peor caso teórico,
pero sí evita pagarlo casi siempre en la práctica.

## 16. Referencias

- `picosha2` — biblioteca de SHA-256 de dominio público / MIT, autor
  okdshin. Usada en `src/third_party/picosha2.h`, sin modificaciones.
- Enunciado y rúbrica de la práctica:
  `ADA_Practica1_FuerzaBruta_Backtracking.pdf` (raíz del repositorio).
- No se usó bibliografía externa adicional para el diseño de los
  algoritmos — ambos se diseñaron a partir de la definición del
  problema y la teoría vista en clase.

## 17. Uso de herramientas de Inteligencia Artificial

Ver **[Uso de Inteligencia Artificial](Uso-de-Inteligencia-Artificial)**
— declaración conjunta de Acevedo y Contreras, con el detalle completo
de cada uno en sus propios registros
([Registro de Acevedo](Registro-de-uso-de-IA) /
[Reporte de Contreras](Reporte-de-uso-de-IA-de-Jerónimo-Contreras)).
Peña: pendiente de agregar su propia declaración si usó alguna
herramienta.

## 18. Contribución individual

Ver **[Contribuciones individuales](CONTRIBUCIONES-INDIVIDUALES)** —
el detalle completo de qué hizo cada integrante, con la actividad
concreta y el respaldo verificable (commits, archivos, tests). Resumen
de una línea por persona:

- **Acevedo Otálvaro, Juan José:** Módulo FB completo (implementación,
  experimentación, corrección del diccionario oficial, documentación).
- **Peña Rojas, Juan Esteban:** Módulo BT completo (implementación,
  poda, integración de comandos en la CLI compartida).
- **Contreras, Jerónimo:** Testing y QA de ambos módulos, documento de
  validación (`report/QA_FB_BT.md`), gráficas de BT.
