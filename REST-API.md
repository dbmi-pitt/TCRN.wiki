# TIES REST API

Provides the ability to search using controlled vocabularies, and retrieve associated unique participant and sample identifiers, as well as annotated clinical text.

## Query API

Types of Searching in TIES
When creating queries, users can use two main types of searches:
Text searching - only returns reports that contain EXACT matches to the search term.
Concept searching - returns documents that contain the exact search term as well as documents containing synonyms of the search term. Concept searching generally returns more accurate results.

In TIES, concept searching is the default search type.  One difference between concept and text searching is how NOT (negation) searches are treated.
For text searches, reports not containing the search term anywhere in the report will be returned.  In contrast, for concept searches, reports containing the search term in the negated form are returned (such as “No evidence of ...”).

**URL**

  ties-tcga.bridges.psc.edu:8085/api/ties/query

**Method:** 

  `GET`
  
**URL Params**

  **Required**
_must be either of these two_

* **term**=[alphanumeric]  - free text search on non-encoded term
* **concept**=[alphanumeric] - term string to be encoded into the NCIT concept code (i.e., CUI)

**Optional**
* **limit**=[numeric] - set the limit of results returned (minimal is 5)
* **neg**=[boolean] - apply negation to the submitted concept (i.e., true or false)

**Response**

application/json
`{
  "href": "url to document",
  "id": 123456,
  "patientId": 4566546
}`

**Examples**

* Performs a concept search within the coded document for Epithelial ovarian cancer (CUI C0677886)

`http://ties-tcga.bridges.psc.edu:8085/api/ties/query?concept=Epithelial ovarian cancer`

* Performs a concept search within the coded document using NEGATION for Epithelial ovarian cancer (CUI C0677886)

`http://ties-tcga.bridges.psc.edu:8085/api/ties/query?concept=Epithelial ovarian cancer&neg=true`