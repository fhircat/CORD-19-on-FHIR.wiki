## CPICO Prefix

@prefix cpico: <http://edu.mayo.informatics/cpico/> .

## Mortality at 14 days
cpico:mortality_at_14_days

```txt

Mortality http://id.nlm.nih.gov/mesh/Q000401
Days https://www.nlm.nih.gov/research/umls/C0439228

Mortality AND
   duration some 14 Days

```

## number of participants with treatment-related adverse events as assessed by CTCAE v5.0

cpico:number_of_participants_with_treatment-related_adverse_events


```txt
Incidence https://www.nlm.nih.gov/research/umls/C0021149
Treatment-related adverse events CCTO:000098

Incidence AND
   condition some Treatment-related adverse events

```

## critical illness rate 14 days after randomization 

- The diagnosis of critical illness case was based on the notice on printing and distributing the diagnosis and treatment plan of pneumonia with new coronavirus infection (trial version 4) made by National Health Commission of the People's Republic of China.

cpico:critical_illness_rate_14_days_after_randomization

```txt

Critical Illness https://www.nlm.nih.gov/research/umls/C0010340
Incidence https://www.nlm.nih.gov/research/umls/C0021149
Days https://www.nlm.nih.gov/research/umls/C0439228
After https://www.nlm.nih.gov/research/umls/C0231290
Randomization https://www.nlm.nih.gov/research/umls/C0034656

Incidence AND
    condition some Critical Illness AND
    duration some 14 Days AND
    after some Randomization

```
## Temperature recovery time (time to resolution of fever, defined as return of body temperature for > 72 hours)
cpico:temperature_recovery_time

```txt
Body Temperature  https://www.nlm.nih.gov/research/umls/C0039476
Recovery https://www.nlm.nih.gov/research/umls/C1555688
Time https://www.nlm.nih.gov/research/umls/C0040223

Time AND
   vital_sign some Body Temperature AND
   outcome some Recovery
```

## Cough remission time (defined as cough relief maintained for > 72 hours)

cpico:cough_remission_time

```txt

Cough https://www.nlm.nih.gov/research/umls/C0010200
Remission https://www.nlm.nih.gov/research/umls/C0544452
Time https://www.nlm.nih.gov/research/umls/C0040223

Time AND
   condition some Cough AND
   outcome some Remission
```


## Progression to severe illness

cpico:progression_to_severe_illness

```txt

Disease progression https://www.nlm.nih.gov/research/umls/C0242656
Critical Illness https://www.nlm.nih.gov/research/umls/C0010340
Progressing to https://www.nlm.nih.gov/research/umls/C0205329

Disease progress AND
    progressing_to some Critical Illness
```

## Adverse reactions
cpico:adverse_reactions

```txt

Adverse Reactions  https://www.nlm.nih.gov/research/umls/C0559546

```




