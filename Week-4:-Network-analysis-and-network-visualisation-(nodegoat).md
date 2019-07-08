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
6. Name your Type 'Ships' and then select the Objects tab. Add some Name fields. For the ships, I would suggest 'Name', 'Principal Managing Owner', 'Built by' and 'Launch date'. Set all of the object descriptions to String.
7. Now, select the Subobject tab. Add three subobjects. Your subobjects should be 'Launch date', 'Port visited' and 'Last listed'. Mark 'Launch date' and 'Last listed' as 'Unique' and 'Date'. 'Port visited' should not be 'Unique', but select 'Date'.
8. Connect this Type to the Project you created earlier by selecting the Management tab and editing your project. You should now see a 'Ships' Type. Check this Type. 
9. Now, select the Data tab and then Ships > Add Ships.
10. Fill in the details for the Admiral Gardner and the Rose from the [ship logs](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%204%20files/Admiral%20Gardner%20and%20Rose%20port%20locations%20for%20nodegoat.xlsx).
11. When you've finished entering the details, select the Geographical Visualisation tab in the Data section. Animate the selection by pressing the play button.