### Party Data Model

#### JSON Data 

```
{
  "Party": {
    "partyId": "SUP2201",
    "partyTypeId": "PARTY_GROUP"
  },
  "PartyGroup": {
    "partyId": "SUP2201",
    "groupName": "Amcom Fab"
  },
  "PartyRole": {
    "partyId": "SUP2201",
    "roleTypeId": "SUPPLIER"
  },
  "PartyRelationship": {
    "partyIdTo": "SUP2201",
    "partyIdFrom": "Company",
    "roleTypeIdFrom": "ORGANIZATION_ROLE",
    "roleTypeIdTo": "SUPPLIER",
    "fromDate": "2022-07-18 18:40:33.615",
    "partyRelationshipTypeId": "SUPPLIER_REL"
  },
  "PartyStatus": {
    "statusId": "PARTY_ENABLED",
    "partyId": "SUP2201",
    "statusDate": "2021-05-15 17:30:33.715"
  }
}

```

#### Query to insert the data

**Run in exact order to avoid foreing key constraints**


INSERT INTO
PARTY (PARTY_ID, PARTY_TYPE_ID) VALUES( 'SUP2201', 'PARTY_GROUP')
 
INSERT INTO
PARTY_GROUP (PARTY_ID , GROUP_NAME) VALUES( 'SUP2201' , 'Amcom Fab')
 
INSERT INTO PARTY_ROLE( PARTY_ID, ROLE_TYPE_ID)
VALUES ('SUP2201’, ‘SUPPLIER’ ),
('SUP2201', 'BILL_FROM_VENDOR'),
('SUP2201', 'SHIP_FROM_VENDOR')
 
INSERT INTO
PARTY_RELATIONSHIP (PARTY_ID_TO ,PARTY_ID_FROM, ROLE_TYPE_ID_TO, ROLE_TYPE_ID_FROM, FROM_DATE, PARTY_RELATIONSHIP_TYPE_ID) VALUES('SUP2201','Company',
'SUPPLIER', 'ORGANIZATION_ROLE', '2022-07-18 18:40:33.615', 'SUPPLIER_REL')
INSERT INTO
PARTY_STATUS (STATUS_ID, PARTY_ID, STATUS_DATE) VALUES('PARTY_ENABLED', 'SUP2201', '2021-05-15 17:30:33.715')
