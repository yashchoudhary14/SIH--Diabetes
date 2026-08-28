# MATLAB / Simulink bridge

The executable telemedicine model lives in Python
(`src/drscreen/sim/telemedicine.py`) because the rest of the pipeline is
Python and one source of truth beats two. This directory holds the Simulink
realisation required by the problem statement, generated from that same
configuration.

## Files

| file | purpose |
|---|---|
| `dr_screening_params.m` | every parameter as a MATLAB struct, generated from `SimConfig` |
| `build_dr_screening_model.m` | builds the SimEvents block diagram programmatically |
| `validate_against_simpy.m` | runs the Simulink model and diffs its outputs against the SimPy JSON |

## Verification status -- read this before demoing

| component | status |
|---|---|
| `dr_screening_params.m` | **syntax-verified** under GNU Octave: parses, runs, returns the expected struct with correct derived values |
| `build_dr_screening_model.m` | **never executed.** Written against SimEvents documentation, not a running install |
| `validate_against_simpy.m` | **never executed.** Depends on the above |

SimEvents is proprietary and has no Octave equivalent, so nothing that touches
`add_block`/`set_param` can be tested without a licensed MATLAB + SimEvents.

**What this means in practice.** SimEvents block *library paths* are stable,
but block *dialog parameter names* drift between releases. `set_param` applies
its name/value pairs atomically, so one unrecognised name aborts the whole
call and leaves a half-built model. `build_dr_screening_model.m` therefore
applies every property individually, catches failures, and prints a fix-list:

```
PARAMETER NAMES THIS RELEASE REJECTED (3).
Open the block dialog, read the correct name off it, and update this script:
  dr_screening/CaptureServer : ServiceTimeDistribution = Lognormal  (...)
```

So the first run on a real MATLAB will very likely report a handful of names
to correct. That is expected, it is a five-minute fix, and the script will not
die in front of an audience.

## Getting MATLAB

MATLAB, Simulink and SimEvents are licensed commercial products. Three routes,
cheapest first:

1. **Smart India Hackathon** -- MathWorks sponsors SIH and provides
   complimentary licences to participating teams, usually covering Simulink
   and the toolboxes this problem statement names. Check your SIH team portal
   or ask your nodal centre; this is the intended route for this project.
2. **Campus-wide licence** -- most Indian engineering colleges have one. Sign
   in at mathworks.com with your college email and check "My Account" for an
   associated licence.
3. **MATLAB Online** (`matlab.mathworks.com`) -- runs in the browser, no
   install. Needs a licence that includes Online access; the SIH and campus
   licences generally do. Upload this folder and run
   `build_dr_screening_model` there.

A 30-day trial also exists but burns a limited window; prefer 1 or 2.

## Regenerating

```
python scripts/run_simulation.py --export-matlab matlab/
```

Any change to `SimConfig` flows into `dr_screening_params.m`, so the two
runtimes cannot silently drift apart.

## Two things the generated script does not build

`build_dr_screening_model.m` lays out the forward topology. Two elements need
an attribute counter and port-level wiring, and are left for the graphical
editor:

1. **The recapture feedback path** -- `QualityGate` port 2 routes back into
   `CameraQueue`, carrying an attempt-count attribute that a second switch
   uses to give up after `max_recaptures`. This loop is the single most
   important non-obvious behaviour in the model: tightening the quality gate
   costs camera throughput super-linearly, because rejected patients re-enter
   the queue they just left.

2. **The link-state Markov chain** -- a two-state chain (up/down) with mean
   sojourn times `net_uptime_mean_min` and `net_outage_mean_min` driving the
   `LinkAvailable` entity gate.

Both are implemented and exercised in the Python model.

## Which model should I trust?

The SimPy one, because it is the one under test: it runs in the test suite, it
is what the optimiser searches, and its outputs are what the validation report
quotes. The Simulink model exists so the work can be inspected and extended
inside MATLAB, and `validate_against_simpy.m` is what keeps the two honest
once you have a licence to run it.
