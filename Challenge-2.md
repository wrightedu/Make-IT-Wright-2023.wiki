# App for food processors to create a simple salad and capture the FSMA 204 Events

## Background

Small processing business, Good Processing Inc located in Springfield, OH receives romaine lettuce and tomatoes, both on the Food Traceability List, and produces prepackaged salads for distribution.  In 2022 Good Processing Inc produced around 50, 000 prepackaged salads.  Romaine lettuce and tomatoes are on FDA Food traceability list https://www.fda.gov/food/food-safety-modernization-act-fsma/food-traceability-list requiring them to be traced.  In addition, since the final product is still raw and will be sold to other businesses that require them to be traced as well.

Our processor is located at 600 Benjamin Dr, Springfield Ohio, and processes 1 thousand salads per day.  The salad is simple and contains 2 ingredients and a container: 1) Romaine lettuce and 2) Tomatoes with 3) 6'' x 6'' Compostable Hinged Containers - 500 ct.  They will receive 20 cases of bulk pack romaine lettuce, 10 cases of tomatoes and 2 cases of containers to process the 1,000 salads packaged into 40 cases of 25 salads each.  This receive event will be from the primary global location number (GLN) for the business to the processing facility.  Since this is a transformation event, Good Processing will have to establish a traceability lot code and the lot code generator for the packaged salad.

Our processor is a member of GS1 US and uses their company prefix to assign globally unique numbers to his product and his business locations.

### Data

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

#### Receiving labels

Labels that are an input into the process

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20-%20Input%20PTI%20Romaine%20Lettuce%20HomeGrown%20Co-Op.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20-%20Input%20Case%20code%20label%206x6%20containers.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20-%20Input%20PTI%20Tomatoes%20HomeGrown%20Co-Op.png|alt=alt]]

---

#### Outgoing labels

Output labels from Good Processing

Item Level Label

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20Indvidual%20Salad%20label%20-%20optional.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%202%20Good%20Processing%20Romaine%20Tomato%20Salad.png|alt=alt]]


## Challenge details

In this challenge the processor creates a simple salad with 2 ingredients - tomatoes and romaine lettuce.  The processor receives the cases of ingredients, transforms the ingredients into packages salads and then packs them into cases.  The processor challenge solution will create 3 events. Each solution should have an RFID tag or label that is created at one step and captured at another. Sensor data should be automatically captured during one of the event. 


### **Events**

1. Receive the ingredients at the processing line
2. Transform the ingredients into finished salad assigning the new traceability lot code 
3. Pack the salads into cases 

### Transformation KDEs

##### FTL food(s) used as ingredient(s)

KDEs must be linked to the new traceability lot for the food

* Traceability lot code for the food 
* Product description for the food to which the traceability lot code applies
* For each traceability lot used, the quantity and unit of measure of the food used from that lot

---

##### New food produced

KDEs must be linked to the new traceability lot for the food

* New traceability lot code for the food
* Location description for where you transformed the food (i.e., the traceability lot code source), and (if applicable)
the traceability lot code source reference
* Date transformation was completed
* Product description for the food
* Quantity and unit of measure of the food
* Reference document type and reference document number

For RACs (other than a food obtained from a fishing vessel) that were not initially packed prior to your transformation of
the food, you must maintain records containing the information specified in § 1.1330(a) or (c). [Link](https://www.federalregister.gov/documents/2020/09/23/2020-20100/requirements-for-additional-traceability-records-for-certain-foods)

---

Traceability lot code (TLC) means a descriptor, often alphanumeric, used to uniquely identify a traceability lot within the records of the firm that assigned the traceability lot code.  

You must assign a traceability lot code to a food on the Food Traceability List (FTL) when you do any of the following: initially pack a raw agricultural commodity (RAC) other than a food obtained from a fishing vessel; perform the first land-based receiving of a food obtained from a fishing vessel; or transform a food. If you receive an FTL food from an entity that is exempt from the final rule, you must assign a TLC if one has not already been assigned (unless you are a retail food establishment or restaurant). Otherwise, you must not establish a new TLC when you conduct other activities (e.g., shipping) for a food on the Food Traceability List. 

Once a food has been assigned a TLC, the records required at each Critical Tracking Event (CTE) must include that TLC. All of the Key Data Elements (KDEs), including the TLC, must be linked to the relevant traceability lot.

