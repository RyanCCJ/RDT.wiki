To analyze RNA-seq read distribution, we need to calculate read count or site density first.
Enter the command below for more detail.
```
python rdt-analyze.py -h
```
## options                                                                                                                                                     
-h, --help: show this help message and exit                                                                                                       
-v, --version: show program's version number and exit                                                                                                
-o, --output [OUTPUT]: output metadata in YAML format                                                                                                        
-m, --mode [{density,metagene,codon,fold_change}]: choose a tool to analyze dataset                                                                                                      
-t, --type [{target_score,RNAup,pirScan,22G}]: choose a type of the tool                                                                                                             
-D: compare two datasets                                                                                                                  
--data [DATA]: A comma-separated file in specific format.                                                                                           
--data2 [DATA2]: Another comma-separated file in specific format.                                                                                      
-l, --level [{read_count,site}]:choose read-count level or site level 

## example
```sh
# analyze a dataset and generate metadata
python rdt-analyze.py --mode metagene --type RNAup --data examples/data/data1.csv --level site --output metadata
```
This command will analyze "data1.csv" in "RNAup" format, and generate new CSV file with "site level" and a metadata YAML file to record all configuration.