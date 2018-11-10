## 1. Participants

Stan Blum, Jeff Gerbracht, Niels Klazenga, William Ulate, Greg Whitbread

## 2. Charter

Revised Charter document is in https://github.com/tdwg/tnc/blob/master/charter.md. I don’t think it needs too much more work. Have added core members and immediate goals (under ‘Becoming Involved’). Also moved ‘Motivation’ to the top.
Please have a look and make any changes deemed necessary. Document will be sent to TDWG executive in two weeks’ time, **21 Nov.** [After discussion in https://github.com/tdwg/tnc/issues/12 this deadline has been dropped]

## 3. TDWG 2019

- Call for symposium and workshop proposals was sent out last week. Deadline is 30 November. What symposia/workshops do we want to organise? This will have to be pretty generic, e.g.,  “TNC-IG will present and review use cases, draft specification and helping documents; discuss outstanding issues, and create work-plan for coming year”.
  - We’ll use GitHub to get together a proposal (by 30 Nov.).
  - Should we try to have a one- or two-day workshop for core members before the conference (like the Biodiversity Data Quality IG has done the last few years)?
We’ll make that decision later when we have a better idea what we will have achieved by October and what we can achieve by having this workshop.
- Good time to set out what we want to achieve before TDWG 2019 (Oct.21-25)...
  - Have model published, reviewed and questions noted.
  - Community Support funding (CSF) from TDWG will come out early next year.  CSF call for proposals usually has 30-day deadline. Nobody at the meeting could think of a conference in the first half of next year that we could have a workshop at and we hope we can get our work done with teleconferencing and online collaboration.

## 4. Progress on TCS replacement

- TCS XSD has been converted to Markdown: https://github.com/tdwg/tnc/tree/master/tcs-deconstructed. The Turtle document Steve created from the TaxonName and TaxonConcept parts of the TDWG Ontology: https://github.com/tdwg/tnc/tree/master/tcs-docs, will be useful as well.
- One of the outcomes of the discussion in https://github.com/tdwg/tnc/issues/1 is that we will be using Name Usage instead of Concept.
  - We agreed on the class names **TaxonomicName** and **TaxonomicNameUsage**. The reasoning behind this is that this is about how we model the data and that a lot of the things we are dealing with are not strictly taxa. This also leaves open the option for people to still have Taxon Concepts (outside the standard).
  - Task now is to assign properties (from the TDWG ontology?) to the new classes. Bullet list will do for starters. (https://github.com/tdwg/tnc/issues/15)
- **TaxonRelationshipAssertions** are very important and are going to need some work, but we’ll leave discussing them until the new year, when we are a bit further along with the other classes.
- We’ll see if we can use the GitHub project board to plan and keep track of activities. (https://github.com/tdwg/tnc/projects/1)


## 5. Other business/todo
- There are a lot of broken links and outdated information relating to TNC on the new TDWG website. These need to be fixed or reported (if we can’t fix them ourselves). (https://github.com/tdwg/tnc/issues/14)
- We gave ourselves the task of compiling a list of implementations of taxonomic names and usages, regardless of whether they use TCS, TDWG Ontology, Darwin Core or another standard. (https://github.com/tdwg/tnc/issues/17)
- The next meeting will be early December.
