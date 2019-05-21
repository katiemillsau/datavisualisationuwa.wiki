# Before the workshop

## Set up your google account on Google Cloud Platform

### If you don't have a google account create one
If you don't have a google account go to [[https://accounts.google.com/Login]] and create an account.

### Set up your Google Cloud Platform
1. Go to [[https://console.cloud.google.com/home/dashboard]]
1. Once you are logged in you should see the dashboard
1. At the top of the dashboard should be an offer to activate $300 credit 
 * image
1. Select Activate button

Congratulations you now have $300 credit to experiment with the Google Cloud Platform. 

# During the workshop

## What trying to achieve in the workshop
The situation is the digital archive has lots of over 10,000 images of buildings around the campus with no annotations or metadata.

Instead of paying some poor student to manually classify the images, we will train google cloud platform (GCP) to do it. As well as classifying the building, GCP will also provide an estimate probability the guess is correct. This is helpful in flagging any potential mis-classifications. 

## How it works

Google will start with its existing image recognition system and use the images you provide to train it to recognise the buildings. The model that is created is then used to classify the buildings.

The steps are
1. [Create a google project](#create-a-google-project)
1. [Set up the cloud storage for all the training images to be stored in](#set-up-the-cloud-storage)
1. [Set up the machine learning service that process the images](#set-up-the-machine-learning-service)
1. [Connect the machine learning service and the cloud storage together](#connect-the-machine-learning-service-and-the-cloud-storage-together)
1. [Upload the images to the cloud storage](#upload-the-images-to-the-cloud-storage)
1. [Set up the csv file that specifies the images and their classification](#set-up-the-csv-file)
1. [Train the machine learning service](#train-the-machine-learning-service)
1. [See how well it works!](#see-how-well-it-works)

## Create a google project

## Set up the cloud storage

## Set up the machine learning service

## Connect the machine learning service and the cloud storage together

## Upload the images to the cloud storage

## Set up the csv file

## Train the machine learning service

## See how well it works!