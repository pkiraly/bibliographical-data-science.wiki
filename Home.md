Welcome to the bibliographical-data-science wiki!

# Metadata elements in the three datasets

|   | type | repec-meta-20171017 | arxiv-meta-20171017 | epmc-meta-20171017 |
| - | - | ------------------: | ------------------: | -----------------: |
| # of records | | 209 701 | 462 468 | 858 736 |
| /abstract | String | 115 838 | 437 737 | 0 |
| /affiliations[]/address | String | 54 742 | 319 513 | 732 817 |
| /affiliations[]/countrycode | String | 35 136 | 296 616 | 737 286 |
| /affiliations[]/countryname | String | 36 977 | 302 569 | 749 388 |
| /affiliations[]/organization | String | 108 169 | 366 572 | 805 139 |
| /affiliations[]/rawtext | String | 109 554 | 367 442| 805 258 |
| /authors[]/affiliationpositions[] | Long | 85 164 | 310 382 | 752 616 |
| /authors[]/authorfullname | String | 156 222 | 381 237 | 831 458 |
| /externalidentifiers/accession | String | 0 | 0 | 21 |
| /externalidentifiers/art-access-id | String | 0 | 0 | 6 512 |
| /externalidentifiers/coden | String | 0 | 0 | 13 727 |
| /externalidentifiers/doi | String | 2 966 | 5 414 | 759 742 |
| /externalidentifiers/hindawi-id | String | 75 | 28 | 0 |
| /externalidentifiers/knolid | String | 0 | 0 | 102 |
| /externalidentifiers/manuscript | String | 0 | 0 | 8 947 |
| /externalidentifiers/medline | String | 0 | 0 | 59 |
| /externalidentifiers/other | String | 0 | 0 | 4 853 |
| /externalidentifiers/pii | String | 0 | 0 | 62 953 |
| /externalidentifiers/pmc-scan | String | 0 | 0 | 19 759 |
| /externalidentifiers/pmcid | String | 0 | 0 | 858 736 |
| /externalidentifiers/pmid | String | 0 | 0 | 280 598 |
| /externalidentifiers/publisher-id | String | 0 | 0 | 599 037 |
| /externalidentifiers/publisher-manuscript | String | 0 | 0 | 935 |
| /externalidentifiers/sici | String | 0 | 0 | 1 698 |
| /externalidentifiers/urn | String | 53 | 52 | 0 |
| /id | String | 209 701 | 462 468 | 858 736 |
| /issue | String | 74 856 | 92 402 | 0 |
| /journal | String | 66 377 | 99 099 | 858 736 |
| /keywords[] | String | 35 501 | 76 291 | 0 |
| /pages/end | String | 111 009 | 74 464 | 515 015 |
| /pages/start | String | 111 009 | 74 464 | 515 079 |
| /references[]/basicmetadata/authors[] | String | 143 292 | 408 200 | 654 137 |
| /references[]/basicmetadata/externalids/accession | String | 0 | 0 | 1 |
| /references[]/basicmetadata/externalids/arxiv | String | 0 | 0 | 2 |
| /references[]/basicmetadata/externalids/coden | String | 0 | 0 | 50 |
| /references[]/basicmetadata/externalids/doi | String | 0 | 0 | 193 997 |
| /references[]/basicmetadata/externalids/isbn | String | 0 | 0 | 1 |
| /references[]/basicmetadata/externalids/medline | String | 0 | 0 | 1 197 |
| /references[]/basicmetadata/externalids/other | String | 0 | 0 | 23 425 |
| /references[]/basicmetadata/externalids/pii | String | 0 | 0 | 124 |
| /references[]/basicmetadata/externalids/pmcid | String | 0 | 0 | 63 |
| /references[]/basicmetadata/externalids/pmid | String | 0 | 0 | 525 108 |
| /references[]/basicmetadata/externalids/publisher-id | String | 0 | 0 | 846 |
| /references[]/basicmetadata/issue | String | 31 392 | 129 756 | 135 737 |
| /references[]/basicmetadata/pages/end | String | 83 583 | 193 695 | 592 521 |
| /references[]/basicmetadata/pages/start | String | 83 583 | 193 695 | 644 434 |
| /references[]/basicmetadata/source | String | 99 065 | 282 140 | 697 613 |
| /references[]/basicmetadata/title | String | 135 621 | 216 158 | 649 666 |
| /references[]/basicmetadata/volume | String | 82 706 | 282 152 | 628 124 |
| /references[]/basicmetadata/year | String | 141 925 | 377 222 | 706 224 |
| /references[]/position | Long | 167 902 | 438 265 | 753 914 |
| /references[]/text | String | 167 902 | 438 265 | 753 914 |
| /title | String | 179 486 | 417 816 | 0 |
| /volume | String | 67491 | 103 699 | 0 |
| /year | String | 140149 | 137 469 | 0 |

# Checking Crossref for DOI:

## via browser:

http://search.crossref.org/dois?q=[doi]

## via API:
```
curl -i -H "Accept: application/rdf+xml" http://data.crossref.org/[doi]
```

