The goal of `caspo design` is to find optimal experimental designs to discriminate several logical behaviors.
In this case, there are two required arguments, namely, the representative logical networks for each input-output behavior and the phospho-proteomics dataset. The representative logical networks must be given in a CSV file. In particular, after the execution of the [caspo analyze](https://github.com/bioasp/caspo/wiki/caspo-analyze), the output file `behaviors.csv` can be used directly as an input here. The dataset in a MIDAS file is required only to extract the information about inputs, i.e., stimuli or inhibitors, and outputs, i.e., readouts (this may change in future versions).

You can ask for help on `caspo design` using:
```
$ caspo design --help
usage: caspo design [-h] [--clingo C] [--stimuli S] [--inhibitors I]
                    [--nexp E] [--list L] [--relax]
                    networks midas

positional arguments:
  networks        logical networks in CSV format
  midas           experimental dataset in MIDAS file

optional arguments:
  -h, --help      show this help message and exit
  --clingo C      clingo solver binary (Default to 'clingo')
  --stimuli S     maximum number of stimuli per experiment
  --inhibitors I  maximum number of inhibitors per experiment
  --nexp E        maximum number of experiments (Default to 10)
  --list L        list of possible experiments
  --relax         relax constraint about pairwise discrimination (Default to
                  False)
```

Next, we show the execution of `caspo design` for our toy example. In this case, we use `--stimuli 3 --inhibitors 2` in order to restrict the experimental design to experiments having at most, 3 stimuli and 2 inhibitors. The output in this case is only one CSV file, namely, `opt-design-0.csv` describing all experimental conditions in the optimal experimental design found. Columns represent either stimuli, inhibitors or readouts, and rows or lines specify whether the corresponding species is clamped (1) or not (0) in that experimental condition and the number of pairwise differences on each readout. Also, there is an additional column named _pairs_, providing the number of discriminated pairs of behaviors.

```
$ caspo design out/behaviors.csv dataset.csv --stimuli 3 --inhibitors 2
Running caspo design...

Wrote out/opt-design-0.csv
```