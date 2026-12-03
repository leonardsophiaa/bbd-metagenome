BBD Metagenome: Metabolic Pathways
================
Sophia Leonard
2026-12-03

Metabolic pathways inferred from the Prokka annotations with MinPath.
Commands for this step were run in `minpath/`.

# Step 8: Infer Metabolic Pathways

We will be refering to the general model of BBD developed by Sato et al:
<http://dx.doi.org/10.1038/srep40455>

From this, it is expected that the cyanobacteria should be the main
organism capable of photosynthesis and some organisms should be capable
of sulfate reduction. Supposedly, it should be Desulfovibrio, however
there may be other capable species since the assembled bins for
Desulfovibrio are rather incomplete, so we might not be able to find
sulfate-reducing enzymes in the group.

First, we will change into the minpath folder to store the minpath
results:

*This tool is used to take functional information for individual genes
and infer the presence of broader biological pathways (involving
multiple genes and steps), This will be run on each of the genomes
(bins) in our analysis. Minpath will look at all of the annotated genes
in the data and infer the minimal set of biological pathways that can
explain the presence of all the genes.*

``` bash
# cd ~/bbd-metagenome/minpath
```

Inputs for minpath will be prepared for each bin based on the prokka
.tsv file.

Next, we will look at the .tsv file for a single bin:

``` bash
# head ../prokka/metabat.5/metabat.5.tsv
```

*Nine genes should display. Many will be missing annotations (called
hypothetical protein), but some will have a gene name (i.e., manA), an
EC (Enzyme Commission) number (i.e., 5.3.1.8), a COG (Clusters of
Orthologous GEnes) id (i.e., COG1482), and a protein name (i.e.,
Mannose-6-phosphate isomerase ManA).*

For input to minpath, we only want to keep a unique ID for each gene
(column 1) and its EC number (column 5).

To do this, we transform the tsv using awk:

``` bash
# head ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '{print $1,$5}'
```

*Here, we used -F ‘\t’ to tell awk that the input is tab separated.*

We also want to filter the output to only include lines with an EC
number:

``` bash
# head ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{print $1,$5}'
```

Next, we need to ensure that the output is tab separated and remove the
header line:

``` bash
# head ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{OFS="\t";print $1,$5}' | grep -v '^locus'
```

*This only processes the first 10 lines.*

Then, we change head to cat to include all genes:

``` bash
# cat ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{OFS="\t";print $1,$5}' | grep -v '^locus'
```

Finally, we send the output to a file so that it can be used as input to
minpath:

``` bash
# cat ../prokka/metabat.5/metabat.5.tsv | awk -F '\t' '$5{OFS="\t";print $1,$5}' | grep -v '^locus' > metabat.5.ec
```

Next, run the minpath on this file:

``` bash
# minpath -ec metabat.5.ec -report metabat.5.ec.report -details metabat.5.ec.details
```

Look at the top few lines of output:

``` bash
# head metabat.5.ec.report 
```

*Example line:*

    path PWY-7321 any n/a  naive 1  minpath 1  fam0  4  fam-found  2  name  ecdysteroid metabolism (arthropods)

*Important parts to understand:*

- PWY-7321: is a pathway identifier in the metacyc database

  - This can be used to look up the full pathway

  - Example:
    [PWY-7321](https://biocyc.org/META/NEW-IMAGE?type=PATHWAY&object=PWY-7321)

- naive 1: means there is at least one gene from this pathway that was
  found

  - Simply calling a pathway present whenever one of its genes is found
    is the “naive” approach

- minpath 1: means that minpath kept this pathway in its minimal set of
  pathways

  - If this says minpath 0 then minpath decided that the genes found are
    better explained by other pathways, so the evidence for this one is
    weak

- fam0 4: means that four gene families are involved in this pathway

- fam-found 2: means that we found 2 gene families from the pathway in
  this genome

- name ecdysteroid metabolism (arthropods): is a name for the pathway

Now, check on prokka job (run_prok):

``` bash
# tail ../prokka/slurm-749.out
```

*It should say finished prokka.*

Once finished, run the following code to prepare minpath inputs for all
bins:

``` bash
# while read bin;do 
#  cat ../prokka/$bin/${bin}.tsv | awk -F '\t' '$5{printf("%s\t%s\n", $1,$5)}' | grep -v '^locus' > ${bin}.ec 
# done < ../checkm/bbd_topbins.txt
```

Now, run minpath on every bin:

``` bash
# while read bin;do 
#  minpath -ec ${bin}.ec -report ${bin}.ec.report -details ${bin}.ec.details
# done < ../checkm/bbd_topbins.txt
```

There is a lot of information in the outputs from minpath. To keep
things tractable, we are going to look at two pathways.

The first pathway, is photosynthesis light reactions and has the metacyc
code: PWY-101. This pathway includes the essential components of
photosynthesis that occur in light, Photosystem I and Photosystem II.

Run this to search for this pathway across all the bins:

``` bash
# grep 'PWY-101' *.ec.report
```

Question 4.1:

1.  *How many bins contain at least one gene from this pathway?*

    - Four- contig_328, metabat.26, metabat.28, metabat.3.

2.  *Which bin has all of the genes (ie a complete pathway)?*

    - metabat.26- it has fam-found 4, meaning all four expected enzyme
      families were detected.

3.  *For which bins does minpath keep the pathway (minpath 1)?*

    - Two bins- metabat.26, metabat.3 (the other two- contig_328 and
      metabat.28- have minpath 0, meaning minpath did not retain the
      pathway.

Next, cross reference the results with the output from gtdbtk to see the
taxonomy of bins containing this pathway.

*Ensure you are in the minpath folder.*

``` bash
# grep -E 'contig_328|metabat.26|metabat.28|metabat.3' ../gtdbtk/out/classify/gtdbtk.bac120.summary.tsv
```

The second pathway, is superpathway of tetrathionate reduction and has
etacyc code PWY-5360. This is important because it includes enzymes
required to reduce sulfite to hydrogen sulfide.

*Sulfite acts ast he terminal electron acceptor in this pathway,
however, ‘sulfate reducing’ in the broader sense refers to
microorganisms that can produce sulfide from a range of oxidized sulfur
compounds.*

**Question 4.2:**

1.  ## *How many bins contain the pathway PWY-5360?*

2.  *What order (in a taxonomic sense) do these bins belong to? Are they
    in the same family?*
    1.  

3.  *How strong is the evidence that these bins really have this
    pathway? Look at the fam-found and minpath columns.*
