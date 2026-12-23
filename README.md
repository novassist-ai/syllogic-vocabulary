# Syllogic semantic layer vocabulary

This vocabulary lets an ontology describe values, rules, formulas, scores, and tool bindings as data. A rule and calculation engine can then use the ontology to answer questions.

| | |
|---|---|
| Namespace | `https://w3id.org/syllogic/vocab#` |
| Usual prefix | `sl:` |
| Version | 1.0.0 |
| File | [`sl-vocabulary.ttl`](sl-vocabulary.ttl), in Turtle |

## Content

- Classes for each type of asset, for example `sl:Formula`, `sl:Score`, and `sl:ToolBinding`
- Properties, each with the asset that uses it
- Permitted values, for example `sl:Latest` for `sl:selection`
- Ten common quantity kinds
- 23 functions, each with its method, its precision, and test cases

The file does not contain SHACL shapes or terms for compliance policies.

## Example

This formula divides the debt payments of an applicant by the income. `ex:` is the ontology of the author.

```turtle
@prefix sl:   <https://w3id.org/syllogic/vocab#> .
@prefix sh:   <http://www.w3.org/ns/shacl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix ex:   <https://example.com/lending#> .

ex:formula-debt-to-income a sl:Formula ;
    rdfs:label     "Debt-to-income ratio" ;
    sl:owner       ex:domain-lending ;
    sh:select      "SELECT DISTINCT ?applicant WHERE { ?applicant a ex:LoanApplicant }" ;
    sl:input       [ sl:variable "debt" ;   sl:resultOf ex:MonthlyDebt ] ,
                   [ sl:variable "income" ; sl:resultOf ex:MonthlyIncome ] ;
    sl:expression  "?debt / ?income" ;
    sl:asOfPolicy  sl:SameDate ;
    sl:resultClass ex:DebtToIncome ;
    sl:resultKey   [ sl:variable "applicant" ; sl:property ex:ofApplicant ] ;
    sl:testCase    ex:test-ratio-known , ex:test-ratio-unknown .
```

## Extensions

Do not add a term to the `sl:` namespace. Put your own terms in your own namespace, and describe them with an `sl:Extension` record.

## Versions

The version numbers obey [Semantic Versioning](https://semver.org/). In version 1, a term keeps its name and its meaning. A minor version can add terms.
