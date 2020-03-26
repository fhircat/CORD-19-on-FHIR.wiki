
## Top Species Instances

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX fhir: <http://hl7.org/fhir/>
PREFIX pmc: <https://www.ncbi.nlm.nih.gov/pmc/articles#>
select distinct ?pmc_type ?text (count(?text) as ?count) where { 
    ?pmc pmc:annotations ?annotations .
    ?annotations pmc:infons ?pmc_infons .
    ?pmc_infons pmc:type ?pmc_type .
    ?annotations pmc:text ?text .
    FILTER (?pmc_type='Species').
    
    
} group by ?pmc_type ?text order by DESC(?count)


```

```tsv
?pmc_type	?pmc_identifier	?text	?count
Species	"9606"	human	131742
Species	"9606"	patients	111820
Species	"10090"	mice	96048
Species	"9606"	children	41417
Species	"10090"	mouse	36978
Species	"11320"	influenza	34613
Species	"1335626"	MERS-CoV	34315
Species	"9606"	patient	29753
Species	"114727"	H1N1	27104
Species	"11676"	HIV-1	26425
Species	"9606"	humans	25508
Species	"11309"	influenza	24222
Species	"12814"	respiratory	24011
Species	"28295"	PEDV	17459
Species	"11309"	influenza virus	17119
Species	"9606"	Human	16357
Species	"11103"	HCV	15730
Species	"9823"	pigs	13721
Species	"1335626"	MERS	12818
Species	"9606"	people	12796
Species	"227859"	SARS-CoV	12684
Species	"11520"	influenza	12409
Species	"102793"	H5N1	12326
Species	"9606"	participants	11982
Species	"9606"	mammalian	11908
Species	"9685"	cats	11796
Species	"64320"	ZIKV	11012
Species	"1570291"	EBOV	10639
Species	"1570291"	Ebola	10425
Species	"9823"	swine	10267
```

## Statistics on Annotation Types

```sparql

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX fhir: <http://hl7.org/fhir/>
PREFIX pmc: <https://www.ncbi.nlm.nih.gov/pmc/articles#>
select distinct ?pmc_type ?pmc_identifier ?text (count(?text) as ?count) where { 
    ?pmc pmc:annotations ?annotations .
    ?annotations pmc:infons ?pmc_infons .
    ?pmc_infons pmc:identifier ?pmc_identifier .
    ?pmc_infons pmc:type ?pmc_type .
    ?annotations pmc:text ?text .
    FILTER (?pmc_type='Species').
    
    
} group by ?pmc_type ?pmc_identifier ?text order by DESC(?count)


```

```tsv
?pmc_type	?count
Species	2030458
Gene	1235829
Disease	1036954
Chemical	778872
CellLine	76816
Mutation	33413
Strain	26573


```
