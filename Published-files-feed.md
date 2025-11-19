The published files feed contains information about all current Nexperia documents. This is organized per information element, products (basic types), categories, groeps and packages

##Endpoints

Documents about products (basic types)

|  Format     |     URL                           
| ----------------- |:------------------------------|
|CSV|https://www.datahub.nexperia.com/nexperia/public-data/published_files_basic_type.csv
|TSV|https://www.datahub.nexperia.com/nexperia/public-data/published_files_basic_type.tsv
|XML|https://www.datahub.nexperia.com/nexperia/public-data/published_files_basic_type.srx
|JSON|https://www.datahub.nexperia.com/nexperia/public-data/published_files_basic_type.srj
|HTML|https://www.datahub.nexperia.com/nexperia/public-data/published_files_basic_type.html

## Data Elements

| Name|Description                  |Example value                       |Datatype|
| --------- |-----------------------------|-------------------------| ---------- |
| Element | An element is a product, category id, group id or package name | BAV99 | String|
| Industry_name | Code identifying a defacto industry term for a package type|SC-70| String |
| Pub ID | The actual quantity of potential terminal positions which are occupied|3| integer |
| Dimensions_mm | Description of the nominal dimensions in mm (L x W x H or L x D) of a package outline or a die device | 2 x 1.25 x 0.95 | String |
| URL_3D | 3D view of the package of the product | https://assets.nexperia.com/documents/outline-3d/sot323_3d.svg | URI |
| Package_home_page | Home page for package information | https://www.nexperia.com/packages/SOT323 | URI |