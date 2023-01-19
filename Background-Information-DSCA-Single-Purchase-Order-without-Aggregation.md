# Story Background for DSCA Single Purchase Order without Aggregation

CloudPharma, Inc is a small pharmaceutical company in Lofton,
WI.  They are filling a purchase order `PO 1234566` from Real RX Distributors.
CloudPharma adheres to the Drug Supply Chain Security Act (DSCSA) and will commission the
cases with the GTIN, lot code, expr date and serial number.
The PO has 1 line item – 50 cases of Example Drug.

Our manufacturer is at 123 Aerie Way, Lofton, WI 01234.  Our manufacturer is a member of the GS1 US
and uses their company prefix to assign globally unique numbers to their
products and business locations.
Download more information [here](https://www.gs1us.org/documents?Command=Core_Download&EntryId=1470)


First Name | Nyota
-- | --
Last Name | Uhura
Street   Address | 123 Aerie Way
City | Lofton
State | WI
Zip | 01234
Phone | 999 -999-8888
Email | nyotauhura@example.com
Company   Prefix GS1US | 081005593
Business Location   GLN | 0810055931293
  |  
Case  Example Drug |  
Case GTIN | 10810055939197
Bottle GTIN | 0810055939190
Description | Example   Drugs
Dose | 100mg
Number in Bottle | 100
Unit of Measure | Each
Quantity | 12
Current SSCC number | 081005593812000015
  |  
Customer | Real RX   Distributors
First Name | Bob
Last Name | Green
Street Address | 740 Forest St
City | Kalamazoo
State | MI
Zip | 49007
Phone | 123-999-1234
Email | bobgreen@example.com
Coordinates | 42.30, -85.59
Company Prefix GS1US | 0850020317
Business Location GLN | 0850020317912
Dock GLN | 0850020317929
  |  

---

CloudPharma created serialized case labels for the cases and
then creates a pallet SSCC label.

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%203%20-%20DSCSA%20Secondary%20Packaging%20Example%20Drug.png|alt=Serialized Case Labels]]

---

[[https://github.com/wrightedu/Make-IT-Wright-2023/blob/main/images/Challenge%203%20-%20Serialized%20Shipping%20Container%20Code%20.png|alt=SSCC Label]]

