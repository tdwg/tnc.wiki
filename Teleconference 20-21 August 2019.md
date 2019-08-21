## Participants

Steve Baskauf, Anne Fuchs, Niels Klazenga, Rich Pyle, William Ulate, Cam Webb, Greg Whitbread


## Things discussed/conclusions reached

- The definition for TaxonomicNameUsage is okay, with the proviso that TNU is a bit wider in scope than Taxon Concept. We can deal with this either by changing the definition, or buy adding a scope note, depending on how important the discrepancy is.
- We decided to deal with "synonymy" using a `type of name usage` property in combination with `acceptedNameUsage` and `protonym` properties on the TaxonomicNameUsage class, rather than TaxonomicNameUsageRelationshipAssertions.
- We decided to deal with the `parent` relationship type as a `parentNameUsage` property in the TaxonomicNameUsage class. Also decided to ditch the `child` relationship type.
- We decided to replace the "set relationship" types with the five RCC-5 (Region Connection Calculus; from spatial analysis) relationship types (cf. Franz & Peet 2013). We'll have the 'ostensive' – 'intensional' distinction, but think this is better dealt with as a qualification on the relationship type than by duplicating the set of relationship types.
- We accepted a proposal to add a sixth relationship type, `intersects`, which is the sum of `is conguent with`, `includes`, `is included in` and `overlaps`.