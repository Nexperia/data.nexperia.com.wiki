* Package information data feed provides the information(metadata) about all the packages issued in NXP.
* Package information delta feed provides the information(metadata) about all the packages issued on a **date greater than the user given date.**

##Data Elements

| Name              |  Example value  | Datatype   |
| ----------------- |:----------------|:------------------------|
| package_id        |http://data.nexperia.com/id/spc/Z1_AFC497|URI
| [manufacturer_package_code](http://data.nexperia.com/def/spc/P_AAG069)|SOT669|String |
| [package_type_descriptive_code](http://data.nexperia.com/def/spc/P_PAE152)| LFPAK56; Power-SO8 | String |
| [seated_height](http://data.nexperia.com/def/spc/P_AAG001)|1.1 | QuantitativeLevelTypeValue |
| [package_height ](http://data.nexperia.com/def/spc/P_AAG003)| 1  | QuantitativeLevelTypeValue |
| [package_length](http://data.nexperia.com/def/spc/P_AAG013)| 3.95  | QuantitativeLevelTypeValue |
| [package_width](http://data.nexperia.com/def/spc/P_AAG016)| 4.9 | QuantitativeLevelTypeValue |
| [terminal_position_code](http://data.nexperia.com/def/spc/P_AAG056)|single | String |
| [actual_quantity_of_termination](http://data.nexperia.com/def/spc/P_AAG059)| 4 | QuantitativeLevelTypeValue |
| [package_body_material_type](http://data.nexperia.com/def/spc/P_PAE129)|plastic  | String |
| [mounting_method_type](http://data.nexperia.com/def/spc/P_PAE139)| surface mount |String  |
| [package_outline_version_description](http://data.nexperia.com/def/spc/P_PAE155)| Plastic single-ended surface-mounted package (LFPAK56; Power-SO8); 4 leads | String |
| [package_style_descriptive_code](http://data.nexperia.com/def/spc/P_PAE263)|surface-mounted single in-line  | String |
| [package_style_suffix_code](http://data.nexperia.com/def/spc/P_PAE264)| not applicable | String |
| [dimensions_mm](http://data.nexperia.com/def/spc/P_PAE522)|3.95 x 4.9 x 1.1  | String |
| [nominal_pitch](http://data.nexperia.com/def/spc/P_PAE532)| NOM: NK  | QuantitativeLevelTypeValue |
| [package_type_industry_code](http://data.nexperia.com/def/spc/P_PAE914)| LFPAK56; Power-SO8  | String |
| [3D_package_outline_graphic](http://data.nexperia.com/def/spc/P_PAF006)| sot669_3d  | String |
| [package_outline_graphic](http://data.nexperia.com/def/spc/P_PAF007)| sot669_po  | String |
| [issue_date](http://data.nexperia.com/def/spc/P_AAD270)| 2013-02-27Z  | Date |
| [graphic_identifier](http://data.nexperia.com/def/spc/P_AAD294)|   | String |
| [JEITAP_package_outline_code ](http://data.nexperia.com/def/spc/P_PAE142)|  | String |
| [JEDEC_package_outline_code](http://data.nexperia.com/def/spc/P_PAE143)| MO-235  | String |
| [IEC_package_outline_code](http://data.nexperia.com/def/spc/P_PAE128)|   | String |

##Endpoints

###  Package information in RDF
|  Format     |     URL                              
| ----------------- |:-------------------------------------|
|RDF/XML|http://nexperia.dydra.com/nexperia/spc/package_information_rdf.rdf|
|Turtle|http://nexperia.dydra.com/nexperia/spc/package_information_rdf.ttl|
|N-Triples|http://nexperia.dydra.com/nexperia/spc/package_information_rdf.nt|

###  Package information data feed
|  Format     |     URL                              
| ----------------- |:-------------------------------------|
|CSV|https://nexperia.dydra.com/nexperia/spc/package_information.csv|
|TSV|https://nexperia.dydra.com/nexperia/spc/package_information.tsv|
|XML|https://nnexperiaxp.dydra.com/nexperia/spc/package_information.srx|
|JSON|https://nexperia.dydra.com/nexperia/spc/package_information.srj|


###  Package information delta data feed
Users can enter the desired date as in the example given below to get all packages issued on a date greater the given date.

|  Format|     URL                              
| ---------|:------------------------------------------------------------------------------   |
|CSV|https://nexperia.dydra.com/nexperia/spc/package_information_delta.csv?$givendate="2016-01-01Z"     |
|TSV|https://nexperia.dydra.com/nexperia/spc/package_information_delta.tsv?$givendate="2016-01-01Z"    |
|XML|https://nexperia.dydra.com/nexperia/spc/package_information_delta.srx?$givendate="2016-01-01Z"     |
|JSON|https://nexperia.dydra.com/nexperia/spc/package_information_delta.srj?$givendate="2016-01-01Z"   |

