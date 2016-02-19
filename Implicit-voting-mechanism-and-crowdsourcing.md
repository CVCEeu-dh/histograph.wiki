(wip)

## (entity) properties involved in the voting mechanism

ent.upvote = []
ent.downvote = [] // list of usernames
ent.issues = [] // list of valid issue type

## Rules

1. User can up-vote an (entity) only when he/she up-votes a specific (entity)-[:appears_in]->(resource)  relationship. In this case the (entity) will be up-voted, since we implicitly recognise that "this entity is valid enough".
2. User can down-vote a specific relationship ()-[:appears_in]->()  (e.g, "this person is not mentioned in this document").
3. User can add issue on (entity) when the type is not correct (e;g. "this is not a person")
4. User can propose a substitute (entity*) for a specific (entity) in a specific context (resource): the relationship (entity)-[:appears_in]->(resource) will be downvoted, while the (entity*)-[:appears_in]->(resource) will be up-voted; moreover, the (entity*) will be up-voted, rule 1 applies.
5. User can add a new entity only if it is attached to a resource: (entity) will be up-voted by default and the (entity)-[:appears_in]->(resource) relationship 


