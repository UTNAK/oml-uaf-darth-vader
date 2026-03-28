# OML UAF Prototype

Darth Vader's Secret Weapon: Implementing Mission Engineering with UAF

[video](https://www.youtube.com/watch?v=3rFf9DHPer8)

## Mission Goals and Objectives.

### Goal < EnterpiseGoal
- A statement about a state or condition of the enterprise to be brought about or sustained through appropriate Means.

### Objective < EnerpriseObjective
- A statement of an attainable, time-targeted, and measurable target that the enterprise seeks to meet in order to achieve its Goals.

>  [!CAUTION]
> Each goal is further decomposed into its objectives. Objectives define short term accomplishments while goals are long term.

![](img/Pasted%20image%2020260321131050.png)

```SPARQL
PREFIX strategy: <http://opencaesar.io/example/vocabulary/strategy#>
SELECT DISTINCT* WHERE {
  ?iri a strategy:EnterpriseGoal;
  	strategy:isAchievedBy ?objective.
}
ORDER BY ?iri
```



## What Drivers motivate a stakeholder: Darth Vader?

```SPARQL
PREFIX strategic: <http://opencaesar.io/example/vocabulary/strategic#>

SELECT DISTINCT*
WHERE {  
  ?iri a strategic:Stakeholder;
  strategic:hasConcern [strategic:isAddressedBy [strategic:isMotivatedBy ?driver]]
}
ORDER BY ?iri
```