# Contents
* [About ROR metadata](#about-ror-metadata)
* [ROR JSON structure](#ror-json-structure)
* [JSON schema overview](#json-schema-overview)
* [Policies for specific metadata elements](#policies-for-specific-metadata-elements)

# About ROR metadata
As of April of 2024, ROR is curating its records in version 2 of the ROR schema. Version 1 of the ROR schema was based on the metadata inherited from ROR's predecessor service, GRID.

A single organization record is represented by the JSON structure shown below. The [ROR search interface](https://ror.org/search) exposes a subset of the fields in the full schema. Users can submit feedback about which metadata to expose by creating a [feature request](https://github.com/ror-community/ror-roadmap/issues/new?assignees=&labels=feature&template=feature_request.md&title=%5BFEATURE%5D) in the [ror-roadmap](https://github.com/ror-community/ror-roadmap/issues/new/choose) repository. 

# ROR JSON structure
```
{
    "admin": {
        "created": {
            "date": "2018-11-14",
            "schema_version": "1.0"
        },
        "last_modified": {
            "date": "2024-02-21",
            "schema_version": "2.0"
        }
    },
    "domains": [],
    "established": 2010,
    "external_ids": [
        {
            "all": [
                "501100009517"
            ],
            "preferred": "501100009517",
            "type": "fundref"
        },
        {
            "all": [
                "grid.440907.e"
            ],
            "preferred": "grid.440907.e",
            "type": "grid"
        },
        {
            "all": [
                "0000 0004 1784 3645"
            ],
            "preferred": null,
            "type": "isni"
        },
        {
            "all": [
                "Q1163431"
            ],
            "preferred": null,
            "type": "wikidata"
        }
    ],
    "id": "https://ror.org/013cjyk83",
    "links": [
        {
            "type": "website",
            "value": "https://psl.eu"
        },
        {
            "type": "wikipedia",
            "value": "https://en.wikipedia.org/wiki/PSL_Research_University"
        }
    ],
    "locations": [
        {
            "geonames_details": {
                "country_code": "FR",
                "country_name": "France",
                "lat": 48.85341,
                "lng": 2.3488,
                "name": "Paris"
            },
            "geonames_id": 2988507
        }
    ],
    "names": [
        {
            "lang": null,
            "types": [
                "acronym"
            ],
            "value": "PSL"
        },
        {
            "lang": null,
            "types": [
                "alias"
            ],
            "value": "PSL Research University"
        },
        {
            "lang": null,
            "types": [
                "alias"
            ],
            "value": "Universit\u00e9 PSL"
        },
        {
            "lang": null,
            "types": [
                "alias"
            ],
            "value": "Universit\u00e9 PSL (Paris Sciences & Lettres)"
        },
        {
            "lang": null,
            "types": [
                "ror_display",
                "label"
            ],
            "value": "Universit\u00e9 Paris Sciences et Lettres"
        },
        {
            "lang": null,
            "types": [
                "alias"
            ],
            "value": "Universit\u00e9 de recherche Paris Sciences et Lettres"
        }
    ],
    "relationships": [
        {
            "label": "ESPCI Paris",
            "type": "child",
            "id": "https://ror.org/03zx86w41"
        },
        {
            "label": "Biologie cellulaire et Cancer",
            "type": "child",
            "id": "https://ror.org/04w11tv37"
        },
        {
            "label": "\u00c9cole Pratique des Hautes \u00c9tudes",
            "type": "child",
            "id": "https://ror.org/046b3cj80"
        },
        {
            "label": "La F\u00e9mis",
            "type": "child",
            "id": "https://ror.org/032q0qd45"
        },
        {
            "label": "Mus\u00e9e Curie",
            "type": "child",
            "id": "https://ror.org/00tf8ca96"
        },
        {
            "label": "Infections Virales et Pathologie Compar\u00e9e",
            "type": "child",
            "id": "https://ror.org/015a85k79"
        },
        {
            "label": "Paris Jourdan Sciences Economiques",
            "type": "child",
            "id": "https://ror.org/03vtagt31"
        },
        {
            "label": "Centre de recherche sur les civilisations de l'Asie orientale",
            "type": "child",
            "id": "https://ror.org/006gzge74"
        },
        {
            "label": "M\u00e9canismes mol\u00e9culaires dans les d\u00e9mences neurod\u00e9g\u00e9n\u00e9ratives",
            "type": "child",
            "id": "https://ror.org/008qs6838"
        },
        {
            "label": "Cancer et g\u00e9nome: Bioinformatique, biostatistiques et \u00e9pid\u00e9miologie des syst\u00e8mes complexes",
            "type": "child",
            "id": "https://ror.org/0095dt357"
        },
        {
            "label": "Cancer, H\u00e9t\u00e9rog\u00e9n\u00e9it\u00e9, Instabilit\u00e9 et Plasticit\u00e9",
            "type": "child",
            "id": "https://ror.org/03t4pc386"
        },
        {
            "label": "G\u00e9n\u00e9tique et biologie du d\u00e9veloppement",
            "type": "child",
            "id": "https://ror.org/01vrz7264"
        },
        {
            "label": "Laboratoire de Neurosciences Cognitives et Computationnelles",
            "type": "child",
            "id": "https://ror.org/01e8w0016"
        },
        {
            "label": "Relais d'information sur les sciences de la cognition",
            "type": "child",
            "id": "https://ror.org/04ved1v49"
        },
        {
            "label": "Laboratoire d'Immunologie et d'Immunoth\u00e9rapie des Cancers",
            "type": "child",
            "id": "https://ror.org/01ds1xe75"
        },
        {
            "label": "Chimie et Biologie de la Cellule",
            "type": "child",
            "id": "https://ror.org/03k37h274"
        },
        {
            "label": "Chimie Biologie Innovation",
            "type": "child",
            "id": "https://ror.org/04bgzse17"
        },
        {
            "label": "Centre d\u2019Archives en Philosophie, Histoire et \u00c9dition des Sciences",
            "type": "child",
            "id": "https://ror.org/03j7mz841"
        },
        {
            "label": "Chimie et Mod\u00e9lisation pour la Biologie du Cancer",
            "type": "child",
            "id": "https://ror.org/02nfq1309"
        },
        {
            "label": "Institut des Mat\u00e9riaux Poreux de Paris",
            "type": "child",
            "id": "https://ror.org/04v668f18"
        },
        {
            "label": "Neuropsychologie et Imagerie de la M\u00e9moire Humaine",
            "type": "child",
            "id": "https://ror.org/04f6tkx67"
        },
        {
            "label": "Physique pour la m\u00e9decine Paris",
            "type": "child",
            "id": "https://ror.org/03y7m8990"
        },
        {
            "label": "F\u00e9d\u00e9ration Francilienne de M\u00e9canique - Mat\u00e9riaux, Structures, Proc\u00e9d\u00e9s",
            "type": "child",
            "id": "https://ror.org/01bbf9m56"
        },
        {
            "label": "PHOTOSYNTHESE",
            "type": "child",
            "id": "https://ror.org/05hb8m595"
        },
        {
            "label": "Couplage Multi-physiques et Multi-\u00e9chelles en m\u00e9canique g\u00e9o-environnemental",
            "type": "child",
            "id": "https://ror.org/01w1erp60"
        },
        {
            "label": "F\u00e9d\u00e9ration de Physico-Chimie Analytique et Biologique",
            "type": "child",
            "id": "https://ror.org/05edayg07"
        },
        {
            "label": "F\u00e9d\u00e9ration de Chimie et Mat\u00e9riaux de Paris-Centre",
            "type": "child",
            "id": "https://ror.org/00mqc8k54"
        },
        {
            "label": "Formation, Innovation, Recherche, Services et Transfert en Temps-Fr\u00e9quence",
            "type": "child",
            "id": "https://ror.org/0557mft23"
        },
        {
            "label": "F\u00e9d\u00e9ration de recherche PLAS@PAR",
            "type": "child",
            "id": "https://ror.org/02rmk5x23"
        },
        {
            "label": "F\u00e9d\u00e9ration Ile de France de recherche sur l'environnement",
            "type": "child",
            "id": "https://ror.org/03qgfy688"
        },
        {
            "label": "Centre Roland Mousnier",
            "type": "child",
            "id": "https://ror.org/01gapzp55"
        },
        {
            "label": "Micropesanteur Fondamentale et Appliqu\u00e9e",
            "type": "child",
            "id": "https://ror.org/05be9p317"
        },
        {
            "label": "Tara Oceans Systems Ecology & Evolution",
            "type": "child",
            "id": "https://ror.org/04fgntk96"
        },
        {
            "label": "GDR NBODY : Probl\u00e8me quantique \u00e0 N corps en chimie et physique",
            "type": "child",
            "id": "https://ror.org/01nrtdp55"
        },
        {
            "label": "F\u00e9d\u00e9ration de Recherche Interactions Fondamentales",
            "type": "child",
            "id": "https://ror.org/03hkqjb05"
        },
        {
            "label": "Replication des chromosomes eucaryotes et ses points de contr\u00f4le",
            "type": "child",
            "id": "https://ror.org/01r19bq53"
        },
        {
            "label": "F\u00e9d\u00e9ration de Recherche sur l'Energie Solaire",
            "type": "child",
            "id": "https://ror.org/0459fdx51"
        },
        {
            "label": "Fondation Sciences math\u00e9matiques de Paris",
            "type": "child",
            "id": "https://ror.org/02zgjrf98"
        },
        {
            "label": "Institut de Chimie Mol\u00e9culaire de Paris : organique, inorganique et biologique",
            "type": "child",
            "id": "https://ror.org/04ef65y11"
        },
        {
            "label": "Microscopie Fonctionnelle du Vivant",
            "type": "child",
            "id": "https://ror.org/01sgwka45"
        },
        {
            "label": "Mines Paris - PSL",
            "type": "child",
            "id": "https://ror.org/04y8cs423"
        },
        {
            "label": "Observatoire de Paris",
            "type": "child",
            "id": "https://ror.org/029nkcm90"
        },
        {
            "label": "Chimie Mol\u00e9culaire, Macromol\u00e9culaire, Mat\u00e9riaux",
            "type": "related",
            "id": "https://ror.org/007sc9r91"
        }
    ],
    "status": "active",
    "types": [
        "education"
    ]
}
```

# JSON schema overview
### Full list of schema v2 fields and subfields

| Field name                              | Type               | Description                                                                                                                                                                                                                                                                                                                                                                                                                      | Allowed values                                                                                           |
| :-------------------------------------- | :----------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| admin                                   | Object             | Container for administrative information about the record                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                          |
| admin.created                           | Object             | Container for administrative information about the creation of the record                                                                                                                                                                                                                                                                                                                                                        |                                                                                                          |
| admin.created.date                      | String             | Date the record was added to ROR                                                                                                                                                                                                                                                                                                                                                                                                 | Date formatted as YYYY-MM-DD                                                                             |
| admin.created.schema_version            | String             | ROR schema version that the record was initially created in                                                                                                                                                                                                                                                                                                                                                                      | 1.0, 2.0                                                                                                 |
| admin.last_modified                     | Object             | Container for administrative information about the last modification to the record                                                                                                                                                                                                                                                                                                                                               |                                                                                                          |
| admin.last_modified.date                | String             | Date the record was last modified in ROR                                                                                                                                                                                                                                                                                                                                                                                         | Date formatted as YYYY-MM-DD                                                                             |
| admin.last_modified.schema_version      | String             | ROR schema version that the record was last modified in                                                                                                                                                                                                                                                                                                                                                                          | 1.0, 2.0                                                                                                 |
| domains                                 | Array (of strings) | Fully-qualified domains that belong to the organization, using the smallest number of labels needed encompass the organization (excluding www). Each domain must be unique within ROR; a given domain cannot be listed in multiple ROR records. Multiple values are allowed, however, values cannot be subdomains of other domains  listed in the same ROR record.                                                               |                                                                                                          |
| established                             | Number             | Year the organization was established (CE)                                                                                                                                                                                                                                                                                                                                                                                       | Date as YYYY                                                                                             |
| external_ids                            | Object             | Container for information about identifiers in other systems ("external identifiers") that are associated with a given organization in ROR                                                                                                                                                                                                                                                                                       |                                                                                                          |
| external_ids.all                        | Array (of strings) | All external identifiers of the type specified in external_ids.type                                                                                                                                                                                                                                                                                                                                                              |                                                                                                          |
| external_ids.preferred                  | String             | Preferred external identifier for the organization of the type specified in external_ids.type                                                                                                                                                                                                                                                                                                                                    |                                                                                                          |
| external_ids.type                       | String             | Identifier system that the identifiers in external_ids.all and external_ids.preferred belong to. Supported systems are [Crossref Open Funder Registry](https://www.crossref.org/services/funder-registry) (formerly FundRef), [GRID](https://grid.ac/) (deprecated, but currently supported in ROR for records included in ROR seed data supplied by GRID), [ISNI](https://isni.org/) and [Wikidata](https://www.wikidata.org/). | fundref, grid, isni, wikidata                                                                            |
| id                                      | String             | Unique ROR ID for the organization                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                          |
| links                                   | Object             | Container for information about URLs related to the organization                                                                                                                                                                                                                                                                                                                                                                 |                                                                                                          |
| links.type                              | String             | Type of link listed in links.value                                                                                                                                                                                                                                                                                                                                                                                               | website, wikipedia                                                                                       |
| links.value                             | String             | URL of a link related to the organization                                                                                                                                                                                                                                                                                                                                                                                        | Valid URI, according to [IETF RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986)                   |
| locations                               | Object             | Container for location information                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                          |
| locations.geonames_details              | Object             | Container for details derived from the [Geonames](https://www.geonames.org/) record for the Geonames ID in locations.geonames_id                                                                                                                                                                                                                                                                                                 |                                                                                                          |
| locations.geonames_details.country_code | String             | ISO 3166-2 code for the country that the organization is located in, from the [Geonames](https://www.geonames.org/) record for the Geonames ID in locations.geonames_id                                                                                                                                                                                                                                                          | Valid 2-character [ISO 3166](https://www.iso.org/iso-3166-country-codes.html)-2 country code (uppercase) |
| locations.geonames_details.lat          | Number             | Latitude of the location identified in locations.geonames_id, from the [Geonames](https://www.geonames.org/) record for that Geonames ID                                                                                                                                                                                                                                                                                         |                                                                                                          |
| locations.geonames_details.lng          | Number             | Longitude of the location identified in locations.geonames_id, from the [Geonames](https://www.geonames.org/) record for that Geonames ID                                                                                                                                                                                                                                                                                        |                                                                                                          |
| locations.geonames.name                 | String             | Name of the location identified in locations.geonames_id, from the [Geonames](https://www.geonames.org/) record for that Geonames ID.                                                                                                                                                                                                                                                                                            |                                                                                                          |
| locations.geonames_id                   | Integer            | [Geonames](https://www.geonames.org/) ID for the city or most granular administrative region that the organization is located in. For most records, this ID represents a city, but for organizations not located in a city, the value in this field is ID of the most granular administrative region for the location available in Geonames.                                                                                     | Valid [Geonames](https://www.geonames.org/) ID                                                           |
| names                                   | Object             | Container for name information                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                          |
| names.lang                              | String             | ISO 639-1 language code that identifies the language of a value in names.value. May be used with any name type(s).                                                                                                                                                                                                                                                                                                               | Valid 2-character [ISO 639](https://www.iso.org/iso-639-language-codes.html)-1 language code (lowercase) |
| names.types                             | Array (of strings) | The type(s) associated with the name contained in names.value. Each name must have at least 1 type, and exactly 1 name must have ror_display in its types. Each name can have multiple types, for example ror_display and label.                                                                                                                                                                                                 | acronym, alias, label, ror_display                                                                       |
| names.value                             | String             | Name that the organization is (or was) known by, which may be a current official name, former name, alias, acronym, etc.                                                                                                                                                                                                                                                                                                         |                                                                                                          |
| relationships                           | Object             | Container for relationship information                                                                                                                                                                                                                                                                                                                                                                                           |                                                                                                          |
| relationships.id                        | String             | Unique ROR ID of another organization which is related to the organization                                                                                                                                                                                                                                                                                                                                                       |                                                                                                          |
| relationships.label                     | String             | Name of another organization identified in relationships.id, which is related to the organization                                                                                                                                                                                                                                                                                                                                |                                                                                                          |
| relationships.type                      | String             | Type of relationship between the organization and another organization identified in relationships.id                                                                                                                                                                                                                                                                                                                            | child, parent, related, successor, predecessor                                                           |
| status                                  | String             | Whether the organization is active or not                                                                                                                                                                                                                                                                                                                                                                                        | active, inactive, withdrawn                                                                              |
| types                                   | Array (of strings) | Organization type(s). Allowed types: Education, Healthcare, Company, Archive, Nonprofit, Government, Facility, Funder, Other                                                                                                                                                                                                                                                                                                     | archive, company, education, facility, funder, government, healthcare, other                             |

# Policies for specific metadata elements

_`*` indicates a value is required_

## `names.types.ror_display`*  
The official name of the organization used for affiliation purposes (this may be different than the organization's legal name).

Only one name can be included in the as the `ror_display` value. ROR metadata includes additional fields (`names.types.alias`, `names.types.labels`, `names.types.acronym`) for other versions of an organization’s name so that these versions of the name can also be represented in the metadata record and so that the organization can be discoverable in the registry no matter which version of a name is input by a user in searches and API queries. 

Historically, GRID defaulted to the the English form for the primary name when an English version was available. ROR supports whatever is preferred by the organization, with the caveat that the primary name can only be rendered using Latin (Roman) characters. 

ROR metadata in all other name fields can support multiple languages and character sets. 

The primary data source for the organization name and formatting thereof is the organization's website.

For a company, the `ror_display` value is the name with the country in parentheses, for example `Company Name (United States)`. Add the same value as a `label`. Add the name without the country as a `label` only if the company has no parent.

## `names.types.alias` and `names.types.label`  
`names.types.alias` values are used for one or more alternate forms of the organization name that may be used for affiliation purposes but are not considered the primary name according to official organization policy and/or for the purposes of ROR metadata handling. This field may include both current and historical name variants. ROR does not currently identify which aliases are current versus historical (this is something we may address in future iterations of the ROR schema).

`names.types.label` values are equivalent versions of the organization name in one or more languages other than that used as the `ror_display` name.

Each name value occurs one time across `ror_display`, `alias`, `label` and `acronym`. The only exception is the `ror_display` value. It is also a `label`. Compare values without regard to letter case. Remove an alias that is different from another name only in letter case.

## `names.types.acronym`  
One or more official acronyms or initialisms for the organization, typically consisting of the first letters of the words in the organization name (e.g., UCLA for “University of California, Los Angeles”). Anything which includes a part of the name (e.g. UC Los Angeles) or is otherwise an abbreviated form should be listed as names.types.alias` instead.

## `links.website`  
The primary website of the organization. Only one URL should be associated with the record. 

In the case of websites with translated versions that use a language suffix like “/en”, the generic URL (without the language suffix) is used as long as the website resolves without it.

Use a website only if it loads the organization's own site. Do not add dead links, parked domains or social media pages.

## `domains`
A domain belongs only to the organization whose website is at that host. A subunit does not use the domain of its parent. Leave the field empty if the website is a path under another host, or if another record already has the domain.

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
- **Funder**: An organization that funds research or provides in kinds support. 
- **Other**: Use this category for any organization that does not fit the categories above.

## `status`* 
The status of the organization.   

_Allowed statuses:_
- **active**: An organization that is actively producing research outputs.
- **inactive**: An organization that has ceased operation or producing research outputs.
- **withdrawn**: A record that was created in error or determined by the ROR curation team to no longer be in scope for the registry.

A record with a status of inactive or withdrawn may have one or more successor organizations listed in its relationships. Successor relationships indicate that another organization continues the work of an organization that has become inactive or has been withdrawn. Records may likewise indicate predecessor organizations in the case of mergers or other forms of subsumption, but there is no requirement that either successor or predecessor relationships be bidirectional. 

If two records describe the same organization, keep the older record. Change the newer record to `withdrawn` and add the older record as its successor. The older record usually has the external IDs and more use in the literature.

If a new request matches a `withdrawn` record of the same organization, change that record back to `active` and update it. Do not create a new record.

## `locations.geonames_id`* 
A city or specified location is required to populate corresponding data from Geonames, such as latitude/longitude coordinates, state/province/region, and country.


### Multiple locations

While version 2 of the ROR schema supports multiple locations, additional locations should only be added where the organization fully exists in more than one location. Offices, satellite campuses, or facilities that are otherwise constituent to, but located separately from, the organization do not warrant inclusion of additional location values. 

## `external_ids`  
Other identifiers for the organization (if available). 

ROR maps its IDs to the following other identifiers: GRID, Wikidata, ISNI, and Crossref Funder Registry (“fundref”).

There are additional IDs in the existing v1 metadata that are primarily legacy identifiers. These will not be actively curated in new records, are removed automatically when a record is updated, and are removed entirely in version 2 of the ROR schema: OrgRef, UCAS, CNRS, HESA, UKPRN. 

Add a new Funder ID to `fundref.all`. Set `fundref.preferred` only if the record has no preferred value. If a funder merged into another organization, put its Funder ID on the inactive predecessor record, not on the successor.

## `relationships`  
One or more organizations that the organization is related to. 

Five types of relations are supported:

- Parent
- Child
- Related
- Successor
- Predecessor

An organization can have multiple relationships but each relationship must be classified as Parent, Child, Related, Predecessor or Successor.

### Relationship types

Parent/child relationships indicate a relationship where the parent exercises control (supervisory, administrative, or financial) over the child, or the child is a component of the parent entity, like a research center within a university. The "related" relationship type denotes less defined connections, such as resource sharing or participation without direct control. Successor and predecessor relationships track organizational continuity and used when an entity ceases operations or to redirect from erroneous records to correct ones.

### Inverse relationships

Parent, Child and Related types must have corresponding relationships in the related record, _except_ in the case of records with status inactive or withdrawn. For example, if Organization A's record contains a relationship to Organization B with type Parent (and both records have status active), Organization B's record must contain a corresponding relationship to Organization A with type Child. 

Predecessor and Successor types may optionally contain corresponding relationships in the related records, but they are not required. For example, if Organization A becomes inactive and contains a relationship to Organization B with type Successor, Organization A may or may not contain a corresponding relationship to Organization A with type Predecessor.

### Relationships to inactive records

Records with status active cannot contain relationships to records with status inactive or withdrawn, _except_ for relationships with type Predecessor.

Records with status inactive or withdrawn may have relationships to records with status active, for the sake of preserving the record data at the time the record status was changed to inactive or withdrawn. These are not considering current relationships and do not require corresponding relationships in related records.