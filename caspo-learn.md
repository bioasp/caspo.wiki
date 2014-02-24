# About the learn subcommand

The goal of `caspo learn` is to provide the learning/inference of Boolean logic networks describing the early-response on a signaling network upon several combinatorial perturbations. Towards this end, there are 3 required arguments by this subcommand:
* prior knowledge network in SIF format
* experimental dataset in MIDAS file
* time-point to be used as the early-response

You can ask for help on `caspo learn` using:
```
$ caspo learn --help
usage: caspo learn [-h] [--clingo C] [--fit F] [--size S] [--factor D]
                   [--discretization T]
                   pkn midas time

positional arguments:
  pkn                 prior knowledge network in SIF format
  midas               experimental dataset in MIDAS file
  time                time-point to be used in MIDAS

optional arguments:
  -h, --help          show this help message and exit
  --clingo C          clingo solver binary (Default to 'clingo')
  --fit F             tolerance over fitness (Default to 0)
  --size S            tolerance over size (Default to 0)
  --factor D          discretization over [0,D] (Default to 100)
  --discretization T  discretization function: round, floor, ceil (Default to
                      round)
```