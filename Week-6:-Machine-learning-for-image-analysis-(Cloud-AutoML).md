# Before the workshop
## Set up your google account on Google Cloud Platform

### If you don't have a google account create one
If you don't have a google account go to [[https://accounts.google.com/Login]] and create an account.

### Set up your Google Cloud Platform
1. Go to [[https://console.cloud.google.com/home/dashboard]]
1. Once you are logged in you should see the dashboard
1. At the top of the dashboard should be an offer to activate $300 credit 
 * [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/wiki_images/free_trial_credits.png]]
1. Select Activate button

Congratulations you now have $300 credit to experiment with the Google Cloud Platform. 

# During the workshop

## What trying to achieve in the workshop
The situation is the digital archive has lots of over 10,000 images of either the Reid Library or Winthrop Hall with no annotations or metadata.

Instead of getting a team of students to manually classify the images, we will train google cloud platform (GCP) to do it. As well as classifying the building, GCP will also provide an estimate probability the guess is correct. This is helpful in flagging any potential mis-classifications. 

## How it works

Google will start with its existing image recognition system and use the images you provide to train it to recognise the buildings. The model that is created is then used to classify the buildings.

The steps are:
1. Set up Google Cloud Platform to analyse the images
    1. [Create a google project](#create-a-google-project)
    1. [Set up the cloud storage for all the training images to be stored in](#set-up-the-cloud-storage)
    1. [Enable the machine learning service that process the images](#set-up-the-machine-learning-service)
    1. [Connect the machine learning service and the cloud storage together](#connect-the-machine-learning-service-and-the-cloud-storage-together)
1. Set up the training images
    1. [Get the images from github]
    1. [Create the folders on Google cloud bucket]
    1. [Upload the images to the cloud storage](#upload-the-images-to-the-cloud-storage)
    1. [Set up the csv file that specifies the images and their classification](#set-up-the-csv-file)
    1. [Upload the csv file to the cloud storage]
1. Train and test the predictive model
    1. [Train the machine learning service](#train-the-machine-learning-service)
    1. [Test how well it works!](#see-how-well-it-works)

## Set up Google Cloud Platform to analyse the images
The Google Cloud Platform has many, many services and components. The first step is to doing the training is to enable all the right services and connect them together. 

### Create a google project
1. [Sign into your google account](https://accounts.google.com/login)
1. [Go to google cloud platform](https://console.cloud.google.com/home/dashboard)
1. Select the drop down box next to Google Cloud platform text
 1. Image
1. Select New Project
 1. Image
1. Enter project name
1. Press Create
1. Make a copy of the project id, it will be used later
 1. <screenshot where to find project-id>
 1. the project id will 

### Set up the cloud storage
Google stores the cloud data in Cloud Storage Buckets. Each bucket is its own file system.

The following will create a bucket with the name `project id-vcm`

1. Go to storage web interface - https://console.cloud.google.com/storage/browser 
1. Select Create bucket
1. Enter the name `project id-vcm`
    * E.g `test-setup-project-240003-vcm`
1. Select type Regional
1. Select region: US Central 1
1. Press Create

### Enable the machine learning service
The machine learning service is what will analyse all the images and produce a predictive model that classify images you submit to it. It is disabled by default, so it needs to be enabled.

1. Go to the Cloud APIs dashboard - https://console.cloud.google.com/apis/dashboard
1. select project <screenshot>
1. select enable APIs and Services
1. Enable Cloud AutoML API
 1. Enter "Cloud AutoML API" in the search box
 1. Select the option presented
 1. Select Enable

### Connect the machine learning service and the cloud storage together
The machine learning service as part of it operation needs to be able to copy and move the images around. So it needs to be given the correct permissions. 

#### Enable the Storage Transfer service
The storage transfer service enables the machine learning service to transfer the files on the cloud storage to itself
1. Go to the APIs dashboard https://console.cloud.google.com/apis/dashboard
1. Enable Storage Transfer API
 1. Enter "Storage Transfer API" in the search box
 1. Select the option presented
 1. Select Enable

#### Add machine learning account as a new member to project and give it the roles/permissions it needs
1. Go to the Identity and Access Management dashboard - https://console.cloud.google.com/iam-admin/iam
1. add new member
 1. custom-vision@appspot.gserviceaccount.com
 1. add roles
  * ML Engine Admin
  * Service Usage Admin
  * Storage Admin

## Set up the training images
The training images are kept on github. There are three zips files: 
* Reid Library images
* Hackett building images
* Images of other buildings

The outcome of this stage will be all the images on a Google Cloud bucket, and a csv file that lists the full path and label (classification) of the images also on that bucket. 

### Get the images from cloudstor
Download the zip files listed here and extract them into their own directory on your computer
* [Reid Library Images](https://cloudstor.aarnet.edu.au/plus/apps/files/?dir=/&fileid=188791511#)
* [Winthrop Hall images](https://cloudstor.aarnet.edu.au/plus/apps/files/?dir=/&fileid=188791511#)

### Create the folders on Google cloud bucket
1. Go to storage web interface - https://console.cloud.google.com/storage/browser
1. Select the bucket created earlier
1. Create a three directories
    * reid
    * hackett
    * other

### Upload the images to the cloud storage
1. Click on the reid directory
1. Click on upload
1. Use the file browser to go where you extracted the reid library images and select them all
1. Select upload
1. Wait for the upload to complete. 
1. Repeat for the hackett and other directories

### Set up the csv file
The machine learning service uses a csv file to relate a specific image with the classification of the image, i.e. in this case where it is Reid Libary, Hackett building or another building.  

The csv has two columns. The first column is the full path to the image, it looks something like `gs:\...`. The second column is the label of the image. In this case it will either be `reid`, `hackett` or `other`. The columns don't have headings.

A [starting csv file](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/buildings.csv) with a file names and labels is provided on github. You just need to replace the text `bucketname` with the real bucket name that you recorded earlier. 

You can also find the bucket name by: 
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/apis/dashboard)
1. In the search bar enter `Storage browser`
1. Copy the name of the bucket from the name column. Nb copy the text only, not the link

### Upload the csv file
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/apis/dashboard)
1. In the search bar enter `Storage browser`
1. Click on the name of the bucket to take you to the files 
1. Click `Upload files`
1. Select `building.csv`
1. The csv file should be uploaded

## Train and test the predictive model

### Train the machine learning service
#### Import the images
1. Go to the [AutoML vision page](https://cloud.google.com/automl/ui/vision)
1. Click `NEW DATASET`
1. Specify the dataset's name
1. Under `Import Images` 
    1. select the `Select a CSV file on Cloud Storage` option
    1. Specify the location of the csv file `gs://<bucket name>/building.csv`
1. Click `CREATE DATASET`
1. This will take a few minutes. You will get an email when the images are processed
1. There will be a report of any errors and gallery of the processed images, e.g duplicates, images that can't be processed. 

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
There some test images of Reid Libary and Winthrop Hall ([1](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/test%20(1).JPG), [2](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/test%20(2).JPG), [3](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/test%20(3).JPG), [4](https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/test%20(4).JPG)) on githup. Using these or any other images you have you can test to see if it correctly classifies the buildings.
1. Click on the Predict tab
1. Upload images under `Test your model on new images`
1. The response will be probability the image is reid and probability the image is winthrop.
