## SPARQL Query Examples
* [SPARQL Queries for CORD-19-on-FHIR dataset](https://github.com/fhircat/CORD-19-on-FHIR/wiki/SPARQL-Queries)
* [SPARQL Queries for Pubtator dataset](https://github.com/fhircat/CORD-19-on-FHIR/wiki/PubTator-Dataset)
* [SPARQL Queries for Metadata dataset](https://github.com/fhircat/CORD-19-on-FHIR/wiki/Metadata)
* []SPARQL Queries for LitCovid dataset](https://github.com/fhircat/CORD-19-on-FHIR/wiki/LitCovid-Dataset)

## COVID-19 PICO Ontology
* [CPICO Documentation](https://github.com/fhircat/CORD-19-on-FHIR/tree/master/ontologies)

## Analysis of the [CORD-19 dataset](https://pages.semanticscholar.org/coronavirus-research)
### CORD-19 dataset content
* Commercial use subset (includes PMC content) -- 9000 papers, 186Mb
    * [sample](https://github.com/fhircat/CORD-19-on-FHIR/blob/master/examples/sample_comm_use.json)
* Non-commercial use subset (includes PMC content) -- 1973 papers, 36Mb
    * [sample](https://github.com/fhircat/CORD-19-on-FHIR/blob/master/examples/sample_noncomm_use.json)
* PMC custom license subset -- 1426 papers, 19Mb
    * [sample](https://github.com/fhircat/CORD-19-on-FHIR/blob/master/examples/sample_pmc_custom_license.json)
* bioRxiv/medRxiv subset (pre-prints that are not peer reviewed) -- 803 papers, 13Mb
    * [sample](https://github.com/fhircat/CORD-19-on-FHIR/blob/master/examples/sample_biorxiv_medrxiv.json)

### Proposed approach:
1) Run documents through the [NLP2FHIR](https://github.com/BD2KOnFHIR/NLP2FHIR) pipeline, producing FHIR R4 resources descriptions.
2) Convert FHIR R4 resources to RDF using the [FHIR to RDF converter](https://github.com/BD2KOnFHIR/fhirtordf)
3) Load resulting RDF into into a SPARQL Endpoint (target host at the moment: https://graph.fhircat.org/graphdb)


