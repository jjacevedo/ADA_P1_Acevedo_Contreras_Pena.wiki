# Contribuciones individuales

**Proyecto:** `ADA_P1_Acevedo_Contreras_Pena`

Por integrante, en orden alfabético de apellido. Cada sección detalla
actividades concretas y su respaldo verificable (commits, archivos,
tests) — la Sección 13 del enunciado dice explícitamente que el docente
puede contrastar esto contra el historial de commits, así que cada
actividad listada acá debe poder rastrearse ahí.

Verificación rápida de conteo de commits por autor:
```bash
git log --format='%an' | sort | uniq -c
```

---

## Juan José Acevedo Otálvaro — Módulo FB

**11 commits.**

### Implementación

Desarrollo completo del módulo FB: alfabetos A1/A2
(`src/fb_alphabet.hpp`), wrapper de SHA-256 sobre picosha2
(`src/fb_hash.hpp`), enumeración exhaustiva tipo odómetro
(`src/fb_bruteforce.hpp`), ataque por diccionario
(`src/fb_dictionary.hpp`), cálculo de la semilla del equipo y
generador LCG de instancias (`src/fb_seed.hpp`), y la CLI que expone
todo eso (`src/main.cpp`).

### Corrección del diccionario oficial

El diccionario que se venía usando (`resources/diccionario.txt`) era
un archivo provisional. Cuando el profesor avisó por el foro y adjuntó
el oficial, se reemplazó el archivo, se recalcularon todos los datos
que dependían de él (caso de control, tablas de comparación,
gráficas), y se verificó que las 5 instancias propias del equipo
seguían sin aparecer en la lista real.

### Manejo de errores de la CLI

Se encontró que un alfabeto inválido o un archivo de diccionario
inexistente hacían terminar el programa abruptamente (`abort`, sin
mensaje útil). Se corrigió capturando esas excepciones en `main()` y
devolviendo un error controlado.

### Experimentación

Corrida de las 7 configuraciones de peor caso y las 5 instancias
propias del equipo (`run_experiments.sh`), congelación de esos
resultados en `results/tiempos_fb.csv` y
`results/comparacion_fb_diccionario.csv`, y scripts de Python para
regenerar las gráficas de forma reproducible
(`plot_tiempos_fb.py`, `plot_fb_vs_diccionario.py`).

### Documentación

README del módulo FB, guía de instalación y ejecución para Mac/Linux/
Windows, y la wiki completa de uso de IA (registro detallado +
metodología).

**Respaldo verificable:** commits en `git log` con autor "Juan José
Acevedo Otálvaro"; `src/fb_*.hpp`; `run_experiments.sh`;
`plot_tiempos_fb.py`, `plot_fb_vs_diccionario.py`; `results/tiempos_fb.csv`,
`results/comparacion_fb_diccionario.csv`, `results/instancias_txt/`.

---

## Jerónimo Contreras — Testing y QA (FB y BT)

**1 commit** (consolidado — ver detalle abajo).

### Módulo FB

**Pruebas funcionales:** se diseñaron y ejecutaron casos para
comprobar la primera, una intermedia y la última contraseña de A1 y A2
en n=2, una contraseña inexistente, y casos mínimos con n=1. Esto
permitió verificar el orden de enumeración y el recorrido completo del
espacio cuando no hay coincidencia.

**Pruebas de robustez:** se probaron entradas inválidas — alfabeto
inexistente, hash vacío, hash corto, hash con caracteres no
hexadecimales, hash de longitud incorrecta, `length=0` y `length=-1` —
y se clasificaron como PASS/FAIL en `report/QA_FB_BT.md`.

**Validación de la instancia de referencia:** se confirmó que
`verify-ref` recupera `abc12` con 50,249 candidatos evaluados.

**Experimentación:** se recopilaron tiempos y candidatos para
distintos alfabetos y tamaños, contrastando el crecimiento con la cota
teórica `O(|Σ|ⁿ)`.

**Diccionario:** se verificó el funcionamiento del ataque por
diccionario contra `resources/diccionario.txt`, incluyendo la
regresión posterior al cambio de diccionario (`access123`, posición
484).

**Automatización:** creación de `tests/test_fb.py`, que compila el
binario y corre la CLI real (hash de referencia, `verify-ref`,
búsqueda directa, casos frontera, generación determinista de
instancias).

### Módulo BT

**Validación de políticas:** se confirmaron los parámetros de `team`,
`relaxed` y `none`, y la longitud mínima que exige `team` (`2+1+1+1=5`).

**Casos imposibles:** se probó que `team` en n=3 y n=4 se poda desde la
raíz (`nodos_visitados=1, soluciones=0`), confirmando la poda por
factibilidad.

**Validación de conteos:** se corrió `team, n=5` (51,916,800
soluciones) y `relaxed, n=3` (226,252 soluciones), y ambos se
contrastaron con un cálculo combinatorio independiente
(inclusión-exclusión) — coincidencia exacta en los dos casos.

**Comparación con y sin poda:** se corrió `bt-compare` para `none/
relaxed/team` en n=3, `relaxed` en n=4 y `team` en n=5, confirmando en
todos los casos que el número de soluciones no cambia con la poda. El
caso `team, n=5` mostró 95.89% de reducción de nodos y ~14.5× más
rápido con poda.

**Pruebas de tamaño 6:** `team, n=6` (~345.76 s) y `none, n=6` (~23.13
min), usadas para ubicar el punto donde BT deja de ser práctico.

**Automatización:** mantenimiento de `tests/test_bt.py` (parámetros de
política, conteos, efecto de la poda, equivalencia de soluciones
con/sin poda).

**Gráficas:** `results/bt_tiempo_vs_n.png` y
`results/bt_poda_vs_sin_poda.png`.

**Documentación:** `report/QA_FB_BT.md` completo (22 secciones: desde
pruebas funcionales hasta conclusiones y evidencia de regresión), y
actualización del README a una versión unificada para FB y BT.

**Respaldo verificable:** `tests/test_fb.py`, `tests/test_bt.py`,
`report/QA_FB_BT.md`, `results/bt_tiempo_vs_n.png`,
`results/bt_poda_vs_sin_poda.png`, `results/graficar_bt.py`,
`results/graficar_bt_comparacion.py`, commit "Actualiza documentación
QA y tests".

---

## Juan Esteban Peña Rojas — Módulo BT

**5 commits.**

### Implementación

Desarrollo completo del módulo BT en `src/bt_backtracking.hpp`:
estructura de política (`minLower/minUpper/minDigit/minSymbol` +
prohibición de consecutivos), función de factibilidad, backtracking
con poda, versión sin poda para comparar, y cálculo del tamaño teórico
del árbol completo (`Σ_{k=0}^{n} |Σ|^k`).

### Integración

Los comandos `bt` y `bt-compare` se agregaron al `main.cpp` compartido
con el módulo FB, como exige la Sección 11 del enunciado (un solo
`main.cpp` para todo el proyecto).

### Corrección de la función de factibilidad

Se cambió la función de factibilidad de recontar el prefijo completo
en cada nodo (O(n) por nodo) a llevar los conteos de forma incremental
como parámetros de la recursión (O(1) por nodo) — corrección que
también ajustó el `assert` correspondiente en `tests/test_bt.py`.

### Limpieza del repositorio

Eliminación de archivos que no debían quedar en el repo (zips,
ejecutables sueltos) y consolidación del README de BT dentro del README
único del proyecto.

**Respaldo verificable:** commits en `git log` con autor "Juan Esteban
Peña" / "Juan Esteban Peña Rojas"; `src/bt_backtracking.hpp`;
`run_bt_experiments.sh`; `plot_bt.py`.

*(Esta sección se armó a partir de los commits y el código — Peña
puede ampliarla con su propia narrativa si quiere agregar contexto que
no quede explícito en el diff.)*
