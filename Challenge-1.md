# App for farmers to meet FSMA 204: Farm CTE - KDE

## Background

Family-owned farm in Michigan that grow cucumbers, MS Farmer's farm. Michigan harvested nearly 35,000 acres of pickling cucumbers in 2018 — more than any other state.  Cucumbers are on FDA Food traceability list https://www.fda.gov/food/food-safety-modernization-act-fsma/food-traceability-list requiring them to be traced.

Our farmer owns 320 acres and plants 2 fields in cucumber which she harvests on different days.  The coordinates for the field locations are Field A 42.55, -85.22 and Field B  42.54, -85.21.  She will harvest 500 cases of cucumbers on Feb 4, 2023.  After harvesting and packing them in cases she will quick chill them to 52 degrees Fahrenheit for transportation to the co-op which will repackage and distribute.   After Beth chills the produce she gets ready to ship it to the co-op by associating the cases with a serialized shipping code (SSCC) and load the product onto the truck.  MS Farmer will be sending the produce to HomeGrown Co-Op.  Contact information for HomeGrown Co-Op is below

Our farmer has been a long-time member of the Produce Traceability Initiative (PTI) https://producetraceability.org/ and as such she joined GS1 US and has received a company prefix which she used to assign to his product and his business locations.

### Data

First Name | Beth
-- | --
Last Name | Farmer
Street   Address | 7899 Bird   Road
City | Hastings
State | MI
Zip | 49058
Phone | 999 -999-8888
Email | bethfarmer@example.com
Coordinates | 42.55, -85.22
Company   Prefix GS1US | 850020317
Business Location   GLN | 8500203170019
Field A GLN | 8500203170026
Field A Coordinates | 42.55, -85.22
Field B GLN | 8500203170033
Field B Coordinates | 42.54, -85.21
Cooler GLN | 8500203170040
Coordinate | 42.55,   -85.22
  |  
Cucumber Case – 1000 lbs Bulk Pack |  
Case GTIN | 10850020317117
Commodity | Cucumber
Current SSCC (Serialized shipping code number) | 085002031700000019
  |  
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
Company Prefix GS1US | 81005593
Business Location GLN | 8100559300018
Receiving Dock GLN | 8100559300025

### Label info

MS Farmer uses 2 identification labels on her product  1) PTI Case Label for the product harvested from the field 2) Shipping Label for the co-op.  Both of these labels could either be barcode or rfid labels.

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/PTI%20Farmer%20Barcode.png|alt=alt]]

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/PTI%20Farmer%20Barcode.png|alt=alt]]


## Challenge details

In this challenge the farmer harvests and cools the produce before sending to the Packer. The farmer challenge solution will create three events.  Each solution should have an RFID tag or label that is created at one step and capture at another.  Sensor data should be automatically captured during one of the events.  

1) Harvest (or commission the produce)
2) Chill produce
3) Ship the produce 

#### ** Harvesting KDEs** (Key Data Elements) (Raw agricultural commodities (RACs) not obtained from a fishing vessel)

* Location description for the immediate subsequent recipient (other than a transporter) of the food
* Commodity and, if applicable, variety of the food
* Quantity and unit of measure of the food
* Location description for the farm where the food was harvested

##### **For produce**

* Name of the field or other growing area from which the food was harvested (must correspond to the name used by the grower), or other information identifying the harvest location at least as precisely as field or growing area
* Date of harvesting
* Reference document type and reference document number

##### **Provide to the Initial Packer**

* Business name
* Phone number
* Harvesting KDEs (except the reference document type and reference document number)

### **Cooling KDEs**  (RACs not obtained from a fishing vessel)

* Location description for the immediate subsequent recipient (other than a transporter) of the food
* Commodity and, if applicable, variety of the food
* Quantity and unit of measure of the food
* Location description for where the food was cooled
* Date of cooling
* Location description for the farm where the food was harvested
* Reference document type and reference document number

##### **Provide to the Initial Packer**

* Cooling KDEs (except the reference document type and reference document number)

[FSAM-TraceRule-SupplyChainExample-Produce-11072022.pdf](https://github.com/jeanneduckett/AIMGlobal/files/10356616/FSAM-TraceRule-SupplyChainExample-Produce-11072022.pdf)

<img src="https://github.com/jeanneduckett/AIMGlobal/blob/main/images/Supply%20Chain.png"
     width="750" />
