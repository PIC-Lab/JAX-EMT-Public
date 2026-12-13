# JAX-EMT

JAX-EMT is an electromagnetic transient (EMT) simulator for power systems.
The public release includes example cases, a small-signal analysis (SSA) study,
and PSCAD reference recordings for four benchmark cases.

## Download and extract

Download the archive for your platform. Extract the entire archive and keep
the `.engine/`, `cases/`, and `PSCAD/` folders alongside the launch scripts.
Both ways of running JAX-EMT use the same bundled engine, which unpacks its
runtime on first use. [GitHub Releases](https://github.com/PIC-Lab/JAX-EMT-Public/releases)

**Windows x64** · Extract `JAX-EMT-windows-x64.zip` and open PowerShell in the
extracted `JAX-EMT` folder.

**Linux x64** · Use `JAX-EMT-linux-x64.tar.gz` on a system with glibc 2.39 or
newer, such as Ubuntu 24.04.

```bash
tar -xzf JAX-EMT-linux-x64.tar.gz
cd JAX-EMT
```

## Option 1. Run the Python scripts

Use this option to launch from an editor or set defaults in the scripts.
It requires Python 3 to start the scripts. Use `python3` in place of `python`
if that is the Python 3 command on your system.

```bash
python run_simulation.py --list
python run_simulation.py --scenario ieee9_base --duration 15
python Compare_JAXEMT_PSCAD.py --comparison ieee9_base --simulate
python run_ssa.py
```

For editor use, open `run_simulation.py` and set `SCENARIO` at the top of the
file. Set `DURATION_S = None` and `TIME_STEP_S = None` to use the case's
configured duration and time step. Run `Compare_JAXEMT_PSCAD.py` without
arguments to select a benchmark from the menu.

## Option 2. Run the bundled engine directly

Use this option to run from a terminal using the Python runtime included in
the archive.

**Windows PowerShell**

```powershell
.\.engine\jax-emt-engine.exe --list
.\.engine\jax-emt-engine.exe --scenario ieee9_base --duration 15
.\.engine\jax-emt-engine.exe --compare --comparison ieee9_base --simulate
.\.engine\jax-emt-engine.exe --ssa
```

**Linux terminal**

```bash
./.engine/jax-emt-engine --list
./.engine/jax-emt-engine --scenario ieee9_base --duration 15
./.engine/jax-emt-engine --compare --comparison ieee9_base --simulate
./.engine/jax-emt-engine --ssa
```

Simulation recordings, summaries, and generated plots are saved under `results/`.

## Choose or edit a case

Pass the case ID shown by `--list` to `--scenario`. To edit a case, open its
folder under `cases/`. The `events.json` file defines disturbances such as
faults and generator trips for the bundled benchmark cases.

## Compare against PSCAD

The `--simulate` flag runs the selected case for 15 seconds before comparing
it with the bundled PSCAD recording. Omit it to compare the latest completed
run. The comparison case IDs are `ieee9_base`, `ieee39_base`,
`ieee39_3ibr_1dc_bus16`, and `wecc240`. Relative RMSE reports and comparison
plots appear under `results/pscad_comparisons/`.

## Run the small-signal analysis study

The bundled IEEE 39-bus SSA study with three inverter-based resources and one
data center regenerates Figures 6–8, covering EMT verification, state
participation, and controller sensitivity. Figures and numerical results are
saved under `results/ssa/ieee39_3ibr_1dc/`.
