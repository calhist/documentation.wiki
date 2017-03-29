_A workflow designed to collect, normalize, and manage metadata in a spreadsheet, then output as well-formed MODS XML for ingestion to Islandora._

## Install Python

Install Python 2.7 for Windows following directions here: http://www.howtogeek.com/197947/how-to-install-python-on-windows/

## Download CHS Flickr Commons Metadata

The digital images in CHS's Flickr Commons account have descriptive metadata of generally good quality. We were able to scrape and parse this data using the following procedure:

Download Flickr metadata using Python script found here, and follow these instructions on getting Flickr API key, API secret, and userID: http://huntertrek.com/wp/2009/07/27/flickr-metadata-downloader-in-python/

See also: http://drewtarvin.com/business/export-flickr-metadata-csv-file/   
See this solution to authentication error that may occur: https://github.com/jmahmood/Flickr-Cli/issues/7

Run the script:

* For simplicity's sake, make sure Python script is in same folder as where you want the resulting database file and CSV to be.
* In Windows command line, navigate to that directory
* Run `python.exe flickr_download_photo_metadata.py`
* Script will run, creating a DB file in the folder
* Once that's complete, run the script again, but append the export flag: `python.exe flickr_download_photo_metadata.py --export`
* This creates a CSV file

## Parse the Flickr Data in OpenRefine

Open the CSV in OpenRefine, creating a new project. Make sure to use correct character encoding! This will save you lots of headaches.

Almost all of the relevant metadata is in a single column called Description. Transform Description column by replacing all line breaks with any character not used in the data itself -- pipes would be a good choice -- using GREL script:

`value.replace("\n", "|")`

Begin to parse the Description column by choosing "Add column based on this column..."

The GREL implementation of regex was not giving us the results we expected, so we instead used this basic Jython function, editing the regex as needed:

    import re   
    m = re.match(r".*publisher:(.*?);", value, re.I)   
    return m.group(1)

Repeat this step, with edits where necessary, for all of the metadata fields contained in the Description column:

* Repository
* Collection
* Date
* Call Number
* Digital Object ID
* Preferred Citation
* Photographer
* Publisher
* Format
* Online Finding Aid
* General note(s)

Flesh out the rest of the spreadsheet by adding columns for all remaining MODS tags and attributes. Here's a CSV file with our column headings: https://gist.github.com/calhist/f3ce4947425030c65f5e024ef718b83f

Make sure the metadata is complete! There may be good metadata in PastPerfect, the CHS OPAC, finding aids in OAC, etc.

## Other Metadata Sources

The previous sections focus on Flickr metadata, but we can populate an OpenRefine project with any other metadata.

### PastPerfect
Open PastPerfect and go to Utilities > Export. Select Photos, and output as an Excel file. Create a new OpenRefine project with this Excel data and start wrangling into shape.

### Excel
Perhaps you have metadata in an Excel file, or you want to start cataloging images in Excel. Great! At some point in your process, import this data into OpenRefine, do some transformations if necessary, make sure your column headers are consistent with the CSV in GitHub Gist (https://gist.github.com/calhist/f3ce4947425030c65f5e024ef718b83f), and continue by exporting to MODS XML.

## Export as One Big MODS File 

Used the Export > Templating... advice found here: http://digitalscholarship.utsc.utoronto.ca//content/blogs/converting-spreadsheets-modsxml-using-open-refine

But made significant edits and refinements, including many conditional GREL functions that check whether a field is blank. Also in this step, be sure to use the 
`value.escape('xml')`
function to escape any special characters. 

See the latest version of our OpenRefine MODS template here: https://gist.github.com/calhist/51ef1927335105f980a081d711793886

Copy the various components of the template into the appropriate fields in the Templating dialog box. 

During this step you may also want to insert certain elements that are consistent across the entire collection, but not in the spreadsheet data, like an extra subject heading. Just paste it into the right place.

Save the export as "source.xml"

This is a big MODS XML file comprising individual MODS records for each object in the collection. Due to certain inadequacies in the MODS export template, this XML document may also contain blank nodes, tags and attributes with "null" values, and other junk. So let's clean it and split it.

## Clean Up the XML and Split Into Multiple Files

Find the XML clean-and-split script here: https://github.com/calhist/xml_splitter

Run xml_split.py on the source.xml file. It's easiest if they're in the same directory:

`python.exe xml_split.py`

This produces an intermediate file called clean.xml, then splits that up into individual MODS files with filenames based on the object ID. The resulting XML files should be well-formed, clean, and pretty-printed.

## Ready for Islandora Ingest

You now have MODS records that are ready to batch ingest into Islandora. Nice work!