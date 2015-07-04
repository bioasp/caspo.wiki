The main goal of `caspo analyze` is the identification of logical input-output behaviors. But as we show below, this subcommand implements various additional features as well. In this case, there are no required arguments but instead, **caspo** performs all available computations for the given inputs. In particular, in order to identify logical input-output behaviors among a family Boolean logic models we need to provide two inputs. Of course, the family of logical networks (as the output of [caspo learn](https://github.com/bioasp/caspo/wiki/caspo-learn)) is required. But also, we need to provide the dataset and time point used during learning. There are two reasons for this. First, as with the SIF file for the PKN, the information about inputs, i.e., stimuli or inhibitors, and outputs, i.e., readouts, is not given in the networks file. Thus, we use the MIDAS file to extract such information (this may change in future versions). Second, some of the additional computations use the experimental observations in the dataset, e.g., computing MSEs for every logical network.

You can ask for help on `caspo analyze` using:
```
$ caspo analyze --help
usage: caspo analyze [-h] [--clingo C] [--networks N] [--midas M T]
                     [--strategies S] [--networks-stats]

optional arguments:
  -h, --help        show this help message and exit
  --clingo C        clingo solver binary (Default to 'clingo')
  --networks N      logical networks in CSV format
  --midas M T       experimental dataset in MIDAS file and time-point
  --strategies S    intervention stratgies in CSV format
  --networks-stats  compute mutually inclusive/exclusive modules and MSE for
                    each logical network (Default to False)
```

Next, we show the execution of the `caspo analyze` for our toy example. Let us briefly describe the output files from this subcommand.

* `networks-stats.csv`: frequency of each logical interaction and mutually exclusive/inclusive pairs.
* `networks-mse-len.csv`: two additional columns to the input file `networks.csv` with the corresponding MSE and size for each network.
* `behaviors.csv`: exactly one representative logical network for each behavior found.
* `behaviors-mse-len.csv`: two additional columns to the file `behaviors.csv` with the corresponding MSE and number of Boolean logic models for each input-output behavior.
* `variances.csv`: the variance for each output prediction over all behaviors.
* `core.csv`: experimental conditions for which all behaviors agree on the given response.
* `strategies-stats.csv`: frequency of each logical intervention and mutually exclusive/inclusive pairs.
* `summary.txt`: a summary as printed in the terminal.

```
$ caspo analyze --networks out/networks.csv --midas dataset.csv 10 --networks-stats
Running caspo analyze...

Wrote out/networks-stats.csv
Wrote out/networks-mse-len.csv

Searching input-output behaviors... \
                3 behaviors have been found over 5 logical networks.

Wrote out/behaviors.csv
Wrote out/behaviors-mse-len.csv
Wrote out/variances.csv
Wrote out/core.csv
Wrote out/strategies-stats.csv
Wrote out/summary.txt

caspo analytics summary
=======================
Total Boolean logic networks: 5
Total I/O Boolean logic behaviors: 3
Weighted MSE: 0.1100
Core predictions: 87.50%
Total intervention strategies: 3
```