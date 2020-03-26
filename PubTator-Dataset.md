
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
?pmc_type	?text	?count
Species	human	131742
Species	patients	111820
Species	mice	96048
Species	influenza	76662
Species	children	41417
Species	mouse	36978
Species	MERS-CoV	34315
Species	patient	29753
Species	H1N1	27104
Species	HIV-1	26425
Species	respiratory	26003
Species	humans	25508
Species	PEDV	17459
Species	influenza virus	17119
Species	Human	16357
Species	SARS-CoV	15971
Species	HCV	15738
Species	pigs	13721
Species	MERS	12818
Species	people	12796
Species	H5N1	12326
Species	participants	11982
Species	mammalian	11908
Species	cats	11796
Species	Influenza	11720
Species	ZIKV	11012
Species	DENV	10836
Species	EBOV	10639
Species	Ebola	10425
Species	swine	10267
Species	IBV	9720
Species	expression	9658
Species	dogs	9614
Species	PRRSV	9387
Species	murine	8841
Species	bovine	8637
Species	infants	8597
Species	HRV	8333
Species	clinical	8081
Species	HIV	7876
Species	calves	7569
Species	rabbit	7452
Species	yeast	7220
Species	MHV	7120
Species	TGEV	6924
Species	chicken	6761
Species	rat	6725
Species	IAV	6668
Species	E. coli	6666
Species	influenza A virus	6546
Species	Ebola virus	6389


```

## Statistics on Annotation Types

```sparql

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX fhir: <http://hl7.org/fhir/>
PREFIX pmc: <https://www.ncbi.nlm.nih.gov/pmc/articles#>
select distinct ?pmc_type (count(?pmc_type) as ?count) where { 
    ?pmc pmc:annotations ?annotations .
    ?annotations pmc:infons ?pmc_infons .
    ?pmc_infons pmc:type ?pmc_type .
    
    
} group by ?pmc_type order by DESC(?count)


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
