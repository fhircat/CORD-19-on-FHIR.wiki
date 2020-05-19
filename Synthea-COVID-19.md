
## What procedures have been used as interventions during the clinical course of COVID-19 of patients?

```sparql
PREFIX fhir: <http://hl7.org/fhir/>
select distinct ?patient ?pcodingSystem ?pcodingCode ?pcodingDisplay ?pstart ?pend where {
    ?procedure a fhir:Procedure .
    ?procedure fhir:Procedure.subject [fhir:link ?patient ;].
    ##?procedure fhir:Procedure.encounter [fhir:link ?encounter ;].
    ?procedure fhir:Procedure.code [
        fhir:CodeableConcept.coding [
        fhir:index ?pindex;
        fhir:Coding.code [fhir:value ?pcodingCode] ;
        fhir:Coding.system [fhir:value ?pcodingSystem] ;
        fhir:Coding.display [fhir:value ?pcodingDisplay];
        ]
    ].   
    ?procedure fhir:Procedure.performedPeriod [
        fhir:Period.start [fhir:value ?pstart; ];
        fhir:Period.end   [fhir:value ?pend; ] ;
    ]
    
    FILTER (YEAR(?pstart) >= YEAR(?onsetDateTime) && 
        MONTH(?pstart) >= MONTH(?onsetDateTime) &&
        DAY(?pstart) >= DAY(?onsetDateTime) &&
     YEAR(?pend) <= YEAR(?abatementDateTime) && 
        MONTH(?pend) <= MONTH(?abatementDateTime) &&
        DAY(?pend) >= DAY(?abatementDateTime))
    
    {
    select distinct ?patient ?encounter ?onsetDateTime ?abatementDateTime where {
    ?condition a fhir:Condition .
    ?condition fhir:Condition.subject [fhir:link ?patient ;].
    ?condition fhir:Condition.encounter [fhir:link ?encounter ;].
    ?condition fhir:Condition.code [
        fhir:CodeableConcept.coding [
        fhir:index ?index;
        fhir:Coding.code [fhir:value ?codingCode] ;
        fhir:Coding.system [fhir:value ?codingSystem] ;
        fhir:Coding.display [fhir:value ?codingDisplay];
        ]
    ].
    FILTER (?codingCode = "840539006")
    
    ?condition fhir:Condition.onsetDateTime [fhir:value ?onsetDateTime; ] .
    ?condiiton fhir:Condition.abatementDateTime [fhir:value ?abatementDateTime; ] .
    }
    
    }
 
    
} 
```



## Condition

```sparql

PREFIX fhir: <http://hl7.org/fhir/>
select distinct ?codingSystem ?codingCode ?codingDisplay(COUNT(?codingDisplay) AS ?count) where { 
	?condition a fhir:Condition .
    ?condition fhir:Condition.subject [fhir:link ?patient ;].
    ?condition fhir:Condition.code [
        fhir:CodeableConcept.coding [
        fhir:index ?index;
        fhir:Coding.code [fhir:value ?codingCode] ;
        fhir:Coding.system [fhir:value ?codingSystem] ;
        fhir:Coding.display [fhir:value ?codingDisplay];
        ]
    ].
    
}GROUP By ?codingDisplay ?codingCode ?codingSystem ORDER BY DESC(?count)


```
