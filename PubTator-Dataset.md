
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
