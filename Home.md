# Running `preprocess.r`

```
$ Rscript preprocess.r

Attaching package: ‘dplyr’

The following objects are masked from ‘package:stats’:

    filter, lag

The following objects are masked from ‘package:base’:

    intersect, setdiff, setequal, union

Loading required package: qdapDictionaries
Loading required package: qdapRegex

Attaching package: ‘qdapRegex’

The following objects are masked from ‘package:dplyr’:

    escape, explain

Loading required package: qdapTools

Attaching package: ‘qdapTools’

The following object is masked from ‘package:dplyr’:

    id

Loading required package: RColorBrewer

Attaching package: ‘qdap’

The following object is masked from ‘package:dplyr’:

    %>%

The following object is masked from ‘package:stringr’:

    %>%

The following object is masked from ‘package:base’:

    Filter

[1] "preprocessing data..."
[1] "Finished Step 1 / 7 - loading in .csv file"
[1] "Finished Step 2 / 7 - calculating number of demands"
[1] "Finished Step 3 / 7 - number of traits from user"
[1] "Finished Step 4 / 7 - word counts"
[1] "Finished Step 5 / 7 - factor conversion in characters"
Warning message:
In polarity(sample$essay0) :
  Some rows contain double punctuation.  Suggested use of `sentSplit` function.
[1] "Finished Step 6 / 7 - polarity"
[1] "Finished Step 7 / 7 - adding locations and writing sample"
[1] "done preprocessing data!"
$
````