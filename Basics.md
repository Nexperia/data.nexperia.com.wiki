## Available formats

The data feeds are available in the following formats:
- [CSV/TSV](http://www.w3.org/TR/2013/REC-sparql11-results-csv-tsv-20130321)
- [XML](http://www.w3.org/TR/2013/REC-rdf-sparql-XMLres-20130321)
- [JSON](http://www.w3.org/TR/2013/REC-sparql11-results-json-20130321)
- HTML

## Access

You can access a data feed using a simple HTTP GET request to the relevant URL.

Access to the data feed is available only to registered users. To get access to the feed API, please [email us](mailto:herman.elenbaas@nexperia.com;john.walker@semaku.com). Once registered you will receive an API key that can be used to access the feed. Simply pass your key to the data feed URL using the `auth_token` parameter on your request. So if your key is *abc123* you would send a request to `https://www.datahub.nexperia.com/nexperia/public-data/basic-data-feed.csv?auth_token=abc123`.

## Tracking codes

In order to get insights into the website traffic resulting from the feed, we assign an individual tracking code to each data consumer. This tracking code is appended to all nexperia.com URLs in the feed using the `cid` parameter and is used to track click-thru's to nexperia.com.
