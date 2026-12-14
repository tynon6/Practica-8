**[English version ↓](#english-version)**

# Práctica 8

## Datos generales

- **Unidad de Aprendizaje:** Teoría de la Computación
- **Carrera:** Ingeniería en Sistemas Computacionales
- **Profesor:** Gabriel Hurtado Aviles
- **Fecha de entrega:** la indicada en Classroom

## Nombres de los integrantes del equipo

- Iker Gael Cruz Vargas
- Maria Fernanda Santos Fuentes
- Perla Santos Martinez
-

---

## Contenido de la práctica

**Uso de la herramienta JFLAP para implementar máquinas de Turing y reconocer lenguajes recursivamente
enumerables, y extensión del software interactivo para implementar máquinas de Turing.**

| Ejercicio | Documento | Archivos |
|---|---|---|
| 1a. Máquinas de una cinta (Lista 7, 393 a 406) | [docs/practica8/01-maquinas-una-cinta.md](docs/practica8/01-maquinas-una-cinta.md) | [`automatas/practica8/`](automatas/practica8/) (`.jff` y definiciones `.txt`) · [`casos/practica8/`](casos/practica8/) |
| 1b. Máquinas multicinta (Lista 7, 407 y 408) | [docs/practica8/02-maquinas-multicinta.md](docs/practica8/02-maquinas-multicinta.md) | `lista7-407.jff`, `lista7-408.jff` |
| 2. Simulación de máquinas de Turing en el software | [docs/practica8/03-software.md](docs/practica8/03-software.md) | `src/turing.py`, `src/simulacion_turing.py`, `src/app.py` |
| Puntaje adicional: máquina de Turing universal | [docs/practica8/04-maquina-universal.md](docs/practica8/04-maquina-universal.md) | `src/universal.py` |
| Conclusiones y referencias (APA) | [docs/practica8/05-conclusiones-y-referencias.md](docs/practica8/05-conclusiones-y-referencias.md) | |

### Índice de evidencias

| Evidencia | Ubicación |
|---|---|
| Idea, tupla, tabla δ (una fila por estado y una columna por símbolo), pruebas, descripciones instantáneas y detención de cada máquina | [Ejercicio 1a](docs/practica8/01-maquinas-una-cinta.md) · [Ejercicio 1b](docs/practica8/02-maquinas-multicinta.md) |
| Máquinas en `.jff` | [`automatas/practica8/`](automatas/practica8/) |
| Listas de entradas con el resultado esperado en JFLAP | [`casos/practica8/`](casos/practica8/) |
| Capturas de JFLAP | [`evidencias/practica8/jflap/`](evidencias/practica8/jflap/) |
| Capturas del simulador: tabla δ, paso a paso, acepta, rechaza, función, inconcluso, importación de `.jff`, validación, dos cintas y MTU | [`evidencias/practica8/`](evidencias/practica8/) · descritas en el [Ejercicio 2](docs/practica8/03-software.md#capturas-del-software-en-funcionamiento) |
| Resultados de las pruebas | [Pruebas del Ejercicio 2](docs/practica8/03-software.md#24-pruebas-automatizadas) y pestaña **Actions** |

Herramienta de apoyo: [`scripts/maquinas_turing.py`](scripts/maquinas_turing.py) genera los `.jff`,
las listas de casos y el reporte en Markdown de cada máquina.

Prácticas anteriores: [docs/practica7/](docs/practica7/) · [docs/practica6/](docs/practica6/) ·
[docs/practica5/](docs/practica5/) · [docs/practica4/](docs/practica4/).

---

## Cómo usar el software

### Requisitos

- Python 3.11, 3.12 o 3.13, **o** Docker Desktop.
- Git, o descargar el repositorio desde **Code → Download ZIP**.

### Opción 1. En tu computadora

Windows (PowerShell), desde la carpeta del repositorio:

```powershell
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src\app.py
```

Linux o macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src/app.py
```

`flet[all]` agrega el componente de escritorio y abre la aplicación en una ventana. Para abrirla en el
navegador, en PowerShell ejecuta `$env:FLET_FORCE_WEB_SERVER="true"` (en Linux:
`export FLET_FORCE_WEB_SERVER=true`) antes de `python src/app.py` y abre <http://localhost:8550>.

### Opción 2. Con Docker

Desde la carpeta `entorno/`:

```bash
docker compose build
docker compose up py312
```

Abre <http://localhost:8550>. Los detalles, los requisitos y la solución de problemas están en
[DOCKER.md](DOCKER.md).

### Opción 3. Desde GitHub, sin instalar nada

En la página del repositorio: **Code → Codespaces → Create codespace on main**. Al terminar de preparar
el entorno, ejecuta `python src/app.py` en la terminal y abre el puerto 8550 cuando aparezca el aviso.

### Cargar autómatas

El software no abre un diálogo para elegir archivos de tu computadora, porque también funciona en el
navegador y en contenedores. Para usar un archivo tuyo, cópialo a `automatas/` y pulsa **↻** junto a
la lista de archivos de la sección. Las secciones de autómatas finitos solo muestran autómatas
finitos, las secciones **Pila** y **Equivalencia** muestran autómatas de pila (`.jff` de tipo *pda* o `.json` de pila), **Equivalencia** también muestra gramáticas (`.txt` de `gramaticas/` o `.jff` de tipo *grammar*), y
**Turing** muestra máquinas de Turing (definiciones `.txt` y `.jff` de tipo *turing*).

Todo lo que exporta el software se guarda en `salidas/`.


### Funciones nuevas: sección Turing

1. En la barra lateral, abre **Turing**. Se carga la máquina del reactivo 393 como ejemplo.
2. Para usar otra, elígela en la lista (definiciones `.txt` o `.jff` de JFLAP) y pulsa **Cargar**, o
   abre **Definir o editar la máquina** y escribe los estados, Σ, Γ, el blanco, el estado inicial, los
   de aceptación y una transición por renglón con el formato `q0, a > q1, X, R`. Luego pulsa
   **Aplicar definición**: si un símbolo no está en Γ, si el blanco está en Σ o si hay dos
   transiciones para el mismo estado y símbolo, el software lo indica. **Guardar .txt y .jff** lo
   guarda en `salidas/turing/`.
3. Escribe una entrada, ajusta el **límite de pasos** y pulsa **Iniciar**. Avanza o retrocede con
   **◀ ▶**, salta con **|◀ ▶|** o pulsa **Ejecutar de corrido**. En cada paso se muestran el estado, la
   operación (símbolo escrito y movimiento), la cinta con la cabeza resaltada, el estado y la
   transición en el diagrama, y las descripciones instantáneas. Si se alcanza el límite, el resultado
   es *inconcluso*.
4. En **Procesar varias entradas**, escribe las entradas separadas por comas y pulsa **Procesar**: cada
   una da *acepta*, *rechaza* o *inconcluso*, con el número de pasos y la cinta final. **Guardar
   reporte** lo escribe en `salidas/turing/`.
5. En **Máquina de Turing universal**, **Codificar la máquina con la entrada** muestra el código
   binario M111w y **Ejecutar en la MTU** lo ejecuta solo a partir del código.

Las secciones **Equivalencia** (Práctica 7), **Pila** (Práctica 6) y **Visualizar** (Práctica 5) siguen
disponibles.

### Ejecutar las pruebas

```bash
pytest -q
```

En Docker: `docker compose run --rm py311 pytest -q` (y `py312`, `py313`). En GitHub, la pestaña
**Actions** las ejecuta con Python 3.11, 3.12 y 3.13 en cada *push*.

Las pruebas comparan cada máquina con las listas de `casos/practica8/`, que tienen el resultado y la
cinta final esperados en JFLAP. Para ver el reporte de una máquina o volver a generar los `.jff`:

```bash
python scripts/maquinas_turing.py lista7-393
python scripts/maquinas_turing.py --archivos
```

---

## Estructura del repositorio

```
.
├── README.md  DOCKER.md  requirements.txt  pytest.ini  main.py  pyproject.toml
├── .github/workflows/pruebas.yml     pruebas en Python 3.11, 3.12 y 3.13
├── entorno/                          Dockerfile y compose.yml
├── src/
│   ├── lenguajes.py  automata.py  formatos.py  conversiones.py  expresiones.py  ...
│   ├── automata_pila.py  simulacion_pila.py  gramatica_libre.py  conversion_pila.py  comparacion.py
│   ├── turing.py                     maquina de Turing y archivos .txt/.jff (sin Flet)
│   ├── simulacion_turing.py          cinta, pasos, descripciones instantaneas y reporte (sin Flet)
│   ├── universal.py                  codificacion binaria y maquina universal (sin Flet)
│   ├── disposicion.py  dibujo.py     posiciones y dibujo en el lienzo
│   └── app.py                        interfaz
├── tests/                            pruebas con pytest
├── automatas/practica8/              maquinas de la Lista 7 (.jff y definiciones .txt)
├── casos/practica8/                  entradas con el resultado de JFLAP
├── scripts/                          maquinas_turing.py, equivalencia.py, pila.py, ...
├── docs/practica8/                   reporte de la Practica 8
└── evidencias/practica8/             capturas del software y de JFLAP
```

---

<a id="english-version"></a>

# English version

# Lab 8

## General information

- **Course:** Theory of Computation
- **Degree program:** Computer Systems Engineering
- **Professor:** Gabriel Hurtado Aviles
- **Due date:** as posted in Classroom

## Team members

- Iker Gael Cruz Vargas
- Maria Fernanda Santos Fuentes
- Perla Santos Martinez
-

---

## Lab contents

**Using JFLAP to implement Turing machines that recognize recursively enumerable languages, and
extending the interactive software to implement Turing machines.**

| Exercise | Document | Files |
|---|---|---|
| 1a. Single-tape machines (List 7, 393 to 406) | [docs/practica8/01-maquinas-una-cinta.md](docs/practica8/01-maquinas-una-cinta.md) | [`automatas/practica8/`](automatas/practica8/) (`.jff` and `.txt` definitions) · [`casos/practica8/`](casos/practica8/) |
| 1b. Multitape machines (List 7, 407 and 408) | [docs/practica8/02-maquinas-multicinta.md](docs/practica8/02-maquinas-multicinta.md) | `lista7-407.jff`, `lista7-408.jff` |
| 2. Turing machine simulation in the software | [docs/practica8/03-software.md](docs/practica8/03-software.md) | `src/turing.py`, `src/simulacion_turing.py`, `src/app.py` |
| Extra credit: universal Turing machine | [docs/practica8/04-maquina-universal.md](docs/practica8/04-maquina-universal.md) | `src/universal.py` |
| Conclusions and references (APA) | [docs/practica8/05-conclusiones-y-referencias.md](docs/practica8/05-conclusiones-y-referencias.md) | |

### Evidence index

| Evidence | Location |
|---|---|
| Idea, tuple, δ table (one row per state and one column per tape symbol), tests, instantaneous descriptions and halting for each machine | [Exercise 1a](docs/practica8/01-maquinas-una-cinta.md) · [Exercise 1b](docs/practica8/02-maquinas-multicinta.md) |
| Machines in `.jff` | [`automatas/practica8/`](automatas/practica8/) |
| Input lists with the result expected in JFLAP | [`casos/practica8/`](casos/practica8/) |
| JFLAP screenshots | [`evidencias/practica8/jflap/`](evidencias/practica8/jflap/) |
| Simulator screenshots: δ table, step by step, accept, reject, function, inconclusive, `.jff` import, validation, two tapes and UTM | [`evidencias/practica8/`](evidencias/practica8/) · described in [Exercise 2](docs/practica8/03-software.md#capturas-del-software-en-funcionamiento) |
| Test results | [Exercise 2 tests](docs/practica8/03-software.md#24-pruebas-automatizadas) and the **Actions** tab |

Supporting tool: [`scripts/maquinas_turing.py`](scripts/maquinas_turing.py) writes the `.jff` files,
the case lists and a Markdown report for each machine.

Previous labs: [docs/practica7/](docs/practica7/) · [docs/practica6/](docs/practica6/) ·
[docs/practica5/](docs/practica5/) · [docs/practica4/](docs/practica4/).

The lab documents are written in Spanish.

---

## How to use the software

### Requirements

- Python 3.11, 3.12 or 3.13, **or** Docker Desktop.
- Git, or download the repository with **Code → Download ZIP**.

### Option 1. On your computer

Windows (PowerShell), from the repository folder:

```powershell
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src\app.py
```

Linux or macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src/app.py
```

`flet[all]` adds the desktop component and opens the app in a window. To open it in the browser instead,
run `$env:FLET_FORCE_WEB_SERVER="true"` in PowerShell (Linux: `export FLET_FORCE_WEB_SERVER=true`)
before `python src/app.py`, then open <http://localhost:8550>.

### Option 2. With Docker

From the `entorno/` folder:

```bash
docker compose build
docker compose up py312
```

Open <http://localhost:8550>. Details, requirements and troubleshooting are in [DOCKER.md](DOCKER.md).

### Option 3. From GitHub, with nothing to install

On the repository page: **Code → Codespaces → Create codespace on main**. When the environment is ready,
run `python src/app.py` in the terminal and open port 8550 when prompted.

### Loading automata

The software does not open a file picker for your computer, because it also runs in the browser and in
containers. To use your own file, copy it into `automatas/` and press **↻** next to the section's file
list. The finite automata sections only list finite automata, the **Pila** and **Equivalencia** sections list
pushdown automata (`.jff` files of type *pda* or pushdown `.json` files), **Equivalencia** also lists grammars
(`.txt` files in `gramaticas/` or `.jff` files of type *grammar*), and **Turing** lists Turing machines
(`.txt` definitions and `.jff` files of type *turing*).

Everything the software exports is saved in `salidas/`.



### New features: the Turing section

1. In the side bar, open **Turing**. The machine from problem 393 is loaded as an example.
2. To use another one, pick it from the list (`.txt` definitions or JFLAP `.jff` files) and press
   **Cargar**, or open **Definir o editar la maquina** and enter the states, Σ, Γ, the blank, the
   initial state, the accepting states and one transition per line in the format `q0, a > q1, X, R`.
   Then press **Aplicar definicion**: the software reports any symbol outside Γ, a blank inside Σ, or
   two transitions for the same state and symbol. **Guardar .txt y .jff** saves it in `salidas/turing/`.
3. Type an input, set the **step limit** and press **Iniciar**. Step forward or back with **◀ ▶**, jump
   with **|◀ ▶|**, or press **Ejecutar de corrido** to run continuously. Each step shows the state, the
   operation (symbol written and move), the tape with the head highlighted, the state and transition
   on the diagram, and the instantaneous descriptions. If the limit is reached, the result is
   *inconcluso* (inconclusive).
4. In **Procesar varias entradas**, type the inputs separated by commas and press **Procesar**: each
   one gets *acepta* (accept), *rechaza* (reject) or *inconcluso*, with its step count and final tape.
   **Guardar reporte** saves the report in `salidas/turing/`.
5. In **Maquina de Turing universal**, **Codificar la maquina con la entrada** shows the binary code
   M111w and **Ejecutar en la MTU** runs it from the code alone.

The **Equivalencia** (Lab 7), **Pila** (Lab 6) and **Visualizar** (Lab 5) sections are still available.

### Running the tests

```bash
pytest -q
```

With Docker: `docker compose run --rm py311 pytest -q` (and `py312`, `py313`). On GitHub, the
**Actions** tab runs them with Python 3.11, 3.12 and 3.13 on every push.

The tests compare every machine with the lists in `casos/practica8/`, which hold the result and final
tape expected in JFLAP. To see the report for one machine or rewrite the `.jff` files:

```bash
python scripts/maquinas_turing.py lista7-393
python scripts/maquinas_turing.py --archivos
```

---

## Repository layout

```
.
├── README.md  DOCKER.md  requirements.txt  pytest.ini  main.py  pyproject.toml
├── .github/workflows/pruebas.yml     tests on Python 3.11, 3.12 and 3.13
├── entorno/                          Dockerfile and compose.yml
├── src/
│   ├── lenguajes.py  automata.py  formatos.py  conversiones.py  expresiones.py  ...
│   ├── automata_pila.py  simulacion_pila.py  gramatica_libre.py  conversion_pila.py  comparacion.py
│   ├── turing.py                     Turing machine and .txt/.jff files (no Flet)
│   ├── simulacion_turing.py          tape, steps, instantaneous descriptions and report (no Flet)
│   ├── universal.py                  binary encoding and universal machine (no Flet)
│   ├── disposicion.py  dibujo.py     layout and canvas drawing
│   └── app.py                        user interface
├── tests/                            pytest tests
├── automatas/practica8/              List 7 machines (.jff and .txt definitions)
├── casos/practica8/                  inputs with JFLAP's results
├── scripts/                          maquinas_turing.py, equivalencia.py, pila.py, ...
├── docs/practica8/                   Lab 8 report
└── evidencias/practica8/             software and JFLAP screenshots
```
