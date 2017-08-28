# "Abundance filter choice" module

This is a help page for a module of the **Amplicon analysis pipeline** written by Yoann Dufresne at the [University of Geneva](https://genev.unige.ch/research/laboratory/Jan-Pawlowski)
The pipeline is available [here](https://github.com/yoann-dufresne/amplicon_pipeline), where it is explained [How to write a new module](https://github.com/yoann-dufresne/amplicon_pipeline/wiki/How-to-write-a-new-module) by yourself.

[[images/choices.png]]

### Choice-based abundance filter

This module allows you to discard OTUs (or ISUs, or Taxa or any row) from a table passed as input based on their abundances in a subset of samples selected by user.

### Module interactions

#### Input

* **OTU table file**: Tab-separated file containing a matrix of floating or interger numbers. The table may or may not contain a header line with samples names and/or OTU-specific information (see [below](#input-table-formatting-options)).

##### example

| OTU | Taxonomy| Hg_100ppm | Hg_1ppm | Cr_100ppm | Cr_1ppm | Control |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| OTU_1 | Bacteria | 1 | 10 | 100 | 100 | 1000 |
| OTU_2 | Bacteria | 1 | 1 | 1 | 10 | 10 |
| OTU_3 | Eukaryota | 0 | 1 | 0 | 1 | 0 |
| OTU_4 | Sloth | 0 | 10 | 0 | 0 | 10 |

#### Outputs

* **Filtered output table**: The table will be in the same format as the input table, except if no header line with sample names was present. In this case, a header line will be added to name samples starting by ```Sample#1```. Filtered OTUs that did not reach the abundance threshold will not appear in the output table with zero counts, and OTUs that pass the filter will not be renamed.

* **Descriptive statistics about filtering**: Report about the **Entries kept by filter**, **Entries removed by filter** (with **Entries** being e.g. the OTUs), **Reads kept by filter**, **Reads removed by filter** (with **Reads** being the abundances in the ztavbke body). A table is also provided witgh the same information but detailed for each sample.

By default, the output table name will be the input table name appended with labels indicating the filtering parameters. The output file name can be changed by the user. Conversely, the output statistics file name will be the output table name appended with a ```_stats.tsv``` extension. The statistics output file name can not be changed by the user for file traceability reason.

#### Options

* _Choice of samples on which to perform the abundance filtering using_:
	* **Regular expressions**: one or more regular expression(s) that would match a sample. Samples can be selected by multiple regular expressions.
	* **Sample indices**: one or more index that would indicate a sample in the list of columns of the input table, starting from 1.
* **Abundance threshold**: minimum exclusive abundance that an OTU should have to be kept in the output table _(default = 1)_.
* **Minimum percent of samples**: minimum percentage of the selecgted samples within which (or across which) an OTU has to be abundant enough _(default = 100; i.e. all selected samples)_.
* **Apply across samples**: performs dataset-wise filtering, where each OTU is removed from the dataset if the sum of its abundances across the columns corresponding to the selected samples do not reach the threshold.
By default, sample-wise filtering is applied, where each OTU is removed from a sample if it does not reach the threshold in that sample. Corresponds to option ```--sum``` in the [stand alone version](https://github.com/FranckLejzerowicz/abundance_filters)

##### Additional options

* **Apply filter only on selected samples**: The OTUs will be filtered only from the samples under selection _(default: activated)_.
* **Output table only selected samples**: The output table will only contain the columns corresponding to the samples under selection _(default: activated)_.

For example, if **Apply filter only on selected samples** is activated and **Output table only selected samples** is not activated, the output table will contain all input samples but the samples not matches by regex search of indexing will be unchanged.

##### Input table formatting options

Additional option from the ```More options``` button allows user to specify some table format aspects.

* **Header line**: The input table may or may not contain a header line. User may specify whether a header line is present by actiating the option ```--head```, otherwise this will be evaluated automatically. If there is no header, a header line will be added with data columns names starting by **Sample#1**.
* **Non-numeric columns in table**: The input tale may or may not contain meta-data about for each OTU, in the form of additional, left-hand side columns. User may specify whether row meta-data is present using the option ```-meta```which take a number as argument for the number of meta-data columns, otherwise this will also be evaluated automatically.

### Usage example

Example based on the above [example table](#example).

Options

* ```Regular expression``` => Hg
* ```Samples indices``` => 5
* ```Abundance threshold``` => 1
* ```Minimum percent of samples``` => 100
* ```Apply across samples``` => inactivated
* ```Apply filter only on selected samples``` => activated
* ```Output table only selected samples``` => activated

Output table

| OTU | Taxonomy| Hg_100ppm | Hg_1ppm | Control |
| :---: | :---: | :---: | :---: | :---: |
| OTU_1 | Bacteria | 0 | 10 | 1000 |
| OTU_2 | Bacteria | 0 | 0 | 10 |
| OTU_3 | Eukaryota | 0 | 0 | 0 |
| OTU_4 | Sloth | 0 | 10 | 10 |
