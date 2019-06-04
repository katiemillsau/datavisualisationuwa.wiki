# Before the workshop

### Omeka

Omeka provides open-source web publishing platforms for sharing digital collections and creating media-rich online exhibits.

[Getting Started with Omeka - A Tutorial](https://youtu.be/FncO08PeK9o) (15 mins)

<img src="https://github.com/katiemillsau/datavisualisationuwa/blob/master/images/exclamationmark.png" width="18" height="18">     Sign up for a [free Omeka trial](https://www.omeka.net/signup) before the workshop. As part of the trial, you will have access to a single site with limited themes and plugins. You will also have 500 MB of storage space.


# During the workshop

Visit some examples of Omeka sites:

* http://oralhistories.arts.uwa.edu.au/
* https://exhibit.utas.edu.au/s/olive-pink/page/welcome
* http://www.livingpeacemuseum.org.au/omeka/exhibits

### Training example 1: Creating a digital exhibition of buildings on the UWA campus using photos from UWA Archives.


![Australian flowering plants](https://github.com/katiemillsau/datavisualisationuwa/blob/master/images/UWA%20campus%20example.PNG)

1. Download the [UWA campus data set](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%203%20files/UWA%20campus%20dataset/UWA%20campus%20dataset.zip).
2. Login to [Omeka](https://www.omeka.net/) and Add a Site. Note that you cannot change your site name once it has been created.
3. Select Manage Site.
3. Add each of the photographs in the UWA campus data set as Items by filling out the Dublin Core metadata, choosing item type metadata, adding the file, and adding tags. 
4. You might like to create separate collections for the Reid Library and Winthrop Hall by selecting 'Add a Collection'.
5. Now, go to Plugins and install the Exhibits Builder.
6. Create an Exhibit on the UWA campus. Experiment with different Themes and cover images.

### Training example 2:

This time we are going to upload multiple items to our site.

1. Make a new 'UWA Open Day' Collection 
2. Go to Plugins and install the CSV Import plugin.
3. Prepare your CSV file with the following headings using information from the [UWA Open Day training dataset](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%203%20files/UWA%20Open%20Day%20training%20data%20set.xlsx):

| __File__ | __Title__ | __Subject__ | __Description__ | __Creator__ | __Source__ | __Publisher__ | __Date__ |
|-------------|------------|------------|------------|------------|------------|------------|------------|
| https://raw.githubusercontent.com/katiemillsau/datavisualisationuwa/master/Week%203%20files/Open%20Day%202014%20commuter%20tram%20outside%20the%20Reid%20Library.JPG        | Commuter tram outside Reid Library     | UWA Open Day     | Commuter tram parked outside Reid Library on Open Day 2014     | UWA     | Library photographs    | UWA     | 2014     |

4. Upload CSV File and set the other item settings (including selecting your UWA Open Day Collection) before uploading. Please note that you can only upload items with the same Item Type (ie, still image) in bulk.
5. Map the columns to the elements by matching the Example from CSV File column with the relevant Map to Element column. Check 'Files' against the column in your CSV file that contains the link to the image.