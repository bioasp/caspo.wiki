The goal of `caspo learn` is to provide the learning/inference of Boolean logic networks describing the early-response on a signaling network upon several combinatorial perturbations. Towards this end, there are 3 required arguments by this subcommand:
* prior knowledge network in SIF format ([example](https://github.com/bioasp/caspo/blob/master/caspo/data/Toy/pkn.sif))
* experimental dataset in MIDAS file ([example](https://github.com/bioasp/caspo/blob/master/caspo/data/Toy/dataset.csv))
* time-point to be used as the early-response

The PKN must given in the so-called [_simple interaction format_ (SIF)](http://wiki.cytoscape.org/Cytoscape_User_Manual/Network_Formats). Typically, lines in a SIF file specify a source node, an interaction type, and one or more target nodes. In our context, we restrict ourselves to SIF files where the interaction type is either `1` or `-1`, and there is only one target node. Hence, this way we can easily represent the interaction graph describing the PKN at hand. Note that the SIF file does not provide information about which nodes are stimuli, inhibitors or readouts. Currently, such information must be extracted from the dataset file which we describe next. The phospho-proteomics dataset must given in the so-called [_minimum information for data analysis in systems biology_ (MIDAS) format](http://www.cellnopt.org/doc/cnodocs/midas.html). In essence, a MIDAS file is a _comma-separated values_ (CSV) file with a simple naming convention in order to identify columns as: (1) experimental perturbations, (2) time points for data acquisition, or (3) phosphorylation activities describing the response of the system. Then, each row in the file describes an experimental condition together with the phosphorylation activities at a certain time-point. Finally, the third required argument is the characteristic time-point for the immediate-early response. Clearly, the given time point must be present in the MIDAS file or an exception is raised otherwise.

You can ask for help on `caspo learn` using:
```
$ caspo learn --help
usage: caspo learn [-h] [--clingo C] [--fit F] [--size S] [--factor D]
                   [--discretization T] [--length L]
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
  --length L          max length for conjunctions (hyperedges) (Default to 0;
                      unbounded)
```

Next, we show the execution of `caspo learn` for our toy example. In this case, we use `--fit 0.1 --size 5` in order to enumerate all (nearly) optimal Boolean logic models with a tolerance of 10% over the fitness and 5 over the size. The only output in this case is a CSV file, namely, `networks.csv` describing all logical networks found during enumeration with ASP. The first row or header of this file contains all possible (signed) directed hyperedges for the given PKN. It is worth recalling that, we interpret a (signed) directed hyperedge as the conjunction of its source (signed) nodes acting over the target node. Furthermore, we interpret several hyperedges with the same target node as the disjunction of the corresponding conjunctions of their sources nodes. For example, if the PKN contains edges `(a,c,1)` and `(b,c,-1)`, then the header will have columns `a=c`, `!b=c` and `a+!b=c`. Next, each row in the file describes a different logical network by specifying which hyperedges are present, and which ones are absent.

```
$ caspo learn pkn.sif dataset.csv 10 --fit 0.1 --size 5
Running caspo learn...

Wrote out/networks.csv
```