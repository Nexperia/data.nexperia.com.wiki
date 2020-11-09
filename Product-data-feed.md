The product data feed contains information about all current Nexperia products such as the unique identifier, title, lifecycle status and datasheet URL for each product.

## Data Elements

| Name   |Description|Example value                       | Datatype   |
| ----------- |-----------------------------|:------------------------------| ---------- |
| id |unique identification of the product|http://www.data.nexperia.com/id/sales_items/934054917115| URI |
| mpn |manufacturer part number also sometimes called orderable part number|1PS70SB10,115| String |
| 12nc|numeric identification of the product on mpn/opn level| 9340 549 17115 | String |
| productStatus|see table below of possible states on mpn/opn productlevel| Released for supply | String |
| ptn|Product type| 1PS70SB10  | String |
| btn|BasicType| 1PS70SB10  | String |
| title |short description of the product| 1PS70SB10 - Schottky barrier single diode @en-us | String|
| package|id of the package of the product|SOT323 | String |
| vp\_URL || https://www.nexperia.com/documents/value_proposition/vp_1355568611711.zip| URI |
| package\_URL || https://www.nexperia.com/documents/outline_3d/sot323_3d.png| URI |
| manufacturer\_URL || https://www.nexperia.com/pip/1PS70SB10| URI |
| datasheet\_URL    || https://www.nexperia.com/documents/data_sheet/1PS70SB10.pdf| URI |
| oai|Order Acceptence Indicator | Yes  | String |
| ptLifecycleState|| ACT | String |
| btnLifecycleState|| ACT | String |
| btnProductStatus|| Production  | String |
| btnProductStatusDate|| 2011-10-13  | Date |
| specificationStatus || Product  | String |
| category|| Nexperia Products > Diodes > Schottky diodes and rectifiers > Schottky diodes and rectifiers I_F < 1 A | String |

##Endpoints

|  Format     |     URL                           
| ----------------- |:------------------------------|
|CSV|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.csv
|TSV|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.tsv
|XML|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.srx
|JSON|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.srj
|HTML|https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.html