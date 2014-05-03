The goal of `caspo control` is the enumeration of all inclusion minimal intervention strategies. In this case there are two required arguments, namely, the family logical networks and the intervention scenarios. The family of logical networks must be given in a CSV file, e.g. the output file `networks.csv` from [caspo learn](https://github.com/bioasp/caspo/wiki/caspo-learn). The intervention scenarios must also be given in a CSV file. As with the MIDAS file, we adopt a simple naming convention in order to identify columns as side constraints or goals ([example](https://github.com/bioasp/caspo/blob/master/caspo/data/Toy/scenarios.csv)). Then, each rows specify whether the corresponding species is clamped positively (1), negatively (-1), or not clamped (0) in that intervention scenario. 

You can ask for help on `caspo control` using:
```
$ caspo control --help
usage: caspo control [-h] [--size M] [--allow-constraints] 
                     [--allow-goals] [--gringo G] [--clasp C]
                     networks scenarios

positional arguments:
  networks             logical networks in CSV format
  scenarios            intervention scenarios in CSV format

optional arguments:
  -h, --help           show this help message and exit
  --size M             maximum size for interventions strategies 
                       (Default to 0 (no limit))
  --allow-constraints  allow intervention over side constraints 
                       (Default to False)
  --allow-goals        allow intervention over goals (Default to False)
  --gringo G           gringo grounder binary (Default to 'gringo')
  --clasp C            clasp solver binary (Default to 'clasp')
```
Next, we show the execution of `caspo control` for our toy example. The only output in this case is a CSV file, namely, `strategies.csv` describing all inclusion-minimal intervention strategies found. Recall that each intervention strategy guarantees that all scenarios are satisfied in every logical network. The format of this output file is very simple. Columns represent all variables in the logical networks and rows specify whether the corresponding species is clamped positively (1), negatively (-1), or not clamped (0) in that intervention strategy.

```
$ caspo control out/networks.csv scenarios.csv
Running caspo control...

Wrote out/strategies.csv
```
