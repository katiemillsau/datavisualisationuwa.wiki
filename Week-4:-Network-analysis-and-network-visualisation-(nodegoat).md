Network analysis (or network visualisation) is when you display the connections/relationships between the elements in a dataset.  

# Before the workshop

### nodegoat
nodegoat is a web-based data management, network analysis & visualisation environment for the Humanities.

[Tutorial 1: Project Setup & Data Design](https://youtu.be/0mVvT8u2ohQ) (6 mins)

[Tutorial 2: Entering Data](https://youtu.be/w3f5PlHeMzs) (4 mins)

[Tutorial 3: Visualising Data](https://youtu.be/86zoAsPpfJY) (4 mins)

<img src="https://github.com/katiemillsau/datavisualisationuwa/blob/master/images/exclamationmark.png" width="18" height="18">     If you're planning to use nodegoat during the workshop, make sure you [Request an Account](https://nodegoat.net/requestaccount) at least 48 hours in advance.

# During the workshop

We are going to visualise the voyages of the EIC ship, the Admiral Gardner using her log from Special Collections. 

![The Swallow 1788](https://github.com/katiemillsau/datavisualisationuwa/blob/master/images/Swallow_1788.jpg)

1. Login to nodegoat.
2. Create a project by selecting the Management tab and 'Add Project'.
3. Give your project a name and select 'City' before selecting 'Save Project'.
4. Now, select the Model tab.
5. We are going to create a dataset of ships so we will need to create the Type 'Ships'. Select 'Add Type'. 
6. Name your Type 'Ships' and then select the Objects tab. Add some Name fields. For the ships, I would suggest 'Name', 'Principal Managing Owner' and 'Built by'. Set all of the object descriptions to String.
7. Now, select the Subobject tab. Add three subobjects. Your subobjects should be 'Launch date', 'Port visited' and 'Last listed'. Mark 'Launch date' and 'Last listed' as 'Unique' and 'Date'. 'Port visited' should not be 'Unique', but select 'Date'.
8. Connect this Type to the Project you created earlier by selecting the Management tab and editing your project. You should now see a 'Ships' Type. Check this Type. 
9. Now, select the Data tab and then Ships > Add Ships.
10. Fill in the details for the launch date, first few ports visited and last listed locations and dates by the Admiral Gardner from the [ship log](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%204%20files/Admiral%20Gardner%20and%20Rose%20port%20locations.xlsx).
11. When you've finished entering the details, select the Geographical Visualisation tab in the Data section > Ships. Animate the selection by pressing the play button.

# Importing relational data

1. Now we're going to import data from a spreadsheet and link it with the data model we've created.
2. Using the [ship log](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%204%20files/Admiral%20Gardner%20and%20Rose%20port%20locations.xlsx), create a .csv file with columns matching your data model. Ie, Name, Principal Managing Owner, Built by, Port visited, Start date.


| __Name__ | __Principal Managing Owner__ | __Built by__ | __Port visited__ | __Start Date__ |
|-------------|------------|------------|------------|------------|
| Admiral Gardner       | John Woolmore     | Hill     | 1275004     | 22-09-1797     
| Admiral Gardner        | John Woolmore | Hill     | 1649150     | 27-06-1798     

3. Select the Model tab then Import.
4. Select the CSV Files tab and Add CSV File. Add the .csv file you just created.
5. Now, select the Import Templates tab and then Add Import Template.
6. Select your .csv file and make sure your Target is 'Ships'. Give it the name 'Admiral Gardner'. Select 'Update Existing Objects'.
7. Set 'Identify Objects by means of' to 'Filter' and ensure there is a Filter column 'Name'. You can delete the second Name row. 
8. Now, connect your column Headings (Principal Managing Owner, Built by, Port visited and Start Date) to your data model. Don't forget to add GeoNames ID as the reference for City Located.
9. Save the Import Template.
10. Back in the Model tab, you will see a Run button beside your .csv file. Go ahead and run it. 
11. Go back to the Data tab and play the Geographical Visualisation for the Admiral Gardner again.