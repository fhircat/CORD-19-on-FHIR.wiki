
## Data Loading

```sql
//load gene nodes
WITH "https://raw.githubusercontent.com/fhircat/CORD-19-on-FHIR/master/cooccurrence/" AS base
WITH base + "gene_id_names.csv" AS uri
LOAD CSV WITH HEADERS FROM uri AS row
MERGE (g:BEntity:Gene {id:row.id})
SET g.name = row.name;

//load disease nodes
WITH "https://raw.githubusercontent.com/fhircat/CORD-19-on-FHIR/master/cooccurrence/" AS base
WITH base + "mesh-scr-disease.csv" AS uri
LOAD CSV WITH HEADERS FROM uri AS row
MERGE (g:BEntity:Disease {id:row.id})
SET g.name = row.name;

//load disease nodes
WITH "https://raw.githubusercontent.com/fhircat/CORD-19-on-FHIR/master/cooccurrence/" AS base
WITH base + "mesh-descriptor-disease.csv" AS uri
LOAD CSV WITH HEADERS FROM uri AS row
MERGE (g:BEntity:Disease {id:row.id})
SET g.name = row.name;


```

