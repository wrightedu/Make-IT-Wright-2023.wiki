# DSCSA Warehouse Aggregation from each to pallet

## Background 

Real Rx Distributors, Inc is a pharmaceutical distributor in Kalamazoo, MI.  They are filling a purchase order PO 8451 from Stay Well Hospital.  Real Rx Distributors adheres to the Drug Supply Chain Security Act (DSCSA) and will pack the cases with the lot code, expr date and serial number.   The PO has 2 line items– 10 cases of Example Drug and 10 cases of Miracle Drug.  Miracle Drug is stored at ???

Our distributor is at 740 Forest St, Kalamazoo, MI.  Our distributor is a member of GS1 US and uses their company prefix to assign globally unique numbers to their business locations, they inventory the products they distribute under the manufacturer GTIN.  

[Download more information](https://www.gs1us.org/documents?Command=Core_Download&EntryId=1470) 

## Data

First Name | Bob
-- | --
Last Name | Green
Street   Address | 740 Forest St
City | Kalamazoo
State | MI
Zip | 49007
Phone | 123-999-1234
Email | bobgreen@example.com
Company   Prefix GS1US | 0850020317
Business Location   GLN | 0850020317912
Dock GLN | 0850020317929
Current SSCC number | 085002031790000012
  |  
Distributed   Products |  
Case  Example Drug |  
Case GTIN | 10810055939197
Bottle GTIN | 0810055939190
Manufacturer | CloudPharma
Description | Example   Drugs
Dose | 100mg
Number in Bottle | 100
Unit of Measure | Each
Quantity | 12
Store At | Controlled   Room Temperature
  |  
Case  Miracle Drug. |  
Case GTIN | 10810055939203
Bottle GTIN | 0810055939206
Manufacturer | CloudPharma
Description | Miracle   Drug
Dose | 50mg
Number in Bottle | 7
Unit of Measure | Each
Quantity | 24
Store at | 32   Degree F
  |  
  |  
Customer | Stay Well Hospital
First Name | Joseph
Last Name | M'Benga
Street Address | 1 Fort Baker
City | Sausalito
State | CA
Zip | 94965
Phone | 444 777-1234
Email | josephmbenga@example.com
Coordinates | 37.83, -122.49
Company Prefix GS1US | 081005593
Business Location GLN | 0810055930012
Dock GLN | 0810055930026
  |  

### Label info

RealRX created a serialized shipping container code (SSCC)
for the pallet and then packs the cases onto the pallet to ship to Stay Well
Hospital in California.

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%204%20-%20DSCSA%20Secondary%20Packaging%20Example%20Drug.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%204%20-%20DSCSA%20Secondary%20Packaging%20Miracle%20Drug.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%204%20-%20SSCC.png|alt=alt]]

## Challenge details

In this challenge a pharmaceutical distribution company, Real Rx Distributors will fulfill a purchase order by aggregating the 10 cases of 2 different products onto the pallet, shipping the pallet and receiving the pallet at Stay Well Hospital. They are going to ship ten cases of Example Drug and ten cases of Miracle Drug. The solution will create three events. Each solution should have an RFID tag or label that is created at one step and capture at another. Temperature must be maintained on Miracle Drug at 32 Degree Fahrenheit.  Sensor data should be automatically captured during one of the event. 

#### Events

* Pack Example Drug and Miracle Drug on Pallet
* Shipping Pallet
* Receive Pallet 

The Drug Supply Chain Security Act (DSCSA) sets out multiple phases of compliance that started Nov. 27, 2013 and finish rolling out Nov. 27, 2023. This includes: Electronic product tracing with Transaction Information, Transaction History and Transaction Statements. Knowing the DSCSA requirement for manufacturers is now more important than ever.

#### Product identifiers

Printing or attaching a scanned product identifier on the smallest saleable packages and homogenous cases of drugs. The identifier must meet the FDA Standard Numerical Identifier (SNI) requirement and contained the GTIN with embedded NDC, Lot Number, Serial Number, and the Expiration Date.

#### Interoperable electronic tracing

By Nov. 27, 2023, the FDA requires interoperable electronic tracing of product at the unit packaging level. Manufacturers need to aggregate unit packages to case packages, case packages to pallet, and provide the aggregated shipment data to downstream trading partners. Wholesale Distributors will not accept DSCSA products that are not serialized or aggregated starting Nov. 27, 2023.

