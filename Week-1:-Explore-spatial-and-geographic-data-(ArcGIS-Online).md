# Before the workshop


### ArcGIS Online

ArcGIS Online is a cloud-based mapping and analysis solution that you can use to make maps, analyse data, and share and collaborate. 

[A Basic Introduction to ArcGIS Online](https://youtu.be/1ks6bk5AC9Y) (1.5 mins)

[Quick Start Guide to ArcGIS Online for Public Accounts](https://www.esri.com/library/brochures/pdfs/quick-start-arcgis-online.pdf)

[Creating a Map in ArcGIS Online](https://youtu.be/U0bAmzSN16E) (1.5 mins)




<img src="https://github.com/katiemillsau/datavisualisationuwa/blob/master/images/exclamationmark.png" width="18" height="18">     Make sure you sign up for a [ArcGIS Public Account](https://www.arcgis.com/home/createaccount.html) before the workshop. A Public Account provides a limited set of functionality. You can use and create maps, and share your maps and apps with everyone publicly and is for noncommercial use only.

# During the workshop

We will work through the two training examples below in the workshop.

### Training example 1: Visualising a Landgate geographic dataset to discover Aboriginal Heritage Places in the vicinity of UWA and shipwrecks in the Swan River

The Swan River, or Derbarl Yerrigan, is recognised as an Aboriginal heritage place and is protected under the Aboriginal Heritage Act 1972. Let's plot all the Aboriginal Heritage Places near UWA. 


1. Access and copy the WMS link to the Landgate dataset [Aboriginal Heritage Places (DAA-001) dataset](https://catalogue.data.wa.gov.au/dataset/aboriginal-heritage-places)
2. Login to [ArcGIS Online](https://www.arcgis.com/home/index.html)
3. Select Add Layer from Web and use the WMS OGC Web Service, then copy in the WMS link.
4. Select the Aboriginal Heritage Places (DAA-001) dataset.
5. Now, open the Shipwrecks (WAM-002) dataset. There are around 20 shipwrecks in the Swan and Canning River. Can you find the farthest shipwreck inland?
6. Go to the [WA Government Datasets Catalogue](https://catalogue.data.wa.gov.au/dataset) and try adding some other datasets as layers in ArcGIS Online. 



### Training example 2: Creating a map layer showing the Admiral Gardner's destinations

![The Rose's destinations plotted on a map](https://github.com/katiemillsau/datavisualisationuwa/blob/master/images/Rose%20locations.PNG)

The 'Admiral Gardner' was an East Indiaman that made 5 voyages between 1797-1809. We are going to create a geographic visualisation of the Admiral Gardner's voyages using data from the [log book](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%201%20files/Log%20for%20the%20Admiral%20Gardner%201787-1800.docx) from Special Collections. We want it to be similar to the shipwrecks example in Training Example 1, but instead of shipwrecks we want to plot the Admiral Gardner's destinations on her 5 voyages. See the example screenshot above showing the locations visited by another East Indiaman, the 'Rose'.

1. Open the log for the Admiral Gardner.
2. Create a new Excel spreadsheet.
3. Prepare the data from the log as a CSV file with the following structure:

| __ID__ | __Name__ | __Latitude__ | __Longitude__ |
|-------------|------------|------------|------------|
| 1        | Madras     | 13.083333     | 80.266667     |
| 2        | Whampoa | 23.099167     | 113.376722     |

_Note that the latitude and longitude need to be recorded in decimal degrees. To save time, you can [download a list of coordinates](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%201%20files/The%20Admiral%20Gardner%201797-1809%20and%20The%20Rose%201787-1800%20data%20locations.xlsx). A few coordinates are still in degrees, minutes, seconds format and you will need to [convert them](https://data.aad.gov.au/aadc/calc/dms_decimal.cfm)._

4. Open ArcGIS Online and add your data using the Add Layer from File option.
5. Change the symbols and style.
6. Use the Measure feature to measure the distance in kilometres travelled on one of the Admiral Gardner's journeys. 
7. Now, try creating another layer. For example, you could plot your family members' addresses or locations you've visited on holidays.

_You can replace the Latitude and Longitude columns with Street Address, City, State and Zip Code when preparing the CSV file if you're trying to plot addresses._