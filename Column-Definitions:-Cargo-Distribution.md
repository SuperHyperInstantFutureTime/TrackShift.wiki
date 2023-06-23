## Context

A label user recieves a summary documents and a ZIP file with loads of CSVs in.

1. AccountName-artists.csv

> Product Artist | Currency | Sale Net Receipts | Reported Royalty

2. AccountName-assets.csv
> Asset Title | Asset Version | Asset Artist | Asset ISRC | Asset Duration | Product Title | Product Version | Product Artist | Product UPC | Product Catalog Number | Product Label | Currency | Sale Net Receipts | Reported Royalty

3. AccountName-countries.csv
> Territory | Currency | Sale Net Receipts | Reported Royalty

4. AccountName-labels.csv
> Label Name | Currency | Sale Net Receipts | Reported Royalty

5. AccountName-products.csv
> Product Title | Product Version | Product Artist | Product UPC | Product Catalog Number | Product Label | Currency | Sale Net Receipts | Reported Royalty

6. AccountName-royalty_extended.csv
> Royalty ID | Asset ISRC | Asset Title | Asset Version | Asset Artist | Asset Duration | Sale net receipts calculation | Sale net receipts | Contract deal term | Contract Reference | Reported Royalty | Asset/Product | Territory | Quantity | Sale Type | Sale User Type | Sale Start date | Sale End date | Sale Store Name | DSP | Royalty Calculation Base | Product Reference | Asset Reference | Product Share | Asset Share | Exchange Rate | Currency | Product Title | Product Artist | Product UPC | Product Catalog Number | Product Label | Report Run ID | Report ID | Sale ID | Statement Run ID | Statement Run Name

7. AccountName-stores.csv
> Sale Store Name | DSP | Currency | Sale Net Receipts | Reported Royalty

## Conclusion

It looks like royalty_extended.csv is the Master file with all the data from the other files. TrackShift would make the other files redundant anyway as they are just contextually linked data in a new sheet. 

## Definitions



