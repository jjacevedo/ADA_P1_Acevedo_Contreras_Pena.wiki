**Proyecto:** ADA_P1_Acevedo_Contreras_Pena  
**Módulo:** Fuerza Bruta (FB)  
**Integrante:** `[Jerónimo Contreras]`  
**Fecha:** 30 de agosto de 2026

> Este documento debe usarse como respaldo de la sección "Contribución individual" del informe. El nombre del integrante y las actividades declaradas deben coincidir con el historial real de commits del repositorio.

## 1. Actividades realizadas

Durante el trabajo del módulo de Fuerza Bruta se realizaron las siguientes actividades:

### 1.1 Pruebas funcionales

Se diseñaron y ejecutaron casos para comprobar:

- primera contraseña de A1, longitud 2: `aa`;
- contraseña intermedia de A1, longitud 2: `bb`;
- última contraseña de A1, longitud 2: `zz`;
- contraseña inexistente en A1, longitud 2;
- primera y última contraseña de A2;
- casos mínimos válidos con `n=1`.

Los resultados permitieron verificar el orden de enumeración, los límites del espacio de búsqueda y el recorrido completo cuando no existe coincidencia.

### 1.2 Pruebas de robustez

Se ejecutaron casos de entrada inválida para:

- alfabeto inexistente;
- hash vacío;
- hash demasiado corto;
- hash con caracteres no hexadecimales;
- hash con longitud incorrecta;
- hash de 64 caracteres con caracteres inválidos;
- `length=0`;
- `length=-1`.

Se registraron los comportamientos observados y los casos clasificados como PASS/FAIL para la documentación QA.

### 1.3 Validación de la instancia de referencia

Se verificó la instancia:

```text
Contraseña: abc12
Alfabeto: A2
n = 5
SHA-256:
8d51feb34e3e69f6fa6dffc577e2c60490cf9a7fcd835f9f6af1505b71d74773
```

La ejecución de `verify-ref` confirmó:

```text
Encontrada: SI
Contraseña recuperada: abc12
Candidatos evaluados: 50249
```

### 1.4 Experimentación

Se recopilaron tiempos y cantidades de candidatos para diferentes alfabetos y tamaños de entrada con el objetivo de contrastar el crecimiento teórico:

```text
O(|Σ|^n)
```

También se registró el punto a partir del cual el costo experimental se vuelve elevado.

### 1.5 Ataque por diccionario

Se verificó el funcionamiento del ataque de diccionario utilizando `resources/diccionario.txt` y se comparó conceptualmente con la estrategia exhaustiva de Fuerza Bruta.

### 1.6 Automatización de pruebas

Se creó/ajustó:

```text
tests/test_fb.py
```

El test automatizado comprueba la instancia de referencia, casos representativos de búsqueda, generación determinista de instancias y otros comportamientos de la CLI.

## 2. Evidencia verificable

Las actividades deben respaldarse mediante:

- commits del repositorio;
- archivo `tests/test_fb.py`;
- resultados registrados en `QA_FB_BT.md`;
- scripts y gráficas de experimentación;
- salida reproducible de los comandos documentados en `README.md`.

## 3. Relación con el informe

La contribución se refleja principalmente en:

- Sección 10 — Casos de prueba.
- Sección 11 — Experimentación.
- Sección 12 — Resultados.
- Sección 13 — Análisis de resultados.
- Sección 14 — Comparación algorítmica.


**Proyecto:** ADA_P1_Acevedo_Contreras_Pena  
**Módulo:** Backtracking (BT)  
**Integrante:** `[Jerónimo Contreras]`  
**Fecha:** 30 de agosto de 2026

> Este documento debe usarse como respaldo de la sección "Contribución individual" del informe. El nombre del integrante y las actividades declaradas deben coincidir con el historial real de commits del repositorio.

## 1. Actividades realizadas

Durante el trabajo de pruebas y análisis del módulo de Backtracking se realizaron las siguientes actividades:

### 1.1 Validación de políticas

Se verificaron las políticas implementadas:

```text
team
relaxed
none
```

Para `team` se confirmó:

```text
minLower = 2
minUpper = 1
minDigit = 1
minSymbol = 1
noConsecutive = 1
```

y una longitud mínima de:

```text
2 + 1 + 1 + 1 = 5
```

Para `relaxed` y `none` se verificaron sus parámetros y la permanencia de la restricción `noConsecutive`.

### 1.2 Casos imposibles

Se probaron longitudes que no pueden satisfacer la política `team`:

```text
team, n=3
team, n=4
```

En ambos casos BT determinó la imposibilidad desde la raíz:

```text
nodos_visitados = 1
soluciones = 0
```

Esto permitió comprobar el funcionamiento de la poda por factibilidad.

### 1.3 Validación de conteos

Se verificó el resultado de:

```text
team, n=5
```

con:

```text
soluciones = 51,916,800
```

El valor fue contrastado mediante un cálculo combinatorio independiente.

También se verificó:

```text
relaxed, n=3
soluciones = 226,252
```

mediante inclusión-exclusión.

### 1.4 Comparación con y sin poda

Se ejecutó `bt-compare` para varias configuraciones:

```text
none, n=3
relaxed, n=3
team, n=3
relaxed, n=4
team, n=5
```

En todos los casos:

```text
soluciones_iguales = 1
```

Se registraron:

- nodos del árbol completo;
- nodos visitados con poda;
- nodos podados;
- porcentaje de reducción;
- soluciones;
- tiempo con poda;
- tiempo sin poda.

El caso `team, n=5` mostró una reducción del espacio de búsqueda de:

```text
95.8857 %
```

y una ejecución aproximadamente 14.5 veces más rápida con poda.

### 1.5 Pruebas de rendimiento

Se ejecutaron casos adicionales de tamaño 6 para identificar el crecimiento del costo:

```text
team, n=6  ≈ 345.76 s
none, n=6  ≈ 23.13 min
```

Estos resultados se utilizaron para justificar el punto a partir del cual las pruebas dejan de ser prácticas en el equipo utilizado.

### 1.6 Automatización

Se mantuvo y verificó el test automatizado:

```text
tests/test_bt.py
```

El test comprueba parámetros de las políticas, conteos, efecto de la poda y equivalencia de soluciones entre exploración con y sin poda.

### 1.7 Gráficas

Se generaron las gráficas:

```text
results/bt_tiempo_vs_n.png
results/bt_poda_vs_sin_poda.png
```

La primera muestra el crecimiento temporal de BT y la segunda el efecto de la poda.

## 2. Evidencia verificable

Las actividades deben respaldarse mediante:

- commits del repositorio;
- archivo `tests/test_bt.py`;
- resultados registrados en `QA_FB_BT.md`;
- resultados de `bt` y `bt-compare`;
- scripts de generación de gráficas;
- imágenes de las gráficas;
- salida reproducible mediante los comandos del `README.md`.

## 3. Relación con el informe

La contribución se refleja principalmente en:

- Sección 6 — Diseño algorítmico.
- Sección 9 — Análisis de complejidad.
- Sección 10 — Casos de prueba.
- Sección 11 — Experimentación.
- Sección 12 — Resultados.
- Sección 13 — Análisis de resultados.
- Sección 14 — Comparación algorítmica.
