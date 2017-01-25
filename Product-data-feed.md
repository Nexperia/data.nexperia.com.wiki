The product data feed contains information about all current Nexperia products such as the unique identifier, title, lifecycle status and datasheet URL for each product.

##Data Elements

| Name   |Example value                       | Datatype   |
| ----------------- |:------------------------------| ---------- |
| id |http://data.nexperia.com/id/sales_items/934054917115| URI |
| [mpn](http://purl.org/nexperia/schema/v1/orderablePartNumber)|1PS70SB10,115| String |
| [12nc](http://purl.org/nexperia/schema/v1/has12nc)| 9340 549 17115 | String |
| [productStatus](http://purl.org/nexperia/schema/v1/productStatus)|http://purl.org/nexperia/schema/v1/Rfs | URI |
| [productType](http://purl.org/nexperia/schema/v1/ProductType)| 1PS70SB10  | String |
| [basicType](http://purl.org/nexperia/schema/v1/BasicType)| 1PS70SB10  | String |
| title | 1PS70SB10 - Schottky barrier single diode @en-us | String|
| [package](http://purl.org/nexperia/schema/v1/package)|SOT323 | String |
| vp\_URL | http://www.nexperia.com/documents/value_proposition/vp_1355568611711.zip| URI |
| package\_URL | http://www.nexperia.com/documents/outline_3d/sot323_3d.gif| URI |
| manufacturer\_URL | http://www.nexperia.com/pip/1PS70SB10| URI |
| datasheet\_URL    | http://www.nexperia.com/documents/data_sheet/1PS70SB10.pdf| URI |
| oai( Order Acceptance Indicator)| Yes  | String |
| [ptLifecycleState](http://purl.org/nexperia/schema/v1/LifecycleState)| [ACT](http://purl.org/nexperia/schema/v1/Act)  | String |
| [btnLifecycleState](http://purl.org/nexperia/schema/v1/LifecycleState)| [ACT](http://purl.org/nexperia/schema/v1/Act)  | String |
| [btnProductStatus](http://purl.org/nexperia/schema/v1/productStatus)| http://purl.org/nexperia/schema/v1/Production  | String |
| [btnProductStatusDate](http://purl.org/nexperia/schema/v1/productStatusDate)| 2011-10-13  | Date |
| specificationStatus | Product  | String |
| [category](http://purl.org/nexperia/schema/v1/marketingCategory)| Nexperia Products >>  Diodes| String |
##Endpoints

|  Format     |     URL                              
| ----------------- |:------------------------------|
|CSV|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.csv|
|TSV|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.tsv|
|XML|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.srx|
|JSON|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.srj|
|HTML|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.html|