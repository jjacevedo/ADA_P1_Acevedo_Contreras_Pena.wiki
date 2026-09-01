# Informe Técnico — Práctica 1 (Fuerza Bruta y Backtracking)

Estructura según la Sección 12 del enunciado (18 secciones). Cada sección
marca su estado: **listo**, **borrador** (hay contenido, falta pulir) o
**PENDIENTE** (no se debe inventar, lo escribe el equipo).

Ver también: **[Registro de uso de IA](Registro-de-uso-de-IA)** y
**[Metodología del registro](Metodologia-del-registro-de-IA)**.

---

## 1. Portada — borrador

- **Título:** Práctica 1 — Fuerza Bruta y Backtracking
- **Curso:** Análisis y Diseño de Algoritmos, EAFIT
- **Integrantes:** Acevedo (Juan José Acevedo Otálvaro), Contreras (Jerónimo Contreras), Peña (Juan Esteban Peña Rojas)
- **Fecha:** PENDIENTE — confirmar con el curso (el PDF del enunciado trae dos fechas distintas, 17 y 24 de agosto de 2026, ambas ya vencidas al momento de escribir esto).

## 2. Introducción — PENDIENTE

Problema, motivación, estructura del documento. Esto lo redacta el equipo
en su propia voz — es la sección más fácil de defender oralmente si la
escriben ustedes mismos.

## 3. Contexto del problema — PENDIENTE

Síntesis de las Secciones 4 y 5 del enunciado, en palabras propias
(el enunciado explícitamente prohíbe copiar definiciones sin conectarlas
con la instancia propia del equipo).

## 4. Fundamentación teórica — PENDIENTE

Síntesis de la Sección 6 del enunciado (definición de FB, definición de
BT, poda, condiciones de aplicabilidad), conectada con lo implementado.

## 5. Modelamiento — borrador

**FB:** espacio de búsqueda = Σⁿ, con Σ = A1 (26 símbolos) o A2 (36
símbolos), n ∈ {3,4,5,6} para A1 y {3,4,5} para A2. Verificación:
`candidato` es solución sii `SHA256(candidato) = hashObjetivo`.

**BT:** alfabeto de 67 símbolos (26 minúsculas + 26 mayúsculas + 10
dígitos + 5 símbolos `!@#$%`), longitud fija `n`. Estado parcial =
prefijo construido + conteo de cuántos caracteres de cada tipo lleva.
Estado terminal = prefijo de longitud `n`. Política del equipo:
`minLower=2, minUpper=1, minDigit=1, minSymbol=1`, sin caracteres
consecutivos iguales.

## 6. Diseño algorítmico — borrador

**FB:** enumeración exhaustiva tipo "odómetro" — cada posición del
candidato es un dígito en base `|Σ|`; se incrementa la posición más a la
derecha y se propaga acarreo, igual que contar. Garantiza visitar cada
cadena de Σⁿ exactamente una vez.

**BT:** construcción incremental carácter por carácter con dos podas:

- **Poda 1:** si la política prohíbe consecutivos iguales y el candidato
  a agregar repite el último carácter, se descarta sin explorar esa rama.
- **Poda 2 (factibilidad):** con los caracteres que quedan por poner
  (`restante = n - |prefijo| - 1`), ¿alcanza para cubrir lo que le falta
  al prefijo respecto a los mínimos de la política? Si no alcanza, se
  descarta la rama completa.

Los conteos de tipo (minúsculas/mayúsculas/dígitos/símbolos) se llevan
de forma incremental (se actualizan al agregar un carácter, no se
recalculan desde cero en cada nodo) — evita que la poda cueste O(n) por
nodo.

## 7. Pseudocódigo — listo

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

        // incrementar el odómetro, acarreo de derecha a izquierda
        pos ← n - 1
        mientras pos ≥ 0:
            idx[pos] ← idx[pos] + 1
            si idx[pos] < |Σ|:
                romper el ciclo interno
            idx[pos] ← 0
            pos ← pos - 1

        si pos < 0:
            retornar (encontrada=falso, candidatosEvaluados)   // Σⁿ agotado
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
        // Poda 1: consecutivos iguales
        si política.noConsecutivos y prefijo no vacío y último(prefijo) = c:
            nodosPodados ← nodosPodados + 1
            continuar con el siguiente c

        (lower', upper', digit', symbol') ← (lower,upper,digit,symbol) + tipo(c)

        faltante ← max(0, política.minLower - lower')
                  + max(0, política.minUpper - upper')
                  + max(0, política.minDigit - digit')
                  + max(0, política.minSymbol - symbol')

        // Poda 2: factibilidad — si ni con todo el espacio restante
        // alcanza para cumplir los mínimos, se descarta la rama
        si faltante > restante:
            nodosPodados ← nodosPodados + 1
            continuar con el siguiente c

        prefijo.agregar(c)
        backtrack(prefijo, n, política, lower', upper', digit', symbol')
        prefijo.quitarUltimo()   // deshacer — esto es "el retroceso" de backtracking
```

### 7.4 BT — Enumeración exhaustiva sin poda (para comparar)

```text
función exhaustivo(prefijo, n, política):
    nodosVisitados ← nodosVisitados + 1

    si |prefijo| = n:
        si prefijo cumple política (contando y verificando de una vez):
            soluciones ← soluciones + 1
        retornar

    para cada carácter c en Σ:
        prefijo.agregar(c)
        exhaustivo(prefijo, n, política)
        prefijo.quitarUltimo()
```

*(El pseudocódigo debe ajustarse a la notación exacta vista en clase si
difiere de esta — el algoritmo y las decisiones de poda sí son fieles a
`src/fb_bruteforce.hpp`, `src/fb_dictionary.hpp` y `src/bt_backtracking.hpp`.)*

## 8. Implementación — borrador

Decisiones no triviales a mencionar:

- FB reutiliza una sola estructura `SearchResult` tanto para fuerza
  bruta como para diccionario (mismos campos: encontrada, contraseña,
  candidatos evaluados, tiempo) — evita duplicar la interfaz.
- BT lleva los conteos de tipo de carácter de forma incremental
  (parámetros `lower, upper, digit, symbol` en cada llamada recursiva)
  en vez de recontar el prefijo completo en cada nodo — pasa la poda de
  O(n) a O(1) por nodo.
- Un solo `main.cpp` expone los comandos de ambos módulos
  (`hash, verify-ref, search, dict, gen-instances, bt, bt-compare`),
  como exige la Sección 11.
- SHA-256 vía `picosha2` (third_party, MIT) — no se implementó desde cero.

## 9. Análisis de complejidad — borrador

**FB:** tiempo O(|Σ|ⁿ) peor caso (evalúa todo Σⁿ, costo de hash O(1) por
candidato para longitudes acotadas). Espacio O(n) — solo el candidato
actual, nunca se genera Σⁿ completo en memoria. Confirmado empíricamente:
los candidatos evaluados coinciden exactamente con |Σ|ⁿ en las 7
configuraciones de peor caso (ver Sección 11).

**BT:** peor caso conserva la cota exponencial de FB (política vacía no
poda nada) — el árbol teórico completo tiene `Σ_{k=0}^{n} 67^k` nodos.
Con poda, el número de nodos efectivamente visitados es menor; cuánto
menor depende de la política (mientras más restrictiva, poda antes).
Espacio O(n) por la pila de recursión. **Falta:** cuantificar con datos
reales (ver Sección 11 — BT — pendiente porque no hay experimentos
corridos todavía).

## 10. Casos de prueba — listo

Instancia de referencia (común al curso): `abc12`, A2, n=5, hash
`8d51feb34e3e69f6fa6dffc577e2c60490cf9a7fcd835f9f6af1505b71d74773`.

Semilla del equipo = **2124** (apellidos Acevedo, Contreras, Peña,
orden alfabético, normalizados sin tildes/mayúsculas, suma ASCII mod
100000). Orden de alfabetos A1,A2,A1,A2,A1 confirmado oficialmente por
el profesor en el foro del curso.

| n | Alfabeto | Contraseña | SHA-256 |
|---|---|---|---|
| 4 | A1 | `slaz` | `d477fe9fdf5725d7ff091744b9662732735b32165ba8978fa116f176b5a25dfc` |
| 4 | A2 | `y70p` | `dc319045ebdcd8bd3af2e6459de2975233a05e371cd5e7ec3f8b88a5a43473a0` |
| 5 | A1 | `ixuxs` | `c16a61c136f28aa6f95c87747ab2f4a13ab7106babf6f62db7873200960c8bae` |
| 5 | A2 | `bgdaf` | `d6809ac7b6f13c1d90add5ef7fb3f2b8599b112809c50ed19251d9d68c14517f` |
| 6 | A1 | `ixmbgr` | `70bebf0bcde96437c8891522b46033087e12f7bfad3421cd1f068b3ee820b8c1` |

Verificación automatizada: `tests/test_fb.py`, `tests/test_bt.py`.

## 11. Experimentación — borrador

**FB — listo**, tablas completas en la nota de memoria del asistente
(`informe_experimentacion_fb.md`), calculadas sobre
`results/tiempos_fb.csv` y `results/comparacion_fb_diccionario.csv`
(datos reales, congelados). Incluye: crecimiento por n/alfabeto,
instancias propias, FB vs. diccionario oficial, tasa de éxito.

**BT — datos existen, pero no están en los CSV (bug a corregir).**
`results/bt_resultados.csv` y `results/bt_comparacion.csv` solo tienen
encabezado en el repo, pero Jerónimo ya corrió y verificó números reales
(ver **[Contribuciones individuales](CONTRIBUCIONES-INDIVIDUALES)**,
sección BT): `team n=5` → 51,916,800 soluciones; `relaxed n=3` →
226,252 soluciones (verificado por inclusión-exclusión); `team n=5` con
poda → 95.89% de reducción de nodos y ~14.5× más rápido que sin poda;
`team n=6` ≈ 345.76 s, `none n=6` ≈ 23.13 min. Falta que
`run_bt_experiments.sh` efectivamente escriba esas corridas a los CSV
(responsable: Peña) — los números ya existen, solo no quedaron
persistidos donde el informe los necesita.

## 12. Resultados — ver Sección 11

## 13. Análisis de resultados — borrador (solo FB, ver nota de memoria)

## 14. Comparación algorítmica — borrador

**FB vs. diccionario:** diccionario responde en <1.5 ms siempre
(recorre a lo sumo 500 candidatos), FB tarda de 390 ms a 4 min según
n/alfabeto. 0/5 instancias del equipo estaban en el diccionario oficial
(se generan por LCG, no son palabras comunes) — ilustra que el
diccionario es rápido pero no exhaustivo.

**BT con/sin poda:** ver **[Contribuciones individuales](CONTRIBUCIONES-INDIVIDUALES)**
— Jerónimo ya corrió `bt-compare` para varias configuraciones y
confirmó que el número de soluciones coincide entre ambas versiones
(verificación de correctitud que exige la Sección 8.2). Falta que esos
números queden en `results/bt_comparacion.csv` (ver Sección 11).

## 15. Conclusiones — PENDIENTE

Esto lo debe escribir el equipo — son las conclusiones que cada uno
tiene que poder defender oralmente en la sustentación.

## 16. Referencias — borrador

- picosha2 (SHA-256), dominio público / MIT — `src/third_party/picosha2.h`.
- Enunciado y rúbrica: `ADA_Practica1_FuerzaBruta_Backtracking.pdf` (raíz del repo).
- Falta: material teórico de clase que hayan citado, si aplica.

## 17. Uso de herramientas de IA — listo (contenido), falta trasladar al PDF

Cada integrante declara su propio uso por separado (correcto — el
enunciado pide declarar herramienta, fecha y para qué, y cada quien usó
una herramienta distinta):

- **Acevedo:** [Registro de uso de IA](Registro-de-uso-de-IA) (Claude), con [metodología](Metodologia-del-registro-de-IA) documentada aparte.
- **Contreras:** [Reporte de uso de IA de Jerónimo Contreras](Reporte-de-uso-de-IA-de-Jerónimo-Contreras) (ChatGPT).
- **Peña:** pendiente — falta su declaración de uso de IA, si aplica.

Falta: condensar las tres a un resumen de una sección para el PDF
final (los registros completos pueden quedar linkeados como anexo/wiki).

## 18. Contribución individual — borrador

Cada integrante puede detallar su parte en su propia página — Contreras
ya tiene la suya: **[Contribuciones individuales](CONTRIBUCIONES-INDIVIDUALES)**.
Acá va un resumen objetivo basado únicamente en el historial real de
commits del repositorio (`git log`), como verificación cruzada — la
Sección 13 del enunciado dice explícitamente que el docente puede
contrastar lo declarado contra los commits, así que esto sirve de
respaldo aunque cada quien redacte su parte con más detalle aparte:

**Juan José Acevedo Otálvaro — Módulo FB (11 commits)**
Implementación completa de FB: alfabetos, hash, fuerza bruta (odómetro),
ataque por diccionario, semilla del equipo y generador de instancias
(LCG). Corrección del diccionario provisional por el oficial del curso
tras aviso del profesor (con toda la propagación a CSV/gráficas/wiki
que eso implicó). Manejo de excepciones en la CLI. Experimentación de
FB (7 configuraciones de peor caso + 5 instancias propias), congelación
de resultados, scripts de reproducibilidad de gráficas. Documentación
del módulo FB, guía de uso Mac/Linux/Windows. Wiki: registro de uso de
IA y su metodología.

**Juan Esteban Peña Rojas — Módulo BT (5 commits)**
Implementación completa de Backtracking: estructura de política,
función de factibilidad (con la versión incremental O(1) por nodo),
poda por consecutivos repetidos, comparación con/sin poda, cálculo del
tamaño teórico del árbol. Integración de los comandos `bt`/`bt-compare`
en el `main.cpp` compartido. Corrección de conteos incrementales en
`feasible()`. Falta: su propia página de contribución (formato libre,
o siguiendo el de Contreras).

**Jerónimo Contreras — Testing / QA (1 commit, ver también su página)**
Tests automatizados de FB (`tests/test_fb.py`) y aportes a los de BT.
Documento de QA (`report/QA_FB_BT.md`), corrida y verificación real de
BT (soluciones, poda, tiempos — ver Secciones 11 y 14), gráficas de
comparación de BT, actualización del README a una versión unificada.

*(Conteo de commits verificable con `git log --format='%an' | sort | uniq -c`. Si alguien hizo trabajo real que no quedó en un commit — la Sección 13 del enunciado advierte que eso puede cuestionarse en sustentación — decláralo explícitamente y por qué no está en el historial.)*
