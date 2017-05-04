_We can use the [Islandora Find & Replace](https://github.com/contentmath/islandora_find_replace) module to add, replace, or remove text from objects' MODS records and other datastreams._

## Example

In several of our collections, the rightsstatements.org URI in the MODS <accessCondition> element was missing its trailing slash, preventing the URI from properly resolving.

We used Find & Replace to insert this trailing slash across these collections, and then regenerated the Dublin Core datastream using [Islandora Batch Derivative Trigger](https://github.com/qadan/islandora_batch_derivative_trigger).

![Islandora FInd & Replace screenshot](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2012_29_06-Find%20&%20Replace%20_%20CHS.png)

Go to the Islandora menu, then Islandora Utility Modules > Find & Replace.

Select the Content Model of the objects you're dealing with (probably Islandora Large Image Content Model).

You can limit the search to a specific Collection if you wish.

Datastream ID should be MODS.

Make sure your Search text is specific enough that you don't get unexpected hits.

Similarly, be careful with your replacement text.

Click Find objects.

![Islandora Find & Replace screenshot](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2012_30_07-Find%20%26%20Replace%20Text%20_%20CHS.png)

You'll get a page of search results showing the title of each object. You'll probably want to select all; then click Replace String.

You'll see a progress bar and eventually a message that the replace is complete.

View the MODS datastreams for a few objects to confirm the replace worked as expected.

Now that the MODS datastream has been updated, you'll want to regenerate the Dublin Core datastream.

![Islandora Regenerate DC metadata screenshot](https://github.com/calhist/documentation/blob/master/screenshots/2017-05-04%2012_33_40-Views%20of%20Los%20Angeles%2C%20California%20_%20CHS.png)

For each collection in question, navigate to the collection, click Manage > Collection, then Regenerate child DC metadata on the left sidebar. Then click Regenerate DC metadata for all collection objects.

Again, check to make sure this worked as expected by viewing a sample of object DC datastreams.

Nice work!