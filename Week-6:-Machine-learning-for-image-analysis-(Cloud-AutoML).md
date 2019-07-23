## Browser choice
It is recommended you use Chrome for this tutorial.

# Before the workshop
## Set up your google account on Google Cloud Platform

### If you don't have a google account create one
If you don't have a google account go to [Google account page](https://accounts.google.com/Login) and create an account.

### Set up your Google Cloud Platform
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. When you are logged in you should see the dashboard
1. At the top of the dashboard should be an offer to activate $300 credit 
[[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/wiki_images/free_trial_credits.png]]
1. Select the Activate button
    * N.b. When you activate the free credit Google will ask for a credit card number. They don't charge anything to the card as part of the activation and they commit they will not to charge you without prior notification and consent

Congratulations you now have $300 credit to experiment with the Google Cloud Platform. 

# During the workshop

## What will be done in the workshop
The hypothetical situation is the digital archive has lots of over 10,000 images of either the Reid Library or Winthrop Hall with no annotations or metadata.

Instead of getting a person to manually classify the images, we will train the Google Cloud Platform (GCP) to do it. As well as classifying the building, GCP will also provide an estimate probability the guess is correct. This is helpful in flagging any potential mis-classifications. 

## How it works
We will use approximately 100 images of Reid Library and Winthrop Hall to train a image recognition model. That model with then import un-annotated images and classify if it is Reid or Winthrop. 

Behind the scenes Google will start with its standard image recognition system and use the images you provide to refine their model so it can recognise the specific buildings. The refined model is specific to your project and isn't included into the general Google model.

To see the labels the standard image recognition system would give an image 
1. Download an image of the Winthrop Hall from [here](https://cloudstor.aarnet.edu.au/plus/s/bZirODXp704Ozi1/download)
1. Go to the [Google Vision API](https://cloud.google.com/vision/) page
1. Scroll down the page to `Try the API`
1. Click on the box that says `Drag image file here or Browse from your computer`
1. Upload the image of Winthrop Hall
1. Click the `Labels` tab.
[[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/wiki_images/standard_vision_api.png]]
1. The text on the right side column are the labels given to that image. 
1. The rest of the tutorial will train the system so it is able to recognise the Reid Library and Winthrop Hall. 

## Steps
The steps are:
1. Set up Google Cloud Platform
    1. [Create a google project](#create-a-google-project)
    1. [Set up the cloud storage for the training images to be stored in](#set-up-the-cloud-storage)
    1. [Enable the machine learning service that process the images](#enable-the-machine-learning-service)
    1. [Add machine learning account as a new member](#add-machine-learning-account-as-a-new-member)
1. Set up the training images
    1. [Get the training images](#get-the-training-images)
    1. [Create the folders on Google cloud bucket](#create-the-folders-on-google-cloud-bucket)
    1. [Upload the images to the cloud bucket](#upload-the-images-to-the-cloud-bucket)
    1. [Set up the csv file that links the images and their category](#set-up-the-csv-file)
    1. [Upload the csv file to the cloud storage](#upload-the-csv-file)
1. Train the predictive model
    1. [Import the images into the model](#import-the-images-into-the-model)
    1. [Train the model](#train-the-model)
1. Try it out
    1. [See how well it works!](#see-how-well-it-works)

## Set up Google Cloud Platform to analyse images
The Google Cloud Platform has many, many services and components. The first step is to doing the training is to enable all the right services and connect them together. 

### Create a google project
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. If required login
1. Select the drop down box next to Google Cloud platform text
[[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/wiki_images/select_project_dropdown.png]]
1. Select `NEW PROJECT`
1. Enter project name
1. Press `CREATE`
1. The project id is given in the top left box with heading `Project info`. Make a copy of it, it will be used in the next step.
[[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/wiki_images/project_id.png]]

### Set up the cloud storage
Google stores the cloud data in Cloud Storage Buckets. Each bucket is its own file system. The following will create a bucket to that will be accessed by the image processing system.

1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "Storage"
1. Select the `Storage` result
1. Select `CREATE BUCKET`
1. `Name your bucket` section
    1. The bucket name should be the project id you made a copy of before with "-vcm" added to the end of it
        * For example if your project id was `example-project-123456` the bucket name would be `example-project-123456-vcm`
    1. Enter your bucket name into the field 
    1. Record/write down the bucket name, it will be used later on
    1. Press `CONTINUE` 
1. `Choose a default storage class` section
    1. Select type `Regional`
    1. Select region `us-east1 (South Carolina)`
    1. Press `CONTINUE` 
1. `Choose how to control access to objects` section
    1. Select `Set object-level and bucket-level permissions`
1. Press `Create` button at the bottom of the page

### Enable the machine learning service
The machine learning service is what will analyse all the images and produce a predictive model that classify images you submit to it. It is disabled by default, so it needs to be enabled.

1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. Enter "Cloud AutoML API" in the search box
1. Select the `Cloud AutoML API` result
1. Select Enable

### Add machine learning account as a new member 
This step adds the machine learning account as a new member to project and gives it the roles/permissions it needs to do the machine learning.

1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "IAM" 
    * this an acronym for Identity and Access Management
1. Select the `IAM & admin` result
1. Add the custom-vision user to the project
    1. Click the `ADD` button near the IAM heading
    1. Enter `custom-vision@appspot.gserviceaccount.com` into the new members text box
    1. Add ML Engine Admin role
        1. Click `Select a role`
        1. In the left column select `Machine Learning E...`
        1. In the right column select `ML Engine Admin`
    1. Add Service Usage Admin role
        1. Click `ADD ANOTHER ROLE` 
        1. Click `Select a role`
        1. In the left column select `Service Usage`
        1. In the right column select `Service Usage Admin`
    1. Add Storage Admin role
        1. Click `ADD ANOTHER ROLE` 
        1. Click `Select a role`
        1. In the left column select `Storage`
        1. In the right column select `Storage Admin`
1. Click `Save` button

## Get training images set up on Google Cloud Platform
The goal of this stage is to put all the images a csv file that lists the full path and label (classification) of the images into the Google Cloud bucket.

### Get the training images
Download the zip files listed here and extract them into their own directory on your computer. 
* [Reid Library Images](https://cloudstor.aarnet.edu.au/plus/s/bNNZj2cg9pyNpm9/download)
* [Winthrop Hall images](https://cloudstor.aarnet.edu.au/plus/s/bUNwe0qyzWUYMv4/download)

### Create the folders on Google cloud bucket
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "Storage"
1. Select the `Storage` result
1. Select the bucket you created earlier, it should take you do a view of the files in the bucket
1. Create the `reid` folder
    1. Click `Create folder`
    1. Enter 'reid' in the folder name dialogue (all lowercase letters)
    1. Click `CREATE`
1. Repeat for the `winthrop` folder

### Upload the images to the cloud bucket
1. Click on the `reid` directory
1. Click `Upload files`
1. Use the file browser to go where you extracted the reid library images and select all the images
1. A progress dialogue will appear showing the upload progress

Repeat for the `winthrop` directory, again all lowercase letters.

### Set up the csv file
The machine learning service uses a csv file to link a specific image with the classification of the image, i.e. in this case where it is Reid Libary or Winthrop hall.  

The csv has two columns. The first column is the full path to the image, it looks something like `gs:\...`. The second column is the label of the image. In this case it will either be `reid`, `winthrop`. The columns don't have headings.

A [starting csv file](https://cloudstor.aarnet.edu.au/plus/s/ulEWDGAM6n5hPHP/download) with a file names and labels is provided on github. You just need to replace the text `bucketname` with the real bucket name that you recorded earlier. 

You can also find the bucket name by: 
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "Storage"
1. Select the `Storage` result
1. Copy the name of the bucket from the name column. Nb copy the text only, not the link

### Upload the csv file
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "Storage"
1. Select the `Storage` result
1. Click on the name of the bucket to take you to the files 
1. Click `Upload files`
1. In the file explore select `buildings.csv`
1. The csv file should be uploaded

## Train and test the predictive model
### Import the images into the model
1. Go to the [AutoML vision page](https://cloud.google.com/automl/ui/vision)
1. Click `NEW DATASET`
1. Specify the dataset's name - you can use any name you wish here
1. Under `Import Images` 
    1. select the `Select a CSV file on Cloud Storage` option
    1. Specify the location of the csv file `gs://<bucket name>/buildings.csv`
1. Click `CREATE DATASET`
1. This will take a few minutes. You will get an email when the images are processed
1. There will be a report of any errors and gallery of the processed images, e.g duplicates, images that can't be processed. 
    * If you get an error where no images are processed, it is typically because their is an error either specifying the csv file or the file paths in the csv file are not the same as the actual file locations.

#### Train the model
1. Click on the Train tab
1. Click on `START TRAINING` button
    1. The model name is automatically generated
    1. Model Type: select cloud-hosted
    1. Training Budget: ensure `1 node hour (free*)` option is selected
1. Click `START TRAINING`
1. This will take between 5-10 minutes
1. You will get an email to the google account when the image importing is complete.

### See how well it works!
There some test images of Reid Libary and Winthrop Hall ([1](https://cloudstor.aarnet.edu.au/plus/s/sjwpG80XJ7gcwr4/download), [2](https://cloudstor.aarnet.edu.au/plus/s/9YYar6nzywEW5hR/download), [3](https://cloudstor.aarnet.edu.au/plus/s/bZirODXp704Ozi1/download), [4](https://cloudstor.aarnet.edu.au/plus/s/lAREqMHXLd37q5A/download)). Using these or any other images you have you can test to see if it correctly classifies the buildings.
1. Click on the Predict tab
1. Upload images under `Test your model on new images`
1. The response will be probability the image is reid and probability the image is winthrop.
