# JAX-EMT

JAX-EMT is an electromagnetic transient (EMT) simulator for power systems.
The public release includes example cases, a small-signal analysis (SSA) study,
and PSCAD reference recordings for four benchmark cases.

## Download and run

Download the archive for your platform. Extract the entire archive and keep
the `.engine/`, `cases/`, and `PSCAD/` folders alongside the launch scripts.
The executable unpacks its bundled runtime on first use. [GitHub Releases](https://github.com/PIC-Lab/JAX-EMT-Public/releases)

**Windows x64** · Extract `JAX-EMT-windows-x64.zip`, then open PowerShell in
the extracted `JAX-EMT` folder.

```powershell
.\.engine\jax-emt-engine.exe --list
.\.engine\jax-emt-engine.exe --scenario ieee9_base --duration 15
```

**Linux x64** · Use `JAX-EMT-linux-x64.tar.gz` on a system with glibc 2.39
or newer, such as Ubuntu 24.04.

```bash
tar -xzf JAX-EMT-linux-x64.tar.gz
cd JAX-EMT
./.engine/jax-emt-engine --list
./.engine/jax-emt-engine --scenario ieee9_base --duration 15
```

Simulation recordings, summaries, and generated plots are saved under `results/`.

## Choose or edit a case

Pass the case ID shown by `--list` to `--scenario`. To edit a case, open its
folder under `cases/`. The `events.json` file defines disturbances such as
faults and generator trips for the bundled benchmark cases.

To launch a case from an editor, open `run_simulation.py`, set `SCENARIO`, and
run the script with Python 3. Use `DURATION_S = None` and `TIME_STEP_S = None`
to use the case's configured duration and time step.

## Compare against PSCAD

From the extracted folder, run the comparison script with Python 3. This
example runs the IEEE 9-bus case for 15 seconds and compares the new results
with the bundled PSCAD recording. Use `python3` in place of `python` if that
is the Python 3 command on your system.

```bash
python Compare_JAXEMT_PSCAD.py --comparison ieee9_base --simulate
```

The available case IDs are `ieee9_base`, `ieee39_base`,
`ieee39_3ibr_1dc_bus16`, and `wecc240`. Run the script without a case ID to
choose from a menu. Omit `--simulate` to compare the latest completed run
for the selected case. Relative RMSE reports and comparison plots appear under
`results/pscad_comparisons/`.

You can also run the same comparison directly using your platform's executable
with `--compare --comparison ieee9_base --simulate`.

## Run the small-signal analysis study

Run `python run_ssa.py` or pass `--ssa` to your platform's executable. The
bundled IEEE 39-bus case with three inverter-based resources and one data
center regenerates Figures 6–8, covering EMT verification, state participation,
and controller sensitivity. Figures and numerical results are saved under
`results/ssa/ieee39_3ibr_1dc/`.

