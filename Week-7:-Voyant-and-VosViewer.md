# Before the workshop

### Voyant Tools

Voyant Tools is a web-based text reading and analysis environment. It is designed to facilitate reading and interpretive practices for digital humanities students and scholars as well as for the general public. 

It can be used to compare, contrast and analyse texts or textual documents.

### VosViewer

You will need to download VosViewer onto your computer before the session from [https://www.vosviewer.com/download](https://www.vosviewer.com/download). Note that for the most recent version, you need Java version 8 or higher installed - for UWA computers, this does require admin passwords to be entered by IT and you may need to use the Firefox browser.

# During the workshop

**VOYANT TOOLS: COMPARING AND CONTRASTING TEXTS - EXAMPLE**
1. Go to [Voyant Tools](https://voyant-tools.org/)
2. Click on Open
3. Select either Corpus from the drop-down menu and click on Open.
In this example, you have uploaded a number of different full-text files of either Austen or Shakespeare's works. Note the different analyses displayed on the screen, such as:
* a word cloud (top left)
* analysis of documents - length, vocabulary density, average words per sentence, distinctive words (bottom left)
* contextual word tool (bottom right)
* word trends across the texts (top right)

4. Click on any iteration of the word 'love' in the middle centre box (Reader). 
* Notice that the word love is now highlighted for every instance in the Reader box and that the graph at the bottom changes to show where the word appears in the full corpus. 
* Notice also that the Contexts box (bottom right) reconfigures to be focused on the word love. You can sort the right or left terms alphabetically to see how the word love appears in context.

**VOYANT TOOLS: ANALYSING A GOLD SET**

In this example you will be using Voyant Tools to analyse a gold set of documents that a researcher had identified as part of their systematic review preparation. 
1. Hover your cursor near the question mark on the right hand side of the blue menu at the top of the screen. Click on the house icon that appears and then select Yes to start a new corpus.
2. Download the [Voyant Tools test file](https://github.com/katiemillsau/datavisualisationuwa/tree/master/Week%207%20files) 
3. In Voyant, click on Upload and upload that file.
In this instance, all the text is in the one file, so the functionality is slightly different to the previous example.
4. Let's add a Stop Word - 
* Firstly, notice the word 'study' in the word cloud. 
* Now, in the top left Cirrus (word cloud) window, hover close to the question mark in the top right of that window and click on the toggle icon (Define options for this tool). 
* click on Edit List next to the Stopwords menu.
* click Enter to start a new line and then enter the word study, then click Save and then Confirm. 
* Note that the word study is removed from the word cloud.
5. Now we'll use the Contexts tool (bottom right) to find how a particular word sits in the text. Type the word 'skin' into the text box at the bottom of the Contexts tool. Select the skin* option when it appears. You will see that term and how it appears in the text in all instances in the corpus. Click on the word **Right** at the top of the box to arrange the right-hand terms alphabetically, note the phrasing used. Try sorting by the **Left** option as well. Click on one row of the table and notice that the Reader view (top middle) moves to that instance in text.
6. Move to the bottom left window and click on the Phrases option. Adjust the Length toggle at the bottom of that window to display different length phrases.
7. In the top left window where the word cloud is currently displaying, hover near the question mark in the top right of that box and click on the windows icon. Here you can change which tool is displaying in that window. Under Visualisation Tools, click on WordTree.
8. By default, the most common term is used as the first word tree root. You can click on terms to expand or collapse further branches, when they are available. Double clicking on a term should trigger a phrase search in other Voyant windows (if applicable).
9. Finally, click on Document Terms in the top right window. Here, you can see the most frequently used words in the corpus and how many times a term appears in total.

## VOSVIEWER

1. Download the file at [https://cloudstor.aarnet.edu.au/plus/s/CCJmoMyJQm5NODf](https://cloudstor.aarnet.edu.au/plus/s/CCJmoMyJQm5NODf) Password: Datavisualisation1#19

This is a series of 211 results from PubMed based on a search of systematic reviews with the search terms childhood asthma.
2. Click on Create and select **Create a map based on text data**, then click **Next**. 
3. If you are asked to choose a data source. click on **Read data from bibliographic database files** and then click **Next**. If not, skip to step 4.
4. Select the **PubMed tab** and click on the **ellipsis** to add the downloaded file. Click **Next**. 
5. Select **Title and abstract fields** and click **Next**.
6. Select **Full counting** and click **Next**.
7. Leave the minimum number of occurrences of a term as **10** and click **Next**.
8. Click **Next**.
9. Click on the term column to sort terms alphabetically and **unselect 'systematic review'** from the list. Click **Finish**.

In this instance, VosViewer has clustered the results by co-occurrence of text terms in the title and abstract of the results from PubMed. You can clearly see three discrete clusters. Colours assigned are based on cluster analysis - those that appear together most often will be clustered. Click on the **Items tab** in the left-hand menu to view the terms assigned to each cluster. Select the **Cluster Colors** drop-down menu on the right hand side and use the **Edit colours** menu to change the colour of a cluster. See if you can determine general themes of the clusters.

10. Hover your cursor over one of the terms in the network visualisation. You will be able to see which of the other terms co-occur with that one. Use the **+** sign in the top right of the visualisation to zoom in if your need to. At the bottom of the screen you will see which cluster that term is assigned to, the number of links, total link strength and number of occurrences of that term. The wider the line linking two terms, the stronger the link. If you hover your cursor over a connecting line you will see the link strength (See glossary below).

11. Click on the **Overlay Visualisation** menu at the top of the screen. In this view, colour coding is according to average year of publication of the documents that each term appears in. Note the terms that appear in earlier years, versus terms that are more popular in later years.

12. Use the **File tab** menu on the left to **screenshot or save** your network analysis. 

**If you have time, VosViewer Activity 2**
1. Download the example dataset 'VosViewer example file' from the [Week 7 Files](https://github.com/katiemillsau/datavisualisationuwa/tree/master/Week%207%20files) this is CSV file of a set of Scopus records of everything published with a UWA byline and Scopus subject category of Medicine, in 2019.
2. In VosViewer, click on **Create...** (left hand menu)
3. Select '**Create a map based on bibliographic data**' and click **Next**.
4. If you are prompted to select a data source, click on **Read data from bibliographic data files** and click **Next**. If not, skip to step 5.
5. Select the **Scopus tab** and then click on the **ellipsis** button and navigate to the file you just downloaded in Step 1. Select it and click **OK**, and then **Next**.
6. Under Unit of Analysis, select **Countries**. Leave the other settings as is. Click **Next**.
7. Change the minimum number of documents of a country to **1**. Then click **Next**.
8. Click **Next** again.
9. You will see a list of countries, based on the affiliation details in the Scopus records. You will also be able to see how many documents are affiliated with each country, how many citations in total for these documents and a total link strength. Some 'countries' are not quite right. Scroll to the bottom and unselect the 'countries' - Murdoch, Perth Children's Hospital, Stockholm, Perth, Victoria, Scripps Clinic and anything else you might note. 

Also note that in some instances countries appear several times (e.g. United Kingdom (r.a.), United Kingdom (p.c.d.)... we can't merge them at this stage, but it is possible to create a thesaurus document that can be uploaded to rectify such issues. We won't do that today.

When you're done, click **Finish**. 

10. You'll see that VosViewer has created a network visualization (click on the Network Visualization tab if you aren't already in it), based on how each country is affiliated with the others in the results set. Use the **+** sign in the top right to zoom in on the main bulk of the network.

11. Click on the Items tab (left hand menu) and use the search box to find Georgia. Double click on the Georgia entry in the items list to view where it sits in the visualisation. Hover over it in the visualisation to view its links.

12. In the right hand menu, change the weights drop down box to Citations. Note how now when you hover over an item in the visualisation you can see number of citations associated with that country at the bottom of the screen.

13. Click on the **Density Visualization** tab at the top of the screen. This view shows you a 'heat map' style display of the same network. 

14. Fiddle with the settings on the right hand side to modify your network display.

### ## VOSVIEWER GLOSSARY
**LINKS:** a connection or relation between two items (items are in this instance, key terms or countries)

**LINK STRENGTH:**  Each link has a strength, represented by a positive numerical value. The higher this value, the stronger the link. The strength of a link may, for example, indicate the number of publications two countries have co-authored (in the case of co-authorship links).

**NETWORK:** Items and links together constitute a network.

**WEIGHT:** A weight of an item should in some way indicate the importance of the item. In the visualization of a map, items with a higher weight are shown more prominently than items with a lower weight (in the example above, weight is set to be determined by the number of documents linked to that country). 
