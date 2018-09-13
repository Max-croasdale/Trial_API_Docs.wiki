## Endpoints

| Method | Url | Desription | Content-Type | Returns |

| Method | Url | Description | Content-Type | Returns |

| Get | /bifrost/beneficiaries/{partyId} | List Beneficiaries of {partyId} | Content-Type | List<Beneficiary> |
| Get | /bifrost/beneficiaries/details/{beneficiaryId} | Get Beneficiary with details that match {beneficiaryId} | Content-Type | List<Beneficiary> |
| POST | /bifrost/beneficiaries/{partyId} | Add new beneficiary to {partyId} | Content-Type | List<Beneficiary> |
| PUT | /bifrost/beneficiaries/{beneficiaryId} | Update beneficiary that matches {beneficiaryId} | Content-Type | List<Beneficiary> |

## Error responses

| Code | Name | Description |
| 200 | OK | Successful request |
| 204 | NO_CONTENT | Successful request but 0 results from topology |
| 403 | FORBIDDEN | Security failure |
| 404 | NOT_FOUND | Not found |
| 408 | REQUEST_TIMEOUT | Request failed due to no response from topology |
| 500 | INTERNAL_SERVER_ERROR | Other exceptions |
| 503 | SERVICE_UNAVAILABLE | API unavailable |

## Port
xxxx

## BeneficiaryType Definition and Example
link

## Transaction log

## Examples in SID environment

| List Beneficiary of party |
| URL: 10.1.0.74:8787/bifrost/beneficiaries/Associated_Party_ID-1 |
| TYPE: GET |

| Get Beneficiary Details |
| URL: 10.1.0.74:8787/bifrost/beneficiaries/details/Beneficiary_Id-1
| TYPE: GET |

| Insert Beneficiary |
| URL: 10.1.0.74:8787/bifrost/beneficiaries/partyId-1 |
| TYPE: POST |
| CONTENT-TYPE: APPLICATION/JSON |
| { |
|  "firsName": "FirstName1", |
|  "lastName": "LastName1" |
|} |

| Update Instruction |
| URL: 10.1.0.74:8787/bifrost/beneficiaries/beneficiaryId-1 |
| TYPE: PUT |
| CONTENT-TYPE: APPLICATION/JSON |
| { |
|   "associatedPartyID" : "partyId-1", |
|   "firsName": "FirstName1", |
|   "lastName": "LastName1" |
| } |

## Toplogies and Topics

yggdrasil-beneficiary-read
yggdrasil-beneficiary-write

## Zeplin (Internal IP)

link

## Swagger (Internal IP)