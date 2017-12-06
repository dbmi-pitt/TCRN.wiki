# TIES REST API

Provides the ability to search using controlled vocabularies (i.e., NCIT) using our local repository for concept searching. It also provides intelligent clinical data search for reports proceed using NLP, the associated unique participant and sample identifiers, as well as annotated clinical text will be returned.  _Currently, this API only searches against publically available TCGA data and returns the TCGA ID._

The following provides a summary of the available REST resources:

|Resource|URL Endpoint|
---|---|
Query | /query
Concept | /concept/search

**Base URL**

  http://ties-tcga.bridges.psc.edu:8085/api/ties

# Query Service

Types of Searching in TIES
When creating queries, users can use two main types of searches:
Text searching - only returns reports that contain EXACT matches to the search term.
Concept searching - returns documents that contain the exact search term as well as documents containing synonyms of the search term. Concept searching generally returns more accurate results.

In TIES, concept searching is the default search type.  One difference between concept and text searching is how NOT (negation) searches are treated.
For text searches, reports not containing the search term anywhere in the report will be returned.  In contrast, for concept searches, reports containing the search term in the negated form are returned (such as “No evidence of ...”). For information on the coding of reports, see [Noble tool](http://noble-tools.dbmi.pitt.edu/)
 Also, see [publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4712516/).

**Method:**

  `GET`
  
**Parameters:**

**Required**
_must include either one of these parameters_

|Param | type | desc|
---|---|---|
`term`|string|free text search using non-encoded term
`concept`|string|term search which is encoded into its related NCIT concept code (i.e., CUI)

**Optional**

|Param | type | desc|
---|---|---|
`limit`|numeric|set the limit of results returned (minimal is 5, default is 50)
`neg`|boolean|apply negation to the submitted concept (i.e., true or false); used in conjunction with the `concept` parm

**Response:**

application/json
```
{
    "href": "url to document",
    "id": 123456,
    "patientId": 4566546
}
```

**Usage:**

* Performs a concept search within the coded document for Epithelial ovarian cancer (CUI C0677886)

    `http://ties-tcga.bridges.psc.edu:8085/api/ties/query?concept=Epithelial ovarian cancer`

* Performs a concept search within the coded document using NEGATION for Epithelial ovarian cancer (CUI C0677886)

    `http://ties-tcga.bridges.psc.edu:8085/api/ties/query?concept=Epithelial ovarian cancer&neg=true`