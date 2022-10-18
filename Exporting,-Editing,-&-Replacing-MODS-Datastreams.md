_Hopefully our MODS records are so amazingly impeccable and flawless that you'll never have to follow this procedure. And for minor edits, you can use Islandora Find & Replace. But since we're running through this procedure to do cleanup on the two initial Islandora collections, we're documenting it here for posterity._

## Tools

There are two drush modules for this procedure: [Islandora Datastream Exporter](https://github.com/Islandora-Labs/islandora_datastream_exporter) and [Islandora Datastream Replace](https://github.com/pc37utn/islandora_datastream_replace).

We'll be using our OwnCloud UI for uploading and downloading files, but you could also use a command-line utility like pscp.exe.

## Procedure

### Export MODS datastreams

Connect to Islandora server via SSH.

Following the instructions on the module repo page, type a command like so:

`drush -u 1 islandora_datastream_export --target=/data/quarantine --query=YOUR_QUERY --dsid=MODS`

**Example:**

Let's get MODS datastreams for all objects with **Wagner, Anton** as the creator.

For your query value, you can do a search in Islandora, then copy and paste the relevant part of the URL. Be careful -- you may get the collection-level record in your results in addition to objects.

![Search page with query value highlighted](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2016_36_19.png)

Here's our command for the Wagner images:

     drush -u 1 islandora_datastream_export --target=/data/quarantine --query=mods_name_personal_creator_namePart_ms%3AWagner%2C%5C%20Anton --dsid=MODS

If your query is valid, you'll see the datastreams start to export to the remote directory.

![Datastream Exporter screenshot](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2016_33_46.png)

### Download MODS datastreams

Log in to OwnCloud (http://chs.dgicloud.com/owncloud), navigate to the quarantine folder, select all files and download.

### Edit MODS datastreams

Do your magic here. You might opt to use Python and lxml to walk through the XML tree and write values to JSON, then do some spreadsheet wizardry in OpenRefine, then export back out to XML.

See an XML-to-JSON script here: https://github.com/calhist/mods_xml/blob/master/mods2json.py
Spreadsheet to MODS XML documentation here: https://github.com/calhist/documentation/wiki/Spreadsheet-Data-to-MODS-XML

Maybe you already have the metadata in a spreadsheet or OpenRefine, and you're just making some corrections across the collection. In this case, run the mods2json.py script to get a file that contains both our local identifier and the Islandora PID for each item -- this will be our lookup table to match our IDs. Then export out of OpenRefine as usual. Edit the xml_split.py script by uncommenting out the lines that say

     # uncomment this section if doing MODS cleanup on existing Islandora objects

And run the xml_split.py script. Now the script should find the PID for each object and write the filenames to match the filenames that came out of Islandora.

### Upload MODS datastreams

First you might want to SSH into the Production server and remove the old MODS records that we exported earlier in the process. Assuming these MODS records are the only .xml files in quarantine, you could do something like this:

     cd /data/quarantine
     sudo rm -rf *.xml

Now you can upload the corrected MODS XML through the OwnCloud UI.

### Replace MODS datastreams

Connect to Islandora server via SSH.

     drush -u 1 islandora_datastream_replace --dsid=MODS --source=/data/quarantine --namespace=islandora

### Regenerate Dublin Core

You may also need to regenerate your Dublin Core datastreams to reflect the changes in the MODS records.

To accomplish this we're using the contrib module [Islandora Batch Derivative Trigger](https://github.com/qadan/islandora_batch_derivative_trigger).

Navigate to the collection with the updated MODS, go to the Manage tab, then Collections, then Regenerate DC child metadata. Choose the proper content model from the dropdown, and regenerate all.

Check the corrected metadata in Islandora. All good? You're done!