# GET-PHAAST

**`Linux` | `Python 3.13+`**

An acronym for
GETMM's (Group's name) Phaast Heuristic Algorithm for Atomic Structure Tuning,
is a software developed with the intention of providing a readable and modular
library to execute a set of heuristic algorithms for global-minima search

- [Instalation](#instalation)
- [Running](#running)
- [Paper](#paper)
- [Manual](manual.pdf)

## Instalation

### Creating a Python virtual environment

Install a python environment manager or create a virtual environment with
python's built-in *venv* module.
Pyenv is recommended for its simplicity, instalation and usage instructions are
available in its [Repo](https://github.com/pyenv/pyenv).

Python version 3.13 and above are needed and it is **HIGHLY** recommended that a
free-threaded python version is used (Example: 3.13.11t in Pyenv), or else the
structure comparison procedure total time will be higher than geometry
optimization.


### Dependencies

GET-PHAAST only needs cython as mandatory dependency so, for the headless usage
of phaast, it can be installed in your virtual environment with:

```
pip install cython
```

If the GUI is needed, then a full dependency command is installed as:

```
pip install cython pyopengl pyopengl-accelerate pyopengltk
```

[xTB](https://github.com/grimme-lab/xtb) is needed in your `$PATH` for basic
searches with the built-in genetic algorithm

Searches using the optional DFT package will also require inserting
[Orca](https://www.faccts.de/orca/) in your `$PATH`

### Installing GET-PHAAST

Then the framework is simply installed using pip in the repository, for example:
```
pip install .
```

If your workdir is the repository directory.

> A PyPI library with pre-compiled binaries will be added a little after the
repository is made public.

## Running

### Python interface
Examples are present in the `examples` directory to show how the library can be
used.

### Command-line interface (CLI)

The command-line allows a user to run GET-PHAAST's genetic algorithm with just
one obligatory flags (e.g. `phaast C6H6`).
Additional optional flags are present in the [Manual](manual.pdf)

### Graphical user interface (GUI)

The GET-PHAAST's GUI, a tool to manage structures as well as genetic algorithm
results, can be accessed through the `phaast-gui` command. 
Once opened, the user can open files through the `Files` selector on the upper
right menu and select `Open Genetic Algorithm` to open a GET-PHAAST output json
file.

![Figure 1](assets/gui_options.png)

Inside the genetic algorithm visualizer the user can select which generation
(red box) and individual (green box) it wants to visualize, as well as the
ancestor or children from where the individual came (orange box), additionally
the individuals that were born after the selected one can be seen through a
descendant selector (yellow box).

![Figure 2](assets/gui_genetic_boxes.png)

Clicking on the `E` icon (purple box) in the genetic visualizer takes the user
to the energy history window, where the evolution of the minimum energies can be
seen across generations.

![Figure 3](assets/gui_energies.png)

## Paper

All benchmarks executed in the paper can be reproduced with the commands below

- Benzene dication: ```phaast -pop 500 --charge 2 C6H6```
- Phosphorine dication: ```phaast -pop 500 --charge 2 C5H5P1```
- Chlorobenzene dication: ```phaast -pop 500 --charge 2 --xtb-gfn 1 C6H5Cl1```
- Naphthalene dication: ```phaast -pop 500 --charge 2 C10H8```
- Phenanthridine dication: ```phaast -pop 500 --charge 2 C13H9N1```
