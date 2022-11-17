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
 
INSERT INTO 
PARTY_ROLE( PARTY_ID, ROLE_TYPE_ID)
VALUES ('SUP2201’, ‘SUPPLIER’ ),
('SUP2201', 'BILL_FROM_VENDOR'),
('SUP2201', 'SHIP_FROM_VENDOR')
 
INSERT INTO
PARTY_RELATIONSHIP (PARTY_ID_TO ,PARTY_ID_FROM, ROLE_TYPE_ID_TO, ROLE_TYPE_ID_FROM, FROM_DATE, PARTY_RELATIONSHIP_TYPE_ID) VALUES('SUP2201','Company',
'SUPPLIER', 'ORGANIZATION_ROLE', '2022-07-18 18:40:33.615', 'SUPPLIER_REL')
INSERT INTO
PARTY_STATUS (STATUS_ID, PARTY_ID, STATUS_DATE) VALUES('PARTY_ENABLED', 'SUP2201', '2021-05-15 17:30:33.715')
```
### SELECT Queries

``` sql
SELECT PARTY_ID, PARTY_TYPE_ID
FROM PARTY
WHERE PARTY_ID = 'SUP2201'
 
SELECT PARTY_ID, GROUP_NAME
FROM PARTY_GROUP
WHERE PARTY_ID = 'SUP2201'
 
SELECT PARTY_ID_TO, PARTY_ID_FROM, ROLE_TYPE_ID_TO, ROLE_TYPE_ID_FROM, FROM_DATE
FROM PARTY_RELATIONSHIP
WHERE PARTY_ID_TO = 'SUP2201'
 
SELECT STATUS_ID, PARTY_ID, STATUS_DATE
FROM PARTY_STATUS
WHERE PARTY_ID = 'SUP2201'

```
## Order Data Model

#### Order Json data
```
{
  "OrderHeader": {
    "orderId": "ORDER_2201",
    "orderTypeId": "PURCHASE_ORDER",
    "orderName": "Demo Purchase Order",
    "orderDate": "2022-6-09 14:37:06.022",
    "entryDate": "2022-6-09 14:37:06.022",
    "statusId": "ORDER_CREATED",
    "createdBy": "admin",
    "currencyUom": "USD",
    "remainingSubTotal": "10000.00",
    "grandTotal": "10000.00"
  },
  "OrderItem": {
    "orderItems": [
      {
        "orderId": "ITEM_2201",
        "orderItemSeqId": "00001",
        "orderItemTypeId": "PRODUCT_ORDER_ITEM",
        "productId": "PROD_SHIRT_O4_BLUE_L",
        "isPromo": "N",
        "quantity": "10.0000",
        "statusId": "ITEM_CREATED"
      }
    ]
  },
  "OrderRole": {
    "OrderRoles": [
      {
        "orderId": "ORDER_2201",
        "partyId": "Company",
        "roleTypeId": "BILL_TO_CUSTOMER"
      },
      {
        "orderId": "ORDER_2201",
        "partyId": "SUP2201",
        "roleTypeId": "BILL_FROM_VENDOR"
      },
      {
        "orderId": "ORDER_2201",
        "partyId": "SUP2201",
        "roleTypeId": "SHIP_FROM_VENDOR"
      }
    ]
  },
  "OrderContactMech": {
    "OrderContactMechs": [
      {
        "orderId": "ORDER_2201",
        "contactMechPurposeTypeId": "BILLING_LOCATION",
        "contactMechId": "9000"
      },
      {
        "orderId": "ORDER_2201",
        "contactMechPurposeTypeId": "SHIPPING_LOCATION",
        "contactMechId": "FACILITY_CONT_1009"
      },
      {
        "orderId": "ORDER_2201",
        "contactMechPurposeTypeId": "PUR_RET_LOCATION",
        "contactMechId": "SUP_CONT2201"
      }
    ]
  },
  "OrderItemShipGroup": {
    "orderId": "ORDER_2201",
    "shipGroupSeqId": "00001",
    "carrierPartyId": "_NA_",
    "carrierRoleTypeId": "CARRIER",
    "contactMechId": "9200",
    "maySplit": "N",
    "isGift": "N"
  },
  "OrderItemShipGroupAssoc": {
    "OrderItemShipGroupAssoc": [
      {
        "orderId": "ORDER_2201",
        "orderItemSeqId": "00001",
        "shipGroupSeqId": "00001",
        "quantity": "10.0"
      }
    ]
  },
  "OrderStatus": {
    "OrderStatusList": [
      {
        "orderStatusId": "OS_2201",
        "statusId": "ORDER_CREATED",
        "orderId": "ORDER_2201",
        "statusDatetime": "2022-6-09 14:37:06.022",
        "statusUserLogin": "admin"
      },
      {
        "orderStatusId": "OS_1002",
        "statusId": "ITEM_CREATED",
        "orderId": "ORDER_2201",
        "orderItemSeqId": "00001",
        "statusDatetime": "2022-6-09 14:37:06.022",
        "statusUserLogin": "admin"
      },
      {
        "orderStatusId": "OS_1003",
        "statusId": "ITEM_CREATED",
        "orderId": "ORDER_2201",
        "orderItemSeqId": "00002",
        "statusDatetime": "2022-6-09 14:37:06.022",
        "statusUserLogin": "admin"
      }
    ]
  },
  "Shipment": {
    "shipmentId": "SHIP_2201",
    "shipmentTypeId": "PURCHASE_SHIPMENT",
    "statusId": "PURCH_SHIP_CREATED",
    "primaryOrderId": "ORDER_2201",
    "primaryShipGroupSeqId": "00001",
    "estimatedShipCost": "500.00",
    "originContactMechId": "SUP_CONT2201",
    "destinationFacilityId": "WebStoreWarehouse",
    "destinationContactMechId": "9200",
    "destinationTelecomNumberId": "9201",
    "partyIdTo": "Company",
    "partyIdFrom": "SUP2201",
    "createdDate": "2022-6-09 14:37:06.022"
  },
  "ShipmentItem": {
    "ShipmentItem": [
      {
        "shipmentId": "SHIP_2201",
        "shipmentItemSeqId": "00001",
        "productId": "PROD_SHIRT_O4_BLUE_L",
        "quantity": "10.00"
      }
    ]
  },
  "InventoryItem": {
    "InventoryItems": [
      {
        "inventoryItemId": "INV_2201",
        "inventoryItemTypeId": "NON_SERIAL_INV_ITEM",
        "productId": "PROD_SHIRT_O4_BLUE_L",
        "ownerPartyId": "Company",
        "datetimeReceived": "2022-06-06 13:27:07.024",
        "facilityId": "WebStoreWarehouse",
        "quantityOnHandTotal": "10.00",
        "availableToPromiseTotal": "10.00",
        "accountingQuantityTotal": "10.00",
        "currencyUomId": "USD"
      }
    ]
  },
  "OrderShipment": {
    "OrderShipments": [
      {
        "orderId": "ORDER_2201",
        "orderItemSeqId": "00001",
        "shipmentId": "SHIP_2201",
        "shipmentItemSeqId": "00001",
        "quantity": "10.00",
        "shipGroupSeqId": "00001"
      }
    ]
  },
  "ShipmentReceipt": {
    "ShipmentReceipt": [
      {
        "receiptId": "RECEIPT_2201",
        "inventoryItemId": "NV_2201",
        "productId": "JEANS_04_BLUE_M",
        "shipmentId": "SHIP_2201",
        "shipmentItemSeqId": "00001",
        "orderId": "ORDER_2201",
        "orderItemSeqId": "00002",
        "quantityAccepted": "10.00",
        "datetimeReceived": "2022-06-06 13:27:07.024"
      }
    ]
  },
  "Invoice": {
    "invoiceId": "INV_2201",
    "invoiceTypeId": "PURCHASE_INVOICE",
    "partyIdFrom": "",
    "partyId": "Company",
    "statusId": "INVOICE_PAID",
    "invoiceDate": "2022-06-06 13:27:07.024",
    "paidDate": "2022-06-07 13:27:07.024",
    "currencyUomId": "USD"
  },
  "InvoiceItem": {
    "InvoiceItems": [
      {
        "invoiceId": "INV_2201",
        "invoiceItemSeqId": "00001",
        "invoiceItemTypeId": "INV_FPROD_ITEM",
        "overrideGlAccountId": "224153",
        "productId": "PROD_SHIRT_O4_BLUE_L",
        "parentInvoiceId": "INV_2201",
        "parentInvoiceItemSeqId": "00001",
        "quantity": "10.00",
        "amount": "7500.00"
      }
    ]
  },
  "OrderItemBilling": {
    "OrderItemBillings": [
      {
        "orderId": "ORDER_2201",
        "orderItemSeqId": "00001",
        "invoiceId": "INV_2201",
        "invoiceItemSeqId": "00001",
        "itemIssuanceId": "",
        "shipmentReceiptId": "RECEIPT_2201",
        "quantity": "10.00",
        "amount": "7500.00"
      }
    ]
  }
}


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

### Query to insert the data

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
```
**ContactMech for primary phone.**

``` sql
 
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
### SELECT Queries

``` sql
ContactMech for primary address.
SELECT CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID
FROM CONTACT_MECH
WHERE CONTACT_MECH_ID = 'SUP_CONT2201'
 
SELECT CONTACT_MECH_ID, ADDRESS1, CITY, POSTAL_CODE, COUNTY_GEO_ID, STATE_PROVINCE_GEO_ID
FROM POSTAL_ADDRESS
WHERE CONTACT_MECH_ID = 'SUP_CONT2201'
 
SELECT CONTACT_MECH_ID, PARTY_ID, FROM_DATE
FROM PARTY_CONTACT_MECH
WHERE CONTACT_MECH_ID = 'SUP_CONT2201'
AND PARTY_ID = 'SUP2201'
 
SELECT CONTACT_MECH_ID, PARTY_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE
FROM PARTY_CONTACT_MECH_PURPOSE
WHERE CONTACT_MECH_ID = 'SUP_CONT2201'
AND PARTY_ID = 'SUP2201'
 ``` 

**ContactMech for primary phone.**

``` sql

SELECT CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID
FROM CONTACT_MECH
WHERE CONTACT_MECH_ID = 'SUP_CONT1002'
 
SELECT CONTACT_MECH_ID, COUNTRY_CODE, CONTACT_NUMBER
FROM TELECOM_NUMBER
WHERE CONTACT_MECH_ID = 'SUP_CONT1002'
 
SELECT CONTACT_MECH_ID, PARTY_ID, FROM_DATE
FROM PARTY_CONTACT_MECH
WHERE CONTACT_MECH_ID = 'SUP_CONT1002'
AND PARTY_ID = 'SUP2201'
 
SELECT CONTACT_MECH_ID, PARTY_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE
FROM PARTY_CONTACT_MECH_PURPOSE
WHERE CONTACT_MECH_ID = 'SUP_CONT1002'
AND PARTY_ID = 'SUP2201'
```
 
**ContactMech for primary email.**

``` sql
SELECT CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID, INFO_STRING
FROM CONTACT_MECH
WHERE CONTACT_MECH_ID = 'SUP_CONT1003'
 
SELECT CONTACT_MECH_ID, PARTY_ID, FROM_DATE
FROM PARTY_CONTACT_MECH
WHERE CONTACT_MECH_ID = 'SUP_CONT1003'
AND PARTY_ID = 'SUP2201'
 
SELECT CONTACT_MECH_ID, PARTY_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE
FROM PARTY_CONTACT_MECH_PURPOSE
WHERE CONTACT_MECH_ID = 'SUP_CONT1003'
AND PARTY_ID = 'SUP2201'
 
```
