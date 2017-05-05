_A workflow designed to help you manage and normalize metadata in a spreadsheet, then output as well-formed MODS XML for ingestion to Islandora._

## Things You'll Need

### Python
Install Python 2.7 for Windows following directions here: http://www.howtogeek.com/197947/how-to-install-python-on-windows/

### Open Refine
Get it here: http://openrefine.org/

## CHS Metadata Sources

When you're putting together your metadata spreadsheet, remember that there may be good-quality metadata in our various systems.

### PastPerfect
Open PastPerfect and go to Utilities > Export. Select Photos, and output as an Excel file. Create a new OpenRefine project with this Excel data and start kneading into shape.

### Finding Aids and Catalog Records
Check for collection information in CHS [finding aids in OAC](http://www.oac.cdlib.org/institutions/California+Historical+Society), [catalog records in EOS](http://c95040.eos-intl.net/C95040/OPAC/Index.aspx), and accession records in ArchivesSpace.

## Setting up your spreadsheet

Grab our column headers here: https://github.com/calhist/mods_xml/blob/master/mods_column_headers.csv

You may wish to work in Excel for a while, before moving to OpenRefine.

## OpenRefine

Eventually you'll open the CSV in OpenRefine, creating a new project. Make sure to use correct character encoding! This will save you lots of headaches.

[GREL functions are your friends!](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Functions)

Once your data is all clean and shiny, you're ready to export.

## Export as One Big MODS File 

In OpenRefine, go to Export > Templating

Set up the template using the latest version of our OpenRefine MODS template: https://github.com/calhist/mods_xml/blob/master/openrefine_mods_template.xml

Save the export as "source.xml"

This is a big MODS XML file comprising individual MODS records for each object in the collection. Due to certain inadequacies in the MODS export template, this XML document may also contain blank nodes, tags and attributes with "null" values, and other junk. So let's clean it and split it.

## Clean Up the XML and Split Into Multiple Files

Find the XML clean-and-split script here: https://github.com/calhist/xml_splitter

Run xml_split.py on the source.xml file. It's easiest if they're in the same directory:

`python.exe xml_split.py`

This produces an intermediate file called clean.xml, then splits that up into individual MODS files with filenames based on the object ID. The resulting XML files should be well-formed, clean, and pretty-printed.

## Ready for Islandora Ingest

You now have MODS records that are ready to batch ingest into Islandora. Nice work!

Kick off the digital preservation workflow and batch ingest process by following these steps: https://github.com/calhist/dam_workflow_scripts