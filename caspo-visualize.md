The goal of `caspo visualize` is to provide relatively simple visualization for the outcome from other subcommands in **caspo**. More precisely, it is possible to visualize a prior knowledge network in a SIF file with the corresponding experimental setup given in a MIDAS file. Also, visualization of logical networks as (signed) directed hypergraphs is provided for either a random sample or all networks in given CSV file. Moreover, the union (overlapping) of all logical networks is also provided. Finally, intervention strategies given in a CSV file can be visualized as well. In all cases, we choose to use DOT files as output format. Such a format is a quite widespread way of describing graph structures. Importantly, various programs can process a DOT file and render it in graphical form using several file formats, e.g., PDF, PNG, SVG and PS among others. Notably, most of such programs are included in the [Graphviz](http://graphviz.org/) package which is freely available.

```
$ caspo visualize --help
usage: caspo visualize [-h] [--pkn P] [--midas M] [--networks N]
                       [--sample R] [--union] [--strategies S]

optional arguments:
  -h, --help      show this help message and exit
  --pkn P         prior knowledge network in SIF format
  --midas M       experimental dataset in MIDAS file
  --networks N    logical networks in CSV format
  --sample R      visualize a sample of R logical networks 
                  (Default to all)
  --union         visualize the union of logical networks 
                  (Default to False)
  --strategies S  intervention stratgies in CSV format
```
Next, we show the execution of `caspo visualize` for our toy example. Let us briefly describe the output files from this subcommand.

* `pkn.dot`: PKN with the corresponding experimental setup
* `network-i.dot`: every logical network _i_ as a (signed) directed hypergraph.
* `networks-union.dot`: union (overlapping) of all logical networks.
* `strategies.dot`: all intervention strategies.

```
$ caspo visualize --pkn pkn.sif --midas dataset.csv \
                  --networks out/networks.csv --union \
                  --strategies out/strategies.csv 

Wrote out/pkn.dot
Wrote out/network-1.dot to out/network-5.dot
Wrote out/networks-union.dot
Wrote out/strategies.dot
```
