# Story Background

Small processing business, Good Processing Inc located in Springfield, OH receives romaine lettuce and tomatoes, both on the Food Traceability List, and produces prepackaged salads for distribution.  In 2022 Good Processing Inc produced around 50, 000 prepackaged salads.  Romaine lettuce and tomatoes are on FDA Food traceability list https://www.fda.gov/food/food-safety-modernization-act-fsma/food-traceability-list requiring them to be traced.  In addition, since the final product is still raw and will be sold to other businesses that require them to be traced as well.

Our processor is located at 600 Benjamin Dr, Springfield Ohio, and processes 1 thousand salads per day.  The salad is simple and contains 2 ingredients and a container: 1) Romaine lettuce and 2) Tomatoes with 3) 6'' x 6'' Compostable Hinged Containers - 500 ct.  They will receive 20 cases of bulk pack romaine lettuce, 10 cases of tomatoes and 2 cases of containers to process the 1,000 salads packaged into 4 cases of 25 salads each.  This receive event will be from the primary global location number (GLN) for the business to the processing facility.  Since this is a transformation event, the Good Processing will have to establish a traceability lot code and the lot code generator for the packaged salad.

Our processor is a member of the GS1 US and uses their company prefix to assign globally unique numbers to his product and his business locations.

## Table

First Name | Carlos
-- | --
Last Name | Manuel
Street   Address | 600 Benjamin   Dr
City | Springfield
State | OH
Zip | 45502
Phone | 999 -999-8888
Email | carlosmanuel@example.com
Coordinates | 39.91, -83.72
Company   Prefix GS1US | 081005593
Business Location   GLN | 0810055931231
  |  
Processing   Facility |  
Street   Address | 601 Benjamin   Dr
City | Springfield
State | OH
Zip | 45502
Coordinates | 39.91, -83.72
Processing GLN | 0810055931248
  |  
Case Package Salads |  
Case GTIN | 10810055939012
Item GTIN | 810055939015
Commodity | Prepackage   Food
Description | Romaine   Tomato Fresh Salad
Unit of Measure | Each
Quantity | 25
  |  
Suppliers |  
HomeGrown Co-Op | Information   for Farmer’s customer
First Name | Bob
Last Name | Green
Street Address | 740 Forest St
City | Kalamazoo
State | MI
Zip | 49007
Phone | 123-999-1234
Email | bobgreen@example.com
Coordinates | 42.30, -85.59
Company Prefix GS1US | 081005593
Business Location GLN | 0810055930012
Dock GLN | 0810055930026
  |  
Products shipped to Good Processing Inc |  
Bulk Pack Romain Lettuce – 20 ct | 10810055931016
Commodity | Romaine Lettuce
Unit of Measure | Each
Qty | 20
Traceability Lot   Code | AB1234
Harvest Date | 2/1/2023
Bulk Pack Tomatoes 50 lb | 10810055931023
Commodity | Tomato
Unit of Measure | LB
Qty | 50
Traceability Lot Code | 199X
Harvest Date | 1/30/2023
6'' x 6'' Compostable Hinged Containers - 500 ct | 10810055931030

## Label info

Good Processing captures the identifiers in a receive event for the Romain Lettuce, Tomatoes, and containers.  Next the perform the transformation event for the salad creating 1000 salads packed into 4 cases of 25 salads.

Good Processing Labels their cases using the GS1 US Foodservice Case Label.  Optionally you can label the individual salads with a GS1 Digital Link containing the GTIN, lot number, serial number and expiration date

---

### Receiving labels

Labels that are an input into the process

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20-%20Input%20PTI%20Romaine%20Lettuce%20HomeGrown%20Co-Op.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20-%20Input%20Case%20code%20label%206x6%20containers.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20-%20Input%20PTI%20Tomatoes%20HomeGrown%20Co-Op.png|alt=alt]]

---

### Outgoing labels

Output labels from Good Processing

Item Level Label

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20Indvidual%20Salad%20label%20-%20optional.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20Good%20Processing%20Romaine%20Tomato%20Salad.png|alt=alt]]

