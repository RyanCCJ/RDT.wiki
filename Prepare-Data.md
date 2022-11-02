# Prepare Dataset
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
1. To analyze piRNA site defined with targeting score, upload a CLASH or iCLIP dataset in zip format to [CLASH Analyst website](https://cosbi7.ee.ncku.edu.tw/CLASHanalyst/input/). Choose default setting and click "Submit", you will get an output alignment file using CLAN algorithm.
2. Append "targeting score" and "targeting score defined position" on dataset. Normalize read count by distribute it into the same pair refer to "regulator name", "transcript name", "targeting score defined position".
3. Reorganize the CSV file in the format as follows.

transcript0 | regulator0 | hybrid0 | read_count | rem_tran_target_pos | regulator_name | transcript_name | transcript_len | RNAup_score | RNAup_pos | target_score_pos | targeting_score | norm_rc
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
transcript1 | regulator10001 | hybrid5189658 | 1 | 1502-1528 | 21ur-2244 | 2L52.1a.1 | 2004 | -12.59 | 1508-1528 | 1508-1528 | -4.5 | 0.333333
transcript1 | regulator10038 | hybrid4679784 | 5 | 761-782 | 21ur-7753 | 2L52.1a.1 | 2004 | -2.10 | 759-779 | 767-787 | -10.0 | 1.666667
transcript1 | regulator10165 | hybrid4966637 | 3 | 1146-1163 | 21ur-5585 | 2L52.1a.1 | 2004 | -7.59 | 1147-1167 | 1163-1183 | -22.0 | 1.000000

- **target_score_pos**: `piRNA targeting score = 10 - 7*(#non-GU mismatches in seed) - 1.5*(#GU mismatches in seed) - 2*(#non-GU mismatches in non-seed) - 1.5*(#GU mismatches in non-seed)`
- **targeting_score**: targeting score defined position

### pirScan
1. To analyze pirScan predicted piRNA binding sites, upload a dataset to [pirScan website](http://cosbi4.ee.ncku.edu.tw/pirScan/). Choose default setting and click "Submit".
2. Append RNAup score and normalize read count by distribute it into the same pair refer to "regulator name", "transcript name".
3. Reorganize the CSV file in the format as follows.

regulator_name | rem_tran_target_pos | score | transcript_name | norm_rc | remain_len | RNAup_score
-- | -- | -- | -- | -- | -- | --
(type2) 21ur-1243 | 1176-1196 | 5.0 | 2L52.1a.1 | 1 | 21 | -18.65
21ur-15451 | 1626-1646 | 5.0 | 2L52.1a.1 | 1 | 21 | -14.24
21ur-1689 | 983-1003 | 3.5 | 2L52.1a.1 | 1 | 21 | -15.87


### 22G
1. To analyze 22G site, first define 22G read as "start in G", "length is 22 or 23nt", "without N". Reverse complement all 22G reads and use **Bowtie** to align mRNA.
2. Normalize read count by distribute it into the same read refer to "input_id".
3. Reorganize the CSV file in the format as follows.

input_id | ref_id | input_seq | init_pos | end_pos | rem_tran_target_pos | read_count | evenly_rc
-- | -- | -- | -- | -- | -- | -- | --
G0 | Y48G9A.6.1 | CGGACACGAATTCGCTGTTGCTC | 721 | 743 | 721-743 | 2 | 2.000000
G6 | F18A11.5b.1 | TTTCTACAACATGCCGTTCCTC | 634 | 655 | 634-655 | 3 | 0.750000
G6 | F18A11.5a.1 | TTTCTACAACATGCCGTTCCTC | 342 | 363 | 342-363 | 3 | 0.750000

- **input_id**: hybrid read index
- **ref_id**: name of transcript
- **input_seq**: sequence of transcript

---

# Prepare Transcript List
RDT use transcript lists in specific formats, allow user to observe or compare different targets in the same dataset.
The file of transcript list is a plain-text in the format as follows.

```
C24F3.5a.1
C24F3.5b.1
C03A7.8.1
C03A7.14.1
C03A7.14.2
```