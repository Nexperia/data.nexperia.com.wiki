The package data feed contains information about all current Nexperia packages such as the unique identifier, the package outline version, the industry name, size information and links to a graphic and package home pages

##Endpoints

|  Format     |     URL                           
| ----------------- |:------------------------------|
|CSV|https://www.datahub.nexperia.com/nexperia/public-data/Packages-Data-Feed.csv
|TSV|https://www.datahub.nexperia.com/nexperia/public-data/Packages-Data-Feed.tsv
|XML|https://www.datahub.nexperia.com/nexperia/public-data/Packages-Data-Feed.srx
|JSON|https://www.datahub.nexperia.com/nexperia/public-data/Packages-Data-Feed.srj
|HTML|https://www.datahub.nexperia.com/nexperia/public-data/Packages-Data-Feed.html

## Data Elements

| Name|Description                  |Example value                       |Datatype|
| --------- |-----------------------------|-------------------------| ---------- |
| Package outline version | Id of the package of a product | SOT323 | String|
| Package industry name |code identifying a defacto industry term for a package type|SC-70| String |
| Nr of terminals |the actual quantity of potential terminal positions which are occupied|3| integer |
| Dimension (mm) |description of the nominal dimensions in mm (L x W x H or L x D) of a package outline or a die device | 2 x 1.25 x 0.95 | String |
| package_3D_URL |3D view of the package of the product| | URI |
| package_URL |home page for package information |   | URI |