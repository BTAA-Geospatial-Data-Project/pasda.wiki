## Gather initial list of landing pages
1. Collect inventory of landing page links from https://www.pasda.psu.edu/ as a CSV file

2. Compare this list with PASDA records already in the geoportal

## Process New Records
1. For NEW items, use an HTML parsing to query https://www.pasda.psu.edu/ and gather this information:
* Title
* Date
* Publisher
* Description
* Metadata Link

2. Download the metadata files as HTML and store them in this repository

3. Use HTML parsing to query the HTML files for bounding boxes

4. Process metadata into the BTAA GeoBlacklight Schema with these differences:
* For the Download link, duplicate the landing page
* For a Metadata link, choose HTML and link to them stored in GitHub.

## Process updated Records
TBD