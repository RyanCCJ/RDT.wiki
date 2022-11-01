RDT use datasets in specific formats, which depend on what "type" of analysis is chosen.  

## Analysis Type
### RNAup
1. To analyze piRNA or miRNA sites defined with RNAup, upload a CLASH or iCLIP dataset in zip format to [CLASH Analyst website](https://cosbi7.ee.ncku.edu.tw/CLASHanalyst/input/). Choose default setting and click "Submit", you will get an output alignment file using CLAN algorithm. Important information such as "read count", "transcript name", "regulator name", "identified binding region", "RNAup defined binding site" are included.
2. Normalize read count by distribute it into the same pair refer to "regulator name", "transcript name", "RNAup defined position".
3. Reorganize the CSV file in the format as follows.

regulator0 | hybrid0 | read_count | rem_tran_target_pos | regulator_name | transcript_name | transcript_len | RNAup_score | RNAup_pos | norm_rc
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
regulator58 | hybrid2012294 | 1 | 1934-1962 | cel-miR-58a-3p | 2L52.1a.1 | 2004 | -5.50 | 1931-1952 | 0.333333
regulator80 | hybrid9729099 | 1 | 1365-1381 | cel-miR-72-5p | 2L52.1a.1 | 2004 | -8.13 | 1351-1374 | 0.333333
regulator37 | hybrid5043486 | 1 | 2815-2850 | cel-miR-48-5p | B0024.14a.1 | 2993 | -8.64 | 2821-2846 | 0.250000

- **regulator0:** regulator index
- **hybrid0:** hybrid read index
- **read_count:** hybrid read count
- **rem_tran_target_pos:** position on transcript
- **regulator_name:** name of regulator
- **transcript_name:** name of transcript
- **transcript_len:** length of transcript
- **RNAup_pos:** RNAup defined position
- **norm_rc:** normalized read count

### Target Score

### pirScan

### 22G