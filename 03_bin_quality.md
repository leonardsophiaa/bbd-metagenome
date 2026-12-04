------------------------------------------------------------------------

editor_options: markdown: wrap: 72 ---

# BBD Metagenome: Bin Quality

Sophia Leonard 2026-12-03

``` r
knitr::opts_chunk$set(echo = TRUE)

knitr::opts_hooks$set(engine = function(options) {
  if (options$engine == "bash") options$eval <- FALSE
  options
})
```

Completeness and contamination of each bin, estimated with CheckM, and selection of the most complete bins for further analysis. Commands for this step were run in `checkm/`.

<u>I did not have time for steps 2-4, so I am linking the pre-made results!!</u>

``` bash
# Pre-made assembly:
# cd ~/bbd-metagenome/flye
# ln -s /pvol/data/mg/bbd/flye/bbd . 

# Pre-made bins:
# cd ~/bbd-metagenome/metabat
# ln -s /pvol/data/mg/bbd/metabat/bins_bbd . 

# Copying pre-made checkm results:
# cd ~/bbd-metagenome/checkm
# cp /pvol/data/mg/bbd/checkm/checkm_results_bbd.txt . 

# Verifying it worked: 
# ls ~/bbd-metagenome/flye
# ls ~/bbd-metagenome/metabat
# ls ~/bbd-metagenome/checkm
# head ~/bbd-metagenome/checkm/checkm_results_bbd.txt
```

# Step 5: **Select bins based on checkm results**

**To begin,** change directory to `checkm/` folder

``` bash
# cd ~/bbd-metagenome/checkm
```

*Results from checkm analysis can be found in- checkm_results_bbd.txt.*

*Example code to do this:*

``` bash
# head checkm_results_bbd.txt 

# To view more lines- 
# head -n 20 checkm_results_bbd.txt 
```

**Next,** we want to focus on the most complete bins.

This is because they are more likely to contain the majority of useful information on function within the black band disease community.

*For this we are using the checkm completeness to assess these factors- a more complete analysis could also look at the size of contigs within the bins and read their coverage- however we will not be doing that for this analysis.*

To focus on bins with a completeness greater than 15%:

*We use awk to extract the bin IDS- this command should just print the lines where the 13th column has a greater value than 15.*

``` bash
# cat checkm_results_bbd.txt | awk '$13>15'
```

We just want the bin ID, not the entire line (for bins), so:

``` bash
# cat checkm_results_bbd.txt | awk '$13>15{print $1}'
```

Then, we want to send this output to a file so that it can be used in the following step:

``` bash
# cat checkm_results_bbd.txt | awk '$13>15{print $1}' > bbd_topbins.txt
```
