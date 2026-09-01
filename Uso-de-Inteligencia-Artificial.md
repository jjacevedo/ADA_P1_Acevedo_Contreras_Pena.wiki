# Uso de Inteligencia Artificial

Declaración según lo que exige la Sección 14 del enunciado: herramienta, período y para qué se usó. Cada integrante usó una herramienta distinta, así que va por separado.

| Integrante | Herramienta | Período |
|---|---|---|
| Acevedo Otálvaro, Juan José | Claude (Claude Code) | 23 al 31 de agosto de 2026 |
| Contreras, Jerónimo | ChatGPT (OpenAI) | agosto de 2026 |
| Peña Rojas, Juan Esteban | ChatGPT (OpenAI) | agosto de 2026 |

---

## Acevedo — Módulo FB

Se usó durante todo el desarrollo del módulo FB: para entender el enunciado, para limpiar y simplificar el código ya escrito, para revisar errores de compilación y comportamiento inesperado de la CLI, para armar el repositorio de GitHub y la wiki, y para organizar los resultados de la experimentación a partir de datos que el propio programa generó al ejecutarse. La IA no calculó ni inventó ningún número de la experimentación, solo los organizó y ayudó a interpretarlos.

<details>
<summary>Metodología del registro (cómo se armó, y qué distingue una sugerencia de la IA de una decisión aplicada al proyecto)</summary>


Este documento no corresponde a una transcripción literal de la conversación mantenida con la IA. Se construyó como un **registro cronológico y resumido del proceso de trabajo**, con el objetivo de dejar evidencia de cómo se utilizó la inteligencia artificial durante el desarrollo de la práctica.

El registro se elaboró a partir de las interacciones realizadas durante el desarrollo del proyecto y conserva los aspectos relevantes para entender el proceso: consultas realizadas, decisiones tomadas, explicaciones solicitadas, código propuesto o revisado, pruebas ejecutadas, resultados obtenidos, errores detectados y cambios realizados posteriormente.

### ¿Cómo se construyó cada entrada?

Cada entrada resume una etapa o interacción relevante y busca responder, de forma breve, a cuatro preguntas:

1. **¿Qué se estaba haciendo?**  
   Se describe el problema, tarea o etapa del proyecto en la que se encontraba el equipo.

2. **¿Qué papel tuvo la IA?**  
   Se indica si la IA fue utilizada para explicar conceptos, revisar una implementación, proponer una solución, analizar resultados, detectar posibles problemas, orientar una decisión o revisar el estado del proyecto.

3. **¿Qué se hizo finalmente?**  
   Se registra la decisión o acción que tomó el equipo después de la interacción. Esto permite diferenciar una sugerencia de la IA de una decisión efectivamente aplicada al proyecto.

4. **¿Cuál fue el resultado?**  
   Cuando corresponde, se incluyen las pruebas ejecutadas, resultados obtenidos, archivos modificados o conclusiones alcanzadas.

### Criterio de registro

No todas las interacciones de la conversación se registran como entradas independientes. Se agruparon aquellas que pertenecen a una misma etapa del desarrollo para evitar convertir el documento en una copia innecesariamente extensa de la conversación.

Por ejemplo, varias consultas relacionadas con la implementación de un mismo archivo pueden aparecer resumidas en una sola entrada cuando forman parte de una misma actividad.

Por otro lado, se conservaron como entradas independientes aquellas interacciones que produjeron una decisión, cambio, prueba o resultado relevante para el proyecto.

### Diferencia entre aporte de la IA y trabajo del equipo

El registro busca distinguir entre:

- **Consulta o recomendación de la IA:** una explicación, propuesta o revisión realizada durante la conversación.
- **Decisión del equipo:** la decisión tomada por los integrantes después de analizar la recomendación.
- **Implementación:** código o cambios efectivamente incorporados al proyecto.
- **Validación:** pruebas ejecutadas por el equipo para comprobar que una implementación funcionaba.
- **Resultado experimental:** datos obtenidos al ejecutar los experimentos en el computador del equipo.

Por esta razón, que una entrada indique que la IA propuso o recomendó algo **no significa necesariamente que esa propuesta haya sido incorporada al proyecto**. Cuando fue posible, el registro especifica qué se terminó implementando y verificando.

### Naturaleza de los resultados

Los resultados experimentales incluidos en este registro corresponden a ejecuciones realizadas sobre el proyecto y no a valores estimados por la IA.

Por ejemplo, cuando se registran tiempos de ejecución, cantidad de candidatos evaluados o contraseñas recuperadas, estos valores provienen de las ejecuciones realizadas por el equipo en su entorno de desarrollo.

La IA se utilizó posteriormente para ayudar a interpretar esos resultados, detectar inconsistencias y organizar su presentación.

### Propósito del registro

El propósito de este documento es proporcionar trazabilidad sobre el uso de IA durante el desarrollo de la práctica y permitir identificar:

- qué aspectos fueron consultados a la IA;
- qué tipo de asistencia se recibió;
- qué decisiones se tomaron durante el desarrollo;
- qué pruebas se realizaron;
- cómo se validaron las implementaciones;
- y cómo evolucionó el proyecto hasta su estado actual.

Por tanto, el documento debe entenderse como una **bitácora resumida del uso de IA durante el desarrollo**, y no como una conversación completa ni como un reemplazo de la documentación técnica del proyecto.

### Flujo general utilizado

En términos generales, el uso de IA durante esta etapa siguió el siguiente flujo:

```text
Problema o tarea
      ↓
Consulta a la IA
      ↓
Explicación / propuesta / revisión
      ↓
Decisión del integrante
      ↓
Implementación en VS Code
      ↓
Ejecución y validación local
      ↓
Resultado real
      ↓
Análisis y registro
```

---

</details>

<details>
<summary>Registro completo, entrada por entrada</summary>

## Entrada 1 — Definición del registro de uso de IA

Se decidió mantener durante el desarrollo de la práctica una transcripción resumida del uso de IA, debido a que el profesor exige registrar cómo se utilizó la herramienta.

Se acordó que el registro no tendría que reproducir literalmente cada mensaje, sino documentar las consultas, decisiones, explicaciones, implementaciones, correcciones, pruebas y aportes relevantes realizados durante el desarrollo.

---

## Entrada 2 — Comprensión inicial del documento

Se solicitó sintetizar y explicar el documento de la práctica de una manera más comprensible.

El equipo está conformado por tres integrantes:

- Un integrante encargado de BT.
- Un integrante encargado de FB.
- Un integrante encargado de testing.

Se decidió que el estudiante encargado de este registro desarrollaría el módulo **FB (Fuerza Bruta)**.

La IA explicó el contexto general de la práctica y enfocó la explicación hacia las responsabilidades específicas del módulo FB.

---

## Entrada 3 — Inicio de la implementación

Después de revisar los conceptos teóricos vistos en clase, se decidió pasar directamente a la implementación.

Se estableció que inicialmente no existía código funcional del proyecto y que el desarrollo comenzaría desde cero.

---

## Entrada 4 — Enumeración mediante índices

Se presentó el pseudocódigo de una búsqueda exhaustiva mediante un "odómetro" de base `|Σ|`.

El algoritmo utiliza:

- Un índice por cada posición de la contraseña.
- Inicialización de todos los índices en cero.
- Construcción del candidato actual.
- Cálculo de SHA-256.
- Comparación contra el hash objetivo.
- Incremento de la posición más a la derecha.
- Propagación del acarreo cuando una posición alcanza el tamaño del alfabeto.
- Terminación cuando se agota completamente `Σⁿ`.

Se estableció esta estrategia como base de la implementación de FB.

---

## Entrada 5 — Integración de SHA-256

Se indicó que la implementación de SHA-256 mediante `picosha2` ya había sido consultada y preparada previamente.

Se decidió utilizar un wrapper sencillo:

```cpp
inline std::string sha256_hex(const std::string& input) {
    return picosha2::hash256_hex_string(input);
}
```

El objetivo fue mantener la integración sencilla y separar la función de hashing del algoritmo de búsqueda.

---

## Entrada 6 — Implementación de alfabetos

Se implementó `fb_alphabet.hpp`.

Se definieron los dos alfabetos del proyecto:

```text
A1 = abcdefghijklmnopqrstuvwxyz
A2 = abcdefghijklmnopqrstuvwxyz0123456789
```

También se implementó una función para obtener el alfabeto a partir de su nombre (`a1` o `a2`), ignorando diferencias entre mayúsculas y minúsculas.

La implementación se mantuvo deliberadamente sencilla.

---

## Entrada 7 — Implementación de Fuerza Bruta

Se implementó `fb_bruteforce.hpp`.

La implementación incluye:

- `SearchResult`.
- Indicador de éxito.
- Contraseña recuperada.
- Cantidad de candidatos evaluados.
- Tiempo de ejecución.
- Normalización del hash hexadecimal.
- Enumeración exhaustiva mediante índices.
- Propagación del acarreo.
- Medición del tiempo con `std::chrono`.

La estructura principal utilizada fue:

```text
Σⁿ
 ↓
índices
 ↓
candidato
 ↓
SHA-256
 ↓
comparación
 ↓
incremento del odómetro
```

Se buscó mantener el código relativamente compacto sin sacrificar las métricas necesarias para la experimentación.

---

## Entrada 8 — Implementación del CLI

Se implementó `main.cpp` como interfaz de línea de comandos.

Se incorporaron comandos para:

```text
hash
verify-ref
search
dict
gen-instances
```

El programa permite:

- Calcular SHA-256.
- Verificar la implementación contra la instancia de referencia.
- Ejecutar búsqueda exhaustiva.
- Ejecutar ataque por diccionario.
- Generar las instancias propias del equipo.

También se implementó un parser sencillo para argumentos de tipo:

```text
--clave valor
```

---

## Entrada 9 — Implementación del ataque por diccionario

Se implementó `fb_dictionary.hpp`.

El algoritmo:

1. Abre `resources/diccionario.txt`.
2. Lee los candidatos línea por línea.
3. Ignora líneas vacías.
4. Calcula SHA-256 para cada candidato.
5. Compara con el hash objetivo.
6. Detiene la búsqueda al encontrar coincidencia.
7. Registra candidatos evaluados y tiempo.

Se reutilizó `SearchResult` para mantener una estructura común con Fuerza Bruta.

---

## Entrada 10 — Generación de instancias

Se implementó `fb_seed.hpp`.

La implementación incluye:

- Normalización de apellidos.
- Eliminación de tildes.
- Conversión a minúsculas.
- Eliminación de caracteres no alfabéticos.
- Cálculo de la semilla del equipo.
- Generador LCG.
- Generación de contraseñas a partir del estado del LCG.

Se mantuvo el estado del LCG entre las diferentes contraseñas, de acuerdo con el procedimiento establecido para las instancias.

---

## Entrada 11 — Primera validación de la implementación

Se ejecutó:

```bash
./ada_p1_fb verify-ref
```

Resultado:

```text
Instancia de referencia: "abc12" sobre A2, n=5
Hash objetivo: 8d51feb34e3e69f6fa6dffc577e2c60490cf9a7fcd835f9f6af1505b71d74773
Encontrada: SI
Contraseña recuperada: abc12
Candidatos evaluados: 50249
Tiempo (ms): 70.7228
[OK] Implementacion validada correctamente.
```

La instancia de referencia fue recuperada correctamente.

Esto permitió validar que la enumeración exhaustiva, el cálculo de SHA-256 y la comparación contra el hash estaban funcionando.

---

## Entrada 12 — Prueba de caso negativo

Se decidió comprobar que Fuerza Bruta también terminara correctamente cuando el hash objetivo no perteneciera al espacio de búsqueda.

Se calculó el hash de:

```text
abc1
```

y se buscó dentro de:

```text
A1³
```

Como `abc1` tiene longitud 4, no puede pertenecer al espacio de contraseñas de longitud 3.

El hash obtenido fue:

```text
dbfcfd0d87220f629339bd3adcf452d083fde3246625fb3a93e314f833e20d37
```

Se ejecutó:

```bash
./ada_p1_fb search --alphabet a1 --length 3 --hash dbfcfd0d87220f629339bd3adcf452d083fde3246625fb3a93e314f833e20d37
```

Resultado:

```text
alfabeto=a1 |sigma|=26 n=3
encontrada=0
candidatos_evaluados=17576
tiempo_ms=21.3944
```

Se comprobó:

```text
26³ = 17.576
```

y el programa evaluó exactamente 17.576 candidatos.

Esto confirmó que el algoritmo agota completamente el espacio cuando no existe coincidencia.

---

## Entrada 13 — Prueba positiva del diccionario

Se inspeccionó el archivo:

```text
resources/diccionario.txt
```

La primera entrada era:

```text
password
```

Se calculó su hash:

```text
5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
```

Se ejecutó:

```bash
./ada_p1_fb dict --hash 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
```

Resultado:

```text
diccionario=resources/diccionario.txt
encontrada=1
password=password
candidatos_evaluados=1
tiempo_ms=0.126166
```

Como `password` era el primer candidato del archivo, se confirmó que el ataque por diccionario encuentra correctamente una coincidencia y detiene la búsqueda inmediatamente.

**Nota posterior (29/08/2026):** este `resources/diccionario.txt` resultó ser un archivo provisional, no el oficial de la práctica. El profesor mandó el archivo real por correo (mismo formato, 500 líneas, pero contenido distinto: password/qwerty/admin/letmein/etc.). Se reemplazó el recurso; esta entrada ya está actualizada con el resultado real contra el archivo oficial.

---

## Entrada 14 — Validación de los dos algoritmos

Después de las pruebas anteriores se consideró validada funcionalmente la implementación de:

- Fuerza Bruta.
- Ataque por diccionario.

Se distinguieron los casos:

```text
FB:
  caso positivo ✓
  caso negativo ✓

Diccionario:
  caso positivo ✓
```

Se aclaró que los tiempos de estas pruebas funcionales no debían utilizarse todavía como comparación de rendimiento, debido a que no representaban necesariamente las mismas instancias.

---

## Entrada 15 — Apellidos y semilla del equipo

Los apellidos proporcionados para generar las instancias fueron:

```text
Acevedo
Contreras
Peña
```

Ya estaban en orden alfabético.

Después de normalizarlos:

```text
acevedo
contreras
pena
```

La cadena concatenada quedó:

```text
acevedocontreraspena
```

La semilla calculada fue:

```text
2124
```

Se verificó que la implementación de la semilla y del LCG coincidía con la especificación disponible.

---

## Entrada 16 — Ambigüedad sobre el orden A1/A2

Se detectó que el documento indicaba que las instancias debían alternar entre A1 y A2, pero remitía a InteractivaVirtual para confirmar el orden.

Inicialmente no se encontró el orden específico.

Se decidió no asumirlo silenciosamente y consultar al profesor.

---

## Entrada 17 — Confirmación oficial del orden de alfabetos

El profesor confirmó oficialmente que la secuencia debía ser:

```text
Instancia 1 → A1, n=4
Instancia 2 → A2, n=4
Instancia 3 → A1, n=5
Instancia 4 → A2, n=5
Instancia 5 → A1, n=6
```

Esto confirmó que la implementación utilizada en `main.cpp` era correcta.

La razón adicional indicada por el profesor fue que A2 no se utiliza para longitud 6, por lo que la quinta instancia necesariamente debe utilizar A1.

---

## Entrada 18 — Generación de las instancias propias

Se ejecutó:

```bash
./ada_p1_fb gen-instances --apellidos "Acevedo,Contreras,Peña"
```

Resultado:

```text
Semilla del equipo = 2124
```

Las cinco instancias generadas fueron:

| # | n | Alfabeto | Contraseña | SHA-256 |
| - | - | -------- | ---------- | ------- |
| 1 | 4 | A1 | `slaz`   | `d477fe9fdf5725d7ff091744b9662732735b32165ba8978fa116f176b5a25dfc` |
| 2 | 4 | A2 | `y70p`   | `dc319045ebdcd8bd3af2e6459de2975233a05e371cd5e7ec3f8b88a5a43473a0` |
| 3 | 5 | A1 | `ixuxs`  | `c16a61c136f28aa6f95c87747ab2f4a13ab7106babf6f62db7873200960c8bae` |
| 4 | 5 | A2 | `bgdaf`  | `d6809ac7b6f13c1d90add5ef7fb3f2b8599b112809c50ed19251d9d68c14517f` |
| 5 | 6 | A1 | `ixmbgr` | `70bebf0bcde96437c8891522b46033087e12f7bfad3421cd1f068b3ee820b8c1` |

Las contraseñas se conservaron para validación interna, mientras que los hashes se utilizaron como objetivos de búsqueda.

---

## Entrada 19 — Validación de una instancia propia

Se decidió no ejecutar las cinco instancias propias individualmente porque el algoritmo ya había sido validado mediante:

- instancia positiva de referencia;
- caso negativo;
- generación reproducible de instancias;
- hash correcto de las instancias;
- prueba de una instancia propia.

Se ejecutó la primera instancia:

```bash
./ada_p1_fb search --alphabet a1 --length 4 --hash d477fe9fdf5725d7ff091744b9662732735b32165ba8978fa116f176b5a25dfc
```

Resultado:

```text
alfabeto=a1 |sigma|=26 n=4
encontrada=1
password=slaz
candidatos_evaluados=323830
tiempo_ms=387.997
```

Se comprobó que:

```text
26⁴ = 456.976
```

y que `slaz` fue encontrada antes de agotar el espacio.

---

## Entrada 20 — Diseño de la experimentación

Una vez validada la implementación, se decidió pasar a la experimentación.

Se identificaron las siete configuraciones oficiales:

| Alfabeto | n | Espacio |
| -------- | - | ------- |
| A1 | 3 | 17.576      |
| A1 | 4 | 456.976     |
| A1 | 5 | 11.881.376  |
| A1 | 6 | 308.915.776 |
| A2 | 3 | 46.656      |
| A2 | 4 | 1.679.616   |
| A2 | 5 | 60.466.176  |

Se decidió ejecutar las siete configuraciones para obtener una visión completa del crecimiento de la búsqueda exhaustiva.

También se distinguieron:

- experimentos de peor caso;
- instancias reales del equipo;
- comparación contra diccionario.

---

## Entrada 21 — Resultados experimentales de FB

Se realizaron los experimentos correspondientes a las siete configuraciones.

Los resultados quedaron registrados en:

```text
results/tiempos_fb.csv
```

También se generó la gráfica:

```text
results/tiempo_vs_n_fb.png
```

Los resultados permitieron observar el crecimiento exponencial asociado al tamaño del espacio de búsqueda.

La configuración A1 con n=6 presentó un costo especialmente alto, llegando aproximadamente a 11,4 minutos en el peor caso.

---

## Entrada 22 — Comparación FB vs. diccionario

Inicialmente se detectó que las mediciones de FB y diccionario estaban almacenadas en archivos separados.

Se aclaró que esto no significaba que las mediciones FB faltaran, sino que estaban registradas en:

```text
results/tiempos_fb.csv
```

mientras que las mediciones del diccionario estaban en:

```text
results/comparacion_fb_diccionario.csv
```

Se modificó `run_experiments.sh` para que la comparación ejecutara ambos métodos sobre el mismo hash y almacenara ambas mediciones en una misma fila.

El nuevo encabezado fue:

```text
alfabeto,n,candidatos_fb,tiempo_fb_ms,encontrada_fb,candidatos_dict,tiempo_dict_ms,encontrada_dict
```

El caso de control (`access123` desde que se reemplazó el diccionario, ver Entrada 13) quedó marcado como `n/a` para FB porque intentar Fuerza Bruta sobre una longitud 9 produciría un espacio de:

```text
26⁹
```

lo cual no era una prueba razonable para este experimento.

La configuración A1 n=6 se mantuvo como medición independiente debido a su duración.

---

## Entrada 23 — Congelación de resultados

Se ejecutó nuevamente el script de experimentación y se regeneraron los CSV con los resultados de la corrida correspondiente.

A1 n=6 no se volvió a ejecutar debido a su elevado tiempo de ejecución. Se utilizaron los resultados reales previamente obtenidos y se incorporaron a los archivos de resultados.

Se estableció una regla para el proyecto:

> Los resultados experimentales quedan congelados y no se volverán a ejecutar salvo que se detecte un error real en el algoritmo, procedimiento experimental, datos o interpretación.

---

## Entrada 24 — Revisión de reproducibilidad de las gráficas

Se detectó que:

```text
results/tiempo_vs_n_fb.png
```

estaba desactualizada y contenía números correspondientes a una corrida anterior.

Se regeneró la gráfica utilizando los datos congelados de:

```text
results/tiempos_fb.csv
```

Además, se creó:

```text
plot_tiempos_fb.py
```

para que la gráfica pudiera reproducirse a partir del CSV.

También se incorporó:

```text
plot_fb_vs_diccionario.py
```

para reproducir la gráfica de comparación entre Fuerza Bruta y diccionario.

Esto mejoró la reproducibilidad del proyecto y evitó depender de una gráfica generada manualmente.

---

## Entrada 25 — Tablas y análisis experimental

Se construyeron cuatro tablas principales:

1. Crecimiento de Fuerza Bruta.
2. Instancias propias del equipo.
3. Comparación FB vs. diccionario.
4. Tasa de éxito.

También se analizaron:

- Diferencias entre A1 y A2.
- Efecto del incremento de n.
- Crecimiento teórico de `|Σ|ⁿ`.
- Punto de impracticabilidad de Fuerza Bruta.
- Ventajas del ataque por diccionario.
- Limitaciones del ataque por diccionario.
- Comparación de tasas de éxito.
- Gráficas requeridas por el enunciado.

Se observó que A2 presenta un crecimiento más rápido porque:

```text
|A1| = 26
|A2| = 36
```

por lo que incrementar la longitud multiplica el espacio de búsqueda por 26 en A1 y por 36 en A2.

También se identificó que la corrida larga de A1 n=6 puede presentar variaciones de rendimiento debido a condiciones del equipo, incluyendo posible thermal throttling.

---

## Entrada 26 — Archivo adicional de resultados

Durante la revisión apareció un archivo que inicialmente no había sido creado directamente durante el flujo de trabajo:

```text
results/fb_vs_diccionario.png
```

Se verificó que sus números coincidían con los CSV oficiales.

Se decidió conservarlo.

Posteriormente se añadió:

```text
plot_fb_vs_diccionario.py
```

para hacer reproducible la gráfica correspondiente.

---

## Entrada 27 — Congelación del repositorio

El desarrollo del módulo se hizo paso a paso, archivo por archivo, en el orden en que aparece en este registro (alfabeto, hash, fuerza bruta, CLI, diccionario, semilla, validación, experimentación, reproducibilidad de gráficas).

Ese avance no se fue registrando con commits a medida que se hacía — se trabajó de forma offline, sin llevar control de versiones durante el proceso. Al terminar, todos los cambios (implementación, `run_experiments.sh`, resultados, gráficas y sus scripts, README) se organizaron y se subieron al repositorio de una vez.

Se incluyeron:

- código fuente completo del módulo (`src/`);
- `run_experiments.sh`;
- `results/tiempos_fb.csv`;
- `results/comparacion_fb_diccionario.csv`;
- `plot_tiempos_fb.py`;
- `plot_fb_vs_diccionario.py`;
- `results/fb_vs_diccionario.png`;
- README actualizado.

Los cambios fueron finalmente **commiteados y pusheados** al repositorio.

---

## Entrada 28 — Revisión del repositorio

Se revisó el repositorio:

```text
jjacevedo/ADA_P1_Acevedo_Contreras_Pena
```

La estructura actual incluye:

```text
src/
├── fb_alphabet.hpp
├── fb_bruteforce.hpp
├── fb_dictionary.hpp
├── fb_hash.hpp
├── fb_seed.hpp
├── main.cpp
└── third_party/
    └── picosha2.h

resources/
└── diccionario.txt

results/
├── comparacion_fb_diccionario.csv
├── fb_vs_diccionario.png
├── tiempo_vs_n_fb.png
├── tiempos_fb.csv
└── instancias_txt/
    ├── a1_n3_peor_caso.txt
    ├── a1_n4_peor_caso.txt
    ├── a1_n4_instancia_equipo.txt
    ├── a1_n5_peor_caso.txt
    ├── a1_n5_instancia_equipo.txt
    ├── a2_n3_peor_caso.txt
    ├── a2_n4_peor_caso.txt
    ├── a2_n4_instancia_equipo.txt
    ├── a2_n5_peor_caso.txt
    ├── a2_n5_instancia_equipo.txt
    ├── comparacion_a1_n4.txt
    ├── comparacion_a1_n5.txt
    ├── comparacion_a2_n4.txt
    ├── comparacion_a2_n5.txt
    └── comparacion_control_n9.txt

tests/
└── .gitkeep

report/
└── .gitkeep

plot_tiempos_fb.py
plot_fb_vs_diccionario.py
run_experiments.sh
README.md
```

`results/instancias_txt/` se agregó después: la rúbrica exige un `.txt` por instancia en `results/`, además de los `.csv` y `.png` — `run_experiments.sh` ahora escribe uno por cada corrida, reusando la misma salida que imprime el CLI.

Se verificó que la implementación, resultados, scripts de reproducibilidad y documentación técnica están actualmente en el repositorio.

---

## Entrada 29 — Reemplazo del diccionario por el archivo oficial del curso

El profesor envió un anuncio: el `diccionario.txt` (500 candidatos sintéticos) mencionado en el enunciado no estaba disponible, y un equipo lo reportó. El profesor adjuntó el archivo oficial y aclaró que ninguna de las 5 contraseñas propias del equipo debería aparecer ahí (se generan por semilla/LCG), y que eso no es un error — es justo lo que la Sección 8.1 pide discutir.

El `resources/diccionario.txt` que se venía usando hasta ese momento era un archivo provisional, con contenido distinto (incluía `acceso123` como caso de control). Se reemplazó por el archivo oficial (mismo formato: 500 líneas, palabras comunes en inglés — password, 123456, qwerty, letmein, admin, welcome, dragon, monkey, football, baseball, iloveyou, trustno, sunshine, master, shadow, superman, batman, princess, login, starwars, whatever, freedom, ninja, mustang, access — cada una con 20 variantes).

Esto obligó a corregir en cadena:

- El caso de control pasó de `acceso123` a `access123` (sí está en el archivo oficial, en la posición 484 de 500).
- Se volvieron a correr `run_experiments.sh` y las pruebas manuales de diccionario contra las 5 instancias del equipo, confirmando que se mantiene 0/5 — la conclusión no cambió, solo los números específicos del diccionario.
- Se actualizaron `README.md`, la nota guardada para el informe, y esta misma entrada del registro (Entrada 13 tenía un ejemplo con la primera palabra del archivo viejo).

Se dejó constancia de que las 5 instancias del equipo (candidatos evaluados, tiempos de fuerza bruta) no cambian con este reemplazo — dependen del alfabeto/semilla, no del diccionario. Solo cambiaron las columnas relacionadas con el diccionario en `comparacion_fb_diccionario.csv`.

</details>

---

## Contreras — Testing y QA

Se usó como apoyo para entender conceptos de fuerza bruta, backtracking, poda y funciones hash; para interpretar errores y comportamientos inesperados de la CLI (incluyendo diferencias de consola en Windows); para organizar la estructura de los tests automatizados; y para ayudar a interpretar resultados que ya habían sido obtenidos ejecutando el programa real. El código del proyecto y los resultados experimentales fueron ejecutados y verificados por el equipo, no generados por la IA.

<details>
<summary>Reporte completo</summary>

## 1. Herramienta utilizada

**Herramienta:** ChatGPT (OpenAI)

**Periodo de uso:** agosto de 2026.

La herramienta se utilizó como apoyo durante el desarrollo, pruebas y documentación de la práctica. El código del proyecto y los resultados experimentales fueron ejecutados y verificados en el entorno del equipo.

## 2. Usos realizados

### 2.1 Consulta y explicación de conceptos

Se utilizó ChatGPT para solicitar explicaciones sobre conceptos relacionados con:

- Fuerza Bruta;
- Backtracking;
- poda;
- espacios de búsqueda;
- complejidad exponencial;
- funciones hash SHA-256;
- comparación entre exploración exhaustiva y exploración con poda.

Estas consultas tuvieron como objetivo mejorar la comprensión de conceptos utilizados en la práctica.

### 2.2 Análisis de errores y comportamiento inesperado

Se utilizó ChatGPT para interpretar errores observados durante la ejecución de comandos del proyecto, por ejemplo:

- excepciones producidas por entradas inválidas;
- comportamiento de la CLI;
- diferencias de codificación de caracteres en la consola de Windows;
- interpretación de resultados de los comandos de BT;
- identificación de posibles problemas en los scripts de pruebas.

Las modificaciones realizadas al repositorio fueron efectuadas y verificadas por los integrantes.

### 2.3 Diseño y revisión de casos de prueba

ChatGPT fue utilizado como apoyo para organizar casos de prueba y proponer una estructura de automatización externa para `tests/`.

Los tests fueron ejecutados por el equipo sobre el código del repositorio y sus resultados fueron comprobados directamente.

### 2.4 Análisis de resultados

Se utilizó ChatGPT para ayudar a interpretar resultados que previamente habían sido obtenidos mediante ejecuciones reales del programa.

Por ejemplo, se analizaron:

- número de candidatos;
- nodos visitados;
- nodos podados;
- soluciones encontradas;
- tiempos de ejecución;
- porcentaje de reducción de nodos;
- crecimiento observado al aumentar `n`.

No se utilizaron resultados generados por la IA como sustituto de las ejecuciones experimentales.

### 2.5 Apoyo en la documentación

ChatGPT fue utilizado como apoyo para:

- organizar la documentación QA;
- estructurar el README;
- organizar tablas de resultados;
- redactar explicaciones técnicas basadas en resultados reales;
- estructurar el reporte de contribuciones;
- preparar la sección de uso de IA.

## 3. Uso de la IA en los resultados experimentales

Los resultados reportados en la práctica fueron obtenidos ejecutando el programa en el equipo del proyecto.

Ejemplos:

```text
BT team, n=5
soluciones = 51,916,800
```

```text
BT relaxed, n=3
soluciones = 226,252
```

```text
BT team, n=5
reducción = 95.8857 %
```

```text
BT none, n=6
tiempo ≈ 23.13 minutos
```

Estos valores fueron observados en ejecuciones reales y posteriormente analizados/documentados.

## 4. Alcance y límites

La IA no fue utilizada para:

- generar y entregar sin comprensión el algoritmo de Fuerza Bruta;
- generar y entregar sin comprensión el algoritmo de Backtracking;
- fabricar resultados experimentales;
- alterar resultados obtenidos;
- inventar instancias o tiempos para sustituir las ejecuciones;
- presentar como propias conclusiones que los integrantes no puedan explicar.

El equipo conserva la responsabilidad sobre el código, las ejecuciones, los resultados y las conclusiones presentadas.

## 5. Declaración

El uso de IA se realizó como herramienta de apoyo para comprensión, diagnóstico, organización de pruebas y redacción técnica. Los integrantes revisaron y verificaron el contenido utilizado en el proyecto.
</details>

---

## Peña — Módulo BT

Uso básico: consultas puntuales de depuración (errores de compilación
y comportamiento inesperado del código) y preguntas conceptuales sobre
backtracking y poda. No se usó para diseñar el algoritmo ni para
generar resultados — la implementación de `src/bt_backtracking.hpp` y
la experimentación de BT son trabajo propio, ejecutado y verificado
por él.

---

## Nota sobre usos permitidos

El enunciado (Sección 14) permite consultar conceptos teóricos, pedir explicaciones de errores de compilación o comportamiento inesperado del código propio, y recibir retroalimentación sobre redacción. Prohíbe pedirle a una IA que genere el código fuente de los algoritmos, que calcule instancias o resultados que la IA no ejecutó, o presentar como propio un análisis que el equipo no pueda defender oralmente.

Vale aclarar con honestidad: en el caso de Acevedo, el uso fue más allá de consultas puntuales — la IA participó activamente en la limpieza y organización del código y la documentación del módulo FB, no solo en resolver dudas puntuales, aún así esta no genero codigo por si sola, solo apoyó el paso a paso hecho por el estudiante. Esa es justamente la razón por la que el registro existe con tanto detalle: para que cualquiera pueda revisar exactamente qué se hizo y por qué, y para que el equipo pueda defenderlo en la sustentación con la misma claridad con la que está documentado acá, sin el inclumplimiento de los usos permitidos de la ia.
