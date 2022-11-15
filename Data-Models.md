# Data Models

## Party Data Model

### Party Json Data 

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

### Query to insert the data

**Run in exact order to avoid foreing key constraints**

``` sql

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
```

## Contact Mech

### Contact Json Data

**ContactMech for primary address.**

```

{
  "ContactMech": {
    "contactMechId": "SUP_CONT2201",
    "contactMechTypeId": "POSTAL_ADDRESS"
  },
  "PostalAddress": {
    "contactMechId": "SUP_CONT2201",
    "address1": "40, Sarafa, Indore",
    "city": "Indore",
    "postalCode": "452001",
    "countryGeoId": "IND",
    "stateProvinceGeoId": "IN-MP"
  },
  "PartyContactMech": {
    "partyId": "SUP2201",
    "contactMechId": "SUP_CONT2201",
    "fromDate": "2022-07-18 18:40:33.615"
  },
  "PartyContactMechPurpose": {
    "partyId": "SUP2201",
    "contactMechId": "SUP_CONT2201",
    "contactMechPurposeTypeId": "PRIMARY_LOCATION",
    "fromDate": "2022-07-18 18:40:33.615"
  }
}
```

**ContactMech for primary phone.**

```
{
  "ContactMech": {
    "contactMechId": "SUP_CONT1002",
    "contactMechTypeId": "TELECOM_NUMBER"
  },
  "TelecomNumber": {
    "contactMechId": "SUP_CONT1002",
    "countryCode": "91",
    "contactNumber": "09999999999"
  },
  "PartyContactMech": {
    "partyId": "SUP2201",
    "contactMechId": "SUP_CONT1002",
    "fromDate": "2022-07-18 18:40:33.615"
  },
  "PartyContactMechPurpose": {
    "partyId": "SUP2201",
    "contactMechId": "SUP_CONT1002",
    "contactMechPurposeTypeId": "PRIMARY_PHONE",
    "fromDate": "2022-07-18 18:40:33.615"
  }
}
```

**ContactMech for primary email.**

```
{
  "ContactMech": {
    "contactMechId": "SUP_CONT1003",
    "contactMechTypeId": "EMAIL_ADDRESS",
    "infoString": "amcomfab@gmail.com"
  },
  "PartyContactMech": {
    "partyId": "SUP2201",
    "contactMechId": "SUP_CONT1003",
    "fromDate": "2022-07-18 18:40:33.615"
  },
  "PartyContactMechPurpose": {
    "partyId": "SUP2201",
    "contactMechId": "SUP_CONT1003",
    "contactMechPurposeTypeId": "PRIMARY_EMAIL",
    "fromDate": "2022-07-18 18:40:33.615"
  }
}

```

### INSERT queries for Contact Mech

**ContactMech for primary address.**

``` sql

INSERT INTO
CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES('SUP_CONT2201', 'POSTAL_ADDRESS')
 
INSERT INTO
POSTAL_ADDRESS (CONTACT_MECH_ID, ADDRESS1, CITY, POSTAL_CODE, COUNTY_GEO_ID, STATE_PROVINCE_GEO_ID)
VALUES('SUP_CONT2201', '40, Sarafa, Indore', 'Indore', '452001', 'IND', 'IN-MP')
 
INSERT INTO
PARTY_CONTACT_MECH (CONTACT_MECH_ID, PARTY_ID, FROM_DATE)
VALUES('SUP_CONT2201', 'SUP2201', '2022-07-18 18:40:33.615')
 
INSERT INTO
PARTY_CONTACT_MECH_PURPOSE(CONTACT_MECH_ID, PARTY_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES('SUP_CONT2201', 'SUP2201', 'PRIMARY_LOCATION', '2022-07-18 18:40:33.615')
ContactMech for primary phone.
 
INSERT INTO
CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES('SUP_CONT1002', 'TELECOM_NUMBER')
 
INSERT INTO
TELECOM_NUMBER (CONTACT_MECH_ID, COUNTRY_CODE, CONTACT_NUMBER) VALUES('SUP_CONT1002', '91', '09999999999')
 
INSERT INTO
PARTY_CONTACT_MECH (CONTACT_MECH_ID, PARTY_ID, FROM_DATE)
VALUES('SUP_CONT1002', 'SUP2201', '2022-07-18 18:40:33.615')
 
INSERT INTO
PARTY_CONTACT_MECH_PURPOSE(CONTACT_MECH_ID, PARTY_ID,CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES('SUP_CONT1002', 'SUP2201', 'PRIMARY_PHONE', '2022-07-18 18:40:33.615')
```

**ContactMech for primary email.**

``` sql
INSERT INTO
CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID, INFO_STRING) VALUES('SUP_CONT1003', 'EMAIL_ADDRESS', 'amcomfab@gmail.com')
 
INSERT INTO
PARTY_CONTACT_MECH (CONTACT_MECH_ID, PARTY_ID, FROM_DATE)
VALUES('SUP_CONT1003', 'SUP2201', '2022-07-18 18:40:33.615'),
 
INSERT INTO
PARTY_CONTACT_MECH_PURPOSE(CONTACT_MECH_ID, PARTY_ID,CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES('SUP_CONT1003', 'SUP2201', 'PRIMARY_EMAIL', '2022-07-18 18:40:33.615')
```

