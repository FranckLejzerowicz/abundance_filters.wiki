# "Abundance filter simple" module

### Simplest abundance filter

This module allows you to discard OTUs (or ISUs, or Taxa or any row) from a table passed as input based on their abundance in the table content.
It can perform _sample-wise_ or _dataset-wise_, by comparing the input table abundance values to the input threshold value in _each sample separately_ or _across all samples using the sum of abundances_, respectively.

### Module interactions

#### Input

* Tab-separated file containing a matrix of floating or interger numbers. The table may or may not contain a header line with samples names and/or OTU-specific information (see [below](#input-table-formatting-options)).

##### example 1

| OTU | Taxonomy| Hg_100ppm | Hg_1ppm | Cr_100ppm | Cr_1ppm | Control |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| OTU_1 | Bacteria | 0 | 0 | 100 | 100 | 1000 |
| OTU_2 | Bacteria | 1 | 1 | 1 | 10 | 10 |
| OTU_3 | Eukaryota | 0 | 1 | 0 | 1 | 0 |
| OTU_4 | Sloth | 0 | 0 | 0 | 0 | 1 |

##### example 2

<table>
    <tr style="text-align: center;">
      <td>0</td>
      <td>0</td>
      <td>100</td>
      <td>100</td>
      <td>100</td>
    </tr>
    <tr style="text-align: center;">
      <td>1</td>
      <td>1</td>
      <td>1</td>
      <td>10</td>
      <td>10</td>
    </tr style="text-align: center;">
    <tr>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
    </tr>
    <tr style="text-align: center">
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
    </tr>
</table>

#### Outputs

By default, the output table name will be the input table name appended with labels indicating the filtering parameters. The output file name can be changed by the user.
Conversly, the output statistics file name will be the output table name appended with a ```_stats.tsv`` extension. The statistics output file name can not be changed by the user for file traceability reason.

* Filtered output table: The table will be in the same format as the input table, except if no header line with sample names was present. In this case, a header line will be added to name samples starting by ```Sample#1```. Filtered OTUs that did not reach th abunadnce threshold do not appear in the output table with zero counts.
* Descriptive statistics about filtering:

#### Options
* **Abundance threshold**: minimum exclusive abundance that an OTU should have to be kept in the output table _(default = 1)_.
* **Apply across samples**: Performs dataset-wise filtering, where each OTU if removed from the dataset if the sum of its abundances across all columns of the table does not reach the threshold.
By default, sample-wise filtering is applied, where each OTU is removed from a sample if it does not reach the threshold in that sample. Corresponds to option ```--sum``` in the [stand alone version](https://github.com/FranckLejzerowicz/abundance_filters)

##### Additional options
* Regex to select samples by name: More than one regulart expression can be used and all samples matching at least one of the regex will be selected. For mutliple regex selection, spearated the regex entries using a simple space.

##### Input table formatting options

Additional option from the ```More options``` button allows user to specify some table format aspects.
The input table may or may not contain a header line. User may specify whether a header line is present by actiating the option ```--head```, otherwise this will be evaluated automatically.
The input tale may or may not contain meta-data about for each OTU, in the form of additional, left-hand side columns. If there is no header line, the samples columns w
User may specify whether row meta-data is present using the option ```-meta```which take a number as argument for the number of meta-data columns, otherwise this will also be evaluated automatically,

### Usage examples

Using the table from [example 1](#example-1) and the following options, the following table will be obtained.

**Options** 

* ```Abundance threshold``` => 1
* ```Apply across samples``` => activated
* ```Regex to select samples by name``` => (none)

**Output table** 

| OTU | Taxonomy| Hg_100ppm | Hg_1ppm | Cr_100ppm | Cr_1ppm | Control |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
OTU_1 | Bacteria | 0 | 0 | 100 | 100 | 1000 |
OTU_2 | Bacteria | 0 | 0 | 0 | 10 | 10 |  

**Options** 

* ```Abundance threshold``` => 1
* ```Apply across samples``` => activated
* ```Regex to select samples by name``` => Hg

**Output table** 

