UAV Experiments for Fault Pattern Prognosis
==========================================

This package reproduces the experiments in Section VII and checks Example 6
in Section VI. It compares nine UAV maps under eight attack policies. RPA
considers all permitted attacks. RPSA considers only attacks that keep
every reported observation feasible for the plant.

Running the experiments
-----------------------

Use Python 3.10 or later. All scripts use the Python standard library.
Extract the package and open a terminal in the folder containing run.py.

To rebuild the maps, count reachable pairs, measure search times and
recompute the RPA and RPSA decisions, run

    python run.py --full

To reproduce the published tables using the archived counts and timings
while recomputing all decisions, run

    python run.py

On Windows, you can use py -3 in place of python or double-click run_all.cmd
for a full run. Keep Python assertions enabled for the consistency checks.

The message "All checks passed." confirms completion. Each run creates a
new folder under runs/ and prints its location. If a step fails, check the
logs/ folder inside that run.

Finding the results
-------------------

The published results are in 04_results/. Each new run uses the same
filenames. The reference data and Section VII text are in 03_reference/.

    table_I_scaling.csv       Table I. Nine map sizes under policy Pi0
    table_II_policy_M70.csv   Table II. Eight policies at 166 fixed sites
    all_72.csv                Pair counts and decisions for all 72 cases
    verification_72.csv       Observation histories and fixed-point results
    G80_comparison.csv        Pair counts and timings for Pi0 and Pi5
    permission_series.csv     Cumulative permissions across 11 map sizes
    example6/                 Verifier states, transitions and blocked moves

Checking the main results
-------------------------

RPA fails in all 72 cases. RPSA holds in 54. To see why location matters,
compare Pi4(12) and Pi4(13) in Table II. Both have 831 edit options and
680,718 reachable pairs. Moving permission to erase g from cell C12 to
cell C13 changes RPSA from Yes to No.

The pair search in 01_benchmark/ uses the original 41-transition core.
The code in 02_verification/ computes RPA and RPSA independently on the
revised 40-transition core. A fault requires f1 followed later by f2.

Reported times are medians of three runs after warm-up. They cover trimming,
successor preparation and pair search, excluding stealthiness checks.
Table I reports milliseconds. G80_comparison.csv reports seconds.
Fresh timings can vary with hardware and system load.
