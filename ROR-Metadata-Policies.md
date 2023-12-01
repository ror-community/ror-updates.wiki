# Contents
* [About ROR metadata](#about-ror-metadata)
* [ROR JSON structure](#ror-json-structure)
* [JSON schema overview](#json-schema-overview)
* [Policies for specific metadata elements](#policies-for-specific-metadata-elements)

# About ROR metadata
The ROR metadata schema and associated values have largely been inherited from GRID, which provided the seed data for ROR. As ROR begins adding and updating records independently from GRID, it will apply its own metadata rules and policies within the existing metadata structure. Over time, ROR will explore changes to the existing data model.

A single organization record is represented by the JSON structure shown below. The [ROR search interface](https://ror.org/search) exposes a subset of the fields in the full schema. Users can submit feedback about which metadata to expose by creating a [feature request](https://github.com/ror-community/ror-roadmap/issues/new?assignees=&labels=feature&template=feature_request.md&title=%5BFEATURE%5D) in the [ror-roadmap](https://github.com/ror-community/ror-roadmap/issues/new/choose) repository. 

# ROR JSON structure
```
{
   "id":"https://ror.org/013cjyk83",
   "name":"PSL Research University",
   "email_address":null,
   "ip_addresses":[
      
   ],
   "established":2010,
   "types":[
      "Education"
   ],
   "relationships":[
      {
         "label":"ESPCI Paris",
         "type":"Child",
         "id":"https://ror.org/03zx86w41"
      },
      {
         "label":"Subcellular Structure and Cellular Dynamics",
         "type":"Child",
         "id":"https://ror.org/04w11tv37"
      },
      {
         "label":"École Pratique des Hautes Études",
         "type":"Child",
         "id":"https://ror.org/046b3cj80"
      }
   ],
   "addresses":[
      {
         "lat":48.854692,
         "lng":2.33781,
         "state":null,
         "state_code":null,
         "city":"Paris",
         "geonames_city":{
            "id":2988507,
            "city":"Paris",
            "geonames_admin1":{
               "name":"Île-de-France",
               "id":3012874,
               "ascii_name":"Ile-de-France",
               "code":"FR.11"
            },
            "geonames_admin2":{
               "name":"Paris",
               "id":2968815,
               "ascii_name":"Paris",
               "code":"FR.11.75"
            },
            "license":{
               "attribution":"Data from geonames.org under a CC-BY 3.0 license",
               "license":"http://creativecommons.org/licenses/by/3.0/"
            },
            "nuts_level1":{
               "name":"ÎLE DE FRANCE",
               "code":"FR1"
            },
            "nuts_level2":{
               "name":"Île de France",
               "code":"FR10"
            },
            "nuts_level3":{
               "name":"Paris",
               "code":"FR101"
            }
         },
         "postcode":null,
         "primary":false,
         "line":null,
         "country_geonames_id":3017382
      }
   ],
   "links":[
      "https://www.psl.eu/en/university"
   ],
   "aliases":[
      "Université PSL"
   ],
   "acronyms":[
      "PSL"
   ],
   "status":"active",
   "wikipedia_url":"https://en.wikipedia.org/wiki/PSL_Research_University",
   "labels":[
      {
         "label":"Université de recherche Paris Sciences et Lettres",
         "iso639":"fr"
      }
   ],
   "country":{
      "country_name":"France",
      "country_code":"FR"
   },
   "external_ids":{
      "ISNI":{
         "preferred":null,
         "all":[
            "0000 0004 1784 3645"
         ]
      },
      "OrgRef":{
         "preferred":null,
         "all":[
            "31274670"
         ]
      },
      "Wikidata":{
         "preferred":null,
         "all":[
            "Q1163431"
         ]
      },
      "GRID":{
         "preferred":"grid.440907.e",
         "all":"grid.440907.e"
      }
   }
}
```

# JSON schema overview
| Field name    | Definition                                        | Type   | Required | Value required | Remarks                                                                                                                                                    |
|---------------|---------------------------------------------------|--------|----------|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id            | Unique ROR ID for the organization                | String | TRUE     | TRUE           |                                                                                                                                                            |
| name          | The primary name of the organization              | String | TRUE     | TRUE           |                                                                                                                                                            |
| email_address | A contact mail address for the organization       | String | FALSE    | FALSE          | Deprecated field - Not actively curating                                                                                                                   |
| ip_addresses  | IP address(es) associated with the organization   | Array  | FALSE    | FALSE          | Deprecated field - Not actively curating                                                                                                                   |
| established   | Year the organization was established (CE)        | Number | TRUE     | FALSE          |                                                                                                                                                            |
| types         | Organization type                                 | Array  | TRUE     | TRUE           | Allowed types: Education, Healthcare, Company, Archive, Nonprofit, Government, Facility, Other                                                             |
| relationships | Related organizations in ROR                      | Array  | TRUE     | FALSE          | Allowed relationship types: Parent, Child, Related, Successor, Predecessor                                                                                                         |
| addresses     | The organization's location                       | Array  | TRUE     | TRUE           |                                                                                                                                                            |
| links         | Official website of the organization              | Array  | TRUE     | FALSE          |                                                                                                                                                            |
| aliases       | Other names the organization is known by          | Array  | TRUE     | FALSE          |                                                                                                                                                            |
| acronyms      | Acronyms or initialisms for the organization name | Array  | TRUE     | FALSE          |                                                                                                                                                            |
| status        | Whether the organization is active or not         | String | TRUE     | TRUE           |   Allowed status: active, inactive, withdrawn |                                                                                                                                                         |
| wikipedia_url | Wikipedia link for the organization               | String | TRUE     | FALSE          |                                                                                                                                                            |
| labels        | Name(s) for the organization in other language(s) | Array  | TRUE     | FALSE          |                                                                                                                                                            |
| country       | Country where organization is located             | Object | TRUE     | TRUE           |                                                                                                                                                            |
| external_ids  | Other identifiers for the organization            | Array  | TRUE     | FALSE          | Allowed external IDs: Crossref Funder ID (FundRef), GRID, ISNI, Wikidata. Other external IDs not actively curated include OrgRef, HESA, UCAS, UKPRN, CNRS. |

# Policies for specific metadata elements
For a full list of metadata elements, see the schema documentation (links forthcoming). 

_`*` indicates a value is required_

## `name`*  
The official name of the organization used for affiliation purposes (this may be different than the organization's legal name).

Only one name can be included in the primary name field. ROR metadata includes additional fields (`alias`, `labels`, `acronym`) for other versions of an organization’s name so that these versions of the name can also be represented in the metadata record and so that the organization can be discoverable in the registry no matter which version of a name is input by a user in searches and API queries.

Historically, GRID defaulted to the the English form for the primary name when an English version was available. ROR supports whatever is preferred by the organization, with the caveat that the primary name can only be rendered using Latin (Roman) characters. 

ROR metadata in all other name fields can support multiple languages and character sets. 

The primary data source for the organization name and formatting thereof is the organization's website.

## `alias` and `labels`  
_Alias_ is used for one or more alternate forms of the organization name that may be used for affiliation purposes but are not considered the primary name according to official organization policy and/or for the purposes of ROR metadata handling. This field may include both current and historical name variants. ROR does not currently identify which aliases are current versus historical (this is something to address in future iterations of the ROR schema). 

_Labels_ displays equivalent versions of the organization name in one or more languages other than that used in the primary name field, with a corresponding language tag based on the two-letter ISO-639 code. 

## `acronym`  
One or more official acronyms or initialisms for the organization, typically consisting of the first letters of the words in the organization name (e.g., UCLA for “University of California, Los Angeles”). 

## `links`  
The primary website of the organization. Only one URL should be associated with the record. 

In the case of websites with translated versions that use a language suffix like “/en”, the generic URL (without the language suffix) is used as long as the website resolves without it. Otherwise, the English version will be used. 

## `types`*    
The type of organization based on a controlled list of categories. An organization always has a type. ROR metadata can support multiple types for a given organization but in most cases, there will just be one type associated with the organization. 

Based on the available information about the organization, curators will use their judgement in determining the appropriate category to assign.

_Allowed types:_
- **Education**: A university or similar institution involved in providing education and educating/employing researchers
- **Healthcare**: A medical care facility such as hospital or medical clinic. Excludes medical colleges/universities, which should be categorized as “Education”.
- **Company**: A private for-profit corporate entity involved in conducting or sponsoring research.
- **Archive**: An organization involved in stewarding research and cultural heritage materials. Includes libraries, museums, and zoos.
- **Nonprofit**: A non-profit and non-governmental organization involved in conducting or funding research.
- **Government**: An organization that is part of or operated by a national or regional government and that conducts or supports research. 
- **Facility**: A specialized facility where research takes place, such as a laboratory or telescope or dedicated research area. 
- **Other**: Use this category for any organization that does not fit the categories above.

## `status`* 
The status of the organization.   

_Allowed statuses:_
- **active**: An organization that is actively producing research outputs.
- **inactive**: An organization that has ceased operation or producing research outputs.
- **withdrawn**: A record that was created in error or determined by the ROR curation team to no longer be in scope for the registry.

A record with a status of inactive or withdrawn may have one or more successor organizations listed in its relationships. Successor relationships indicate that another organization continues the work of an organization that has become inactive or has been withdrawn. Records may likewise indicate predecessor organizations in the case of mergers or other forms of subsumption, but there is no requirement that either successor or predecessor relationships be bidirectional. 

## `addresses` 
Location details for the organization. Location data comes from Geonames.

A city or specified location is required to populate corresponding data from Geonames, such as latitude/longitude coordinates, state/province/region, and country. 

## `external_ids`  
Other identifiers for the organization (if available). 

ROR maps its IDs to the following other identifiers: GRID, Wikidata, ISNI, and Crossref Funder Registry (“Fundref”).

There are additional IDs in the existing ROR metadata that are primarily legacy identifiers. These will not be actively curated in new records, are removed automatically in some forms of updates, and will be removed entirely at some point in the future: OrgRef, UCAS, CNRS, HESA, UKPRN. 

## `relationships`  
One or more organizations that the organization is related to. 

Five types of relations are supported:

- Parent
- Child
- Related
- Successor
- Predecessor

An organization can have multiple relationships but each relationship must be classified as Parent, Child, Related, Predecessor or Successor.

Parent/child relationships are used in ROR when the parent has some kind of supervisory, administrative, or financial control over the child or the child is a constituent entity of the parent (e.g a research facility that is part of one or more universities). The relationship type "related" is used for anything more ambiguous, such as when an organization contributes resources or participates in the activities of another organization, but does not otherwise exercise control over said organization. Successor and predecessor relationships are use to establish continuity between organizations when an organization has ceased operating. Additionally, the successor relationship type is used to redirect from withdrawn records (i.e. records created in error) to those that should be used instead.

### Inverse relationships

Parent, Child and Related types must have corresponding relationships in the related record, _except_ in the case of records with status inactive or withdrawn. For example, if Organization A's record contains a relationship to Organization B with type Parent (and both records have status active), Organization B's record must contain a corresponding relationship to Organization A with type Child. 

Predecessor and Successor types may optionally contain corresponding relationships in the related records, but they are not required. For example, if Organization A becomes inactive and contains a relationship to Organization B with type Successor, Organization A may or may not contain a corresponding relationship to Organization A with type Predecessor.

### Relationships to inactive records

Records with status active cannot contain relationships to records with status inactive or withdrawn, _except_ for relationships with type Predecessor.

Records with status inactive or withdrawn may have relationships to records with status active, for the sake of preserving the record data at the time the record status was changed to inactive or withdrawn. These are not considering current relationships and do not require corresponding relationships in related records.

## `established`  
The year the organization was established, written as four digits (YYYY). 