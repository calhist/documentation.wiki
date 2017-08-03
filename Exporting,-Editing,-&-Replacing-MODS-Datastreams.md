_Hopefully our MODS records are so flawless that you'll never have to follow this procedure. And for minor edits, you can use Islandora Find & Replace. But since we're running through this procedure to do cleanup on the two initial Islandora collections, we're documenting it here for posterity._

## Tools

We're using PuTTY on a Windows machine, and two drush modules: [Islandora Datastream Exporter](https://github.com/Islandora-Labs/islandora_datastream_exporter) and [Islandora Datastream Replace](https://github.com/pc37utn/islandora_datastream_replace).

## Procedure

### Export MODS datastreams

Connect to Islandora server via SSH.

Following the instructions on the module repo page, type a command like so:

`drush -u 1 islandora_datastream_export --target=/tmp/mods --query=YOUR_QUERY --dsid=MODS`

**Example:**

Let's get MODS datastreams for all objects with **Wagner, Anton** as the creator.

For your query value, you can do a search in Islandora, then copy and paste the relevant part of the URL. Be careful -- you may get the collection-level record in your results in addition to objects.

![Search page with query value highlighted](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2016_36_19.png)

Here's our command for the Wagner images:

     drush -u 1 islandora_datastream_export --target=/tmp/mods --query=mods_name_personal_creator_namePart_ms%3AWagner%2C%5C%20Anton --dsid=MODS

If your query is valid, you'll see the datastreams start to export to the remote directory.

![Datastream Exporter screenshot](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2016_33_46.png)

### Download MODS datastreams

Open a Command Prompt, navigate to your PuTTY directory, possibly C:\Program Files (x86)\PuTTY.

Use pscp.exe to copy MODS XML from remote server to local machine like so:

     pscp -P 60222 -r user@chs.dgicloud.com:/tmp c:\mods

The value after -P is your port number, the -r indicates that we want copy the directory recursively (i.e., copy the entire directory), then we have our user name and the remote directory, and finally the local directory where you want the files copied to.

![copy to local machine screenshot](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2016_34_03.png)

### Edit MODS datastreams

Do your magic here. You might opt to use Python and lxml to walk through the XML tree and write values to JSON, then do some spreadsheet wizardry in OpenRefine, then export back out to XML.

See an XML-to-JSON script here: https://github.com/calhist/mods_xml/blob/master/mods2json.py
Spreadsheet to MODS XML documentation here: https://github.com/calhist/documentation/wiki/Spreadsheet-Data-to-MODS-XML

### Upload MODS datastreams

Now we'll copy the new MODS records back to the remote server by rearranging our download command:

     pscp -P 60222 -r c:\mods\clean user@chs.dgicloud.com:/tmp

### Replace MODS datastreams

Connect to Islandora server via SSH.

     drush -u 1 islandora_datastream_replace --dsid=MODS --source=/tmp/clean --namespace=islandora

### Reindex Fedora

After you update the MODS datastreams, you will need to restart Tomcat and run a re-index on Fedora. 

To do this, run the following command: 

     curl -u fedoraAdmin:password "http://localhost:8080/fedoragsearch/rest?operation=updateIndex&action=fromFoxmlFiles&value="

### Regenerate Dublin Core

You may also need to regenerate your Dublin Core datastreams to reflect the changes in the MODS records.

To accomplish this we're using the contrib module [Islandora Batch Derivative Trigger](https://github.com/qadan/islandora_batch_derivative_trigger).

Navigate to the collection with the updated MODS, go to the Manage tab, then Collections, then Regenerate DC child metadata. Choose the proper content model from the dropdown, and regenerate all.