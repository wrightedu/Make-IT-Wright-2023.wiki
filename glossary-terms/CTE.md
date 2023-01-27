# Critical Tracking Event

An event recorded in [[EPCIS]], e.g., Harvesting, Shipping, conversion, etc.

## Format for CTEs

```
Common Name for Event EPCIS Event Type - ACTION - bizstep - objects
```

---

## Traceability Events

**BOLD** Indicates Minimum External CTEs Required by Next Point in Supply Chain

* Harvest ObjectEvent - **ADD** - commissioning - GTIN+Lot+Qty or SGTIN
* Receive Feed ObjectEvent - **OBSERVE** - receiving - GTIN/Lot, GTIN/Serial
* Shipping ObjectEvent - **OBSERVE** - shipping - container - sourceList & destinationList
* Receiving ObjectEvent - **OBSERVE** - receiving - container - sourceList & destinationList
* Unpack ObjectEvent - **DELETE** - unpacking - container
* Process TransformationEvent - **ADD** - commissioning - inputs (mature fish) outputs ( GTIN+Lot or SGTIN+) -
* Create Pallet Label with GS1-128 Barcode ObjectEvent - **ADD** - commissioning - Pallet SSCC
* Pack and ship cases to Customer AggregationEvent - **ADD** - shipping - Pallet (parent) Cases (children) - sourceList & destinationListi

