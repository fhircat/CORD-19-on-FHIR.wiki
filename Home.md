# Analysis of the [COORD-19 dataset](https://pages.semanticscholar.org/coronavirus-research)

Proposed approach:
1) Run documents through the [NLP2FHIR](https://github.com/BD2KOnFHIR/NLP2FHIR) pipeline, producing FHIR R4 resources descriptions.
2) Convert FHIR R4 resources to RDF using the [FHIR to RDF converter](https://github.com/BD2KOnFHIR/fhirtordf)
3) Load resulting RDF into into a SPARQL Endpoint (target host at the moment: https://graph.fhircat.org/graphdb)

