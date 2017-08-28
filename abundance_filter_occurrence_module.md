# "Abundance filter occurrence" module

This is a help page for a module of the **Amplicon analysis pipeline** written by Yoann Dufresne at the [University of Geneva](https://genev.unige.ch/research/laboratory/Jan-Pawlowski)
The pipeline is available [here](https://github.com/yoann-dufresne/amplicon_pipeline), where it is explained [How to write a new module](https://github.com/yoann-dufresne/amplicon_pipeline/wiki/How-to-write-a-new-module) by yourself.

[[images/occurrence.png]]

### Occurrence-based abundance filter

This module allows you to discard OTUs (or ISUs, or Taxa or any row) from a table passed as input based either on OTUs abundances or OTUs presences in a given percentage of the samples.

### Module interactions

#### Input

* **OTU table file**: Tab-separated file containing a matrix of floating or interger numbers. The table may or may not contain a header line with samples names and/or OTU-specific information (see [below](#input-table-formatting-options)).

##### example

| OTU | Taxonomy| Hg_100ppm | Hg_1ppm | Cr_100ppm | Cr_1ppm | Control |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| OTU_1 | Bacteria | 0 | 0 | 100 | 100 | 1000 |
| OTU_2 | Bacteria | 1 | 1 | 1 | 10 | 10 |
| OTU_3 | Eukaryota | 0 | 1 | 0 | 1 | 0 |
| OTU_4 | Sloth | 0 | 0 | 0 | 0 | 1 |

#### Outputs

* Filtered output table: The table will be in the same format as the input table, except if no header line with sample names was present. In this case, a header line will be added to name samples starting by ```Sample#1```. Filtered OTUs that did not reach the abundance threshold will not appear in the output table with zero counts, and OTUs that pass the filter will not be renamed.


* Descriptive statistics about filtering: Report about the **Entries kept by filter**, **Entries removed by filter** (with **Entries** being e.g. the OTUs), **Reads kept by filter**, **Reads removed by filter** (with **Reads** being the abundances in the ztavbke body). A table is also provided witgh the same information but detailed for each sample.

By default, the output table name will be the input table name appended with labels indicating the filtering parameters. The output file name can be changed by the user. Conversely, the output statistics file name will be the output table name appended with a ```_stats.tsv``` extension. The statistics output file name can not be changed by the user for file traceability reason.

#### Options
* **Abundance threshold**: minimum exclusive abundance that an OTU should have to be kept in the output table _(default = 1)_.
* **Minimum percent of samples**: minimum percentage of the data columns within which an OTU has to be abundant enough, or across which it has to be present _(default = 1)_.
* **Apply in presence/absence**: performs filtering of OTUs not present in a sufficent amount of samples, irrespective of their abundances - corresponds to using an abundance threshold of 1 but  _(default = use abundances)_.
* **Apply across samples**: performs dataset-wise filtering, where each OTU if removed from the dataset if the sum of its abundances across all columns of the table does not reach the threshold.
By default, sample-wise filtering is applied, where each OTU is removed from a sample if it does not reach the threshold in that sample. Corresponds to option ```--sum``` in the [stand alone version](https://github.com/FranckLejzerowicz/abundance_filters)

##### Additional options
* **Regex to select samples by name**: More than one regular expression can be used and all samples matching at least one of the regex will be selected. For mutliple regex selection, spearated the regex entries using a simple space.

##### Input table formatting options

Additional option from the ```More options``` button allows user to specify some table format aspects.

* **Header line**: The input table may or may not contain a header line. User may specify whether a header line is present by actiating the option ```--head```, otherwise this will be evaluated automatically. If there is no header, a header line will be added with data columns names starting by **Sample#1**.
* **Non-numeric columns in table**: The input tale may or may not contain meta-data about for each OTU, in the form of additional, left-hand side columns. User may specify whether row meta-data is present using the option ```-meta```which take a number as argument for the number of meta-data columns, otherwise this will also be evaluated automatically.

### Usage example

Example based on the above [example table](#example).

Options

* ```Abundance threshold``` => 1
* ```Apply across samples``` => activated
* ```Regex to select samples by name``` => (none)

Output table

| OTU | Taxonomy| Hg_100ppm | Hg_1ppm | Cr_100ppm | Cr_1ppm | Control |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| OTU_1 | Bacteria | 0 | 0 | 100 | 100 | 1000 |
| OTU_2 | Bacteria | 0 | 0 | 0 | 10 | 10 |
