## Browser choice
It is recommended you use Chrome for this tutorial.

# Before the workshop
If you have already done the [Week 6 workshop on Cloud AutoML](https://github.com/katiemillsau/datavisualisationuwa/wiki/Week-6:-Machine-learning-for-image-analysis-(Cloud-AutoML)) you are already set up and don't need to do this again.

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
We will work through two useful tools provided by Google. The first is a speech to text converter that is able to transcribe long audio tracks. The second is a video analysis tool that can identify objects and shots. 

Both of these tools are provided as an API. In this tutorial we will use a command line interface, this has the advantage of being very flexible and requiring very little preparation. The API can be used in other ways but that is outside the scope of this tutorial.

* [Speech to text](#speech-to-text)
* [Video analysis (optional)](#video-analysis-optional)

## Speech to text

An audio file will be distributed in the workshop of a interview. If that is not available you can use any audio of people speaking.

1. Prepare
    1. [Create the project](#create-a-google-project)
    1. [Set up the cloud storage](#set-up-the-cloud-storage)
    1. [Enable the speech to text API](#enable-the-speech-to-text-API)
1. Upload the content to the cloud
    1. [Upload the audio file](#upload-the-audio-file)
    1. [Upload the python conversion script to convert from json](#upload-the-python-conversion-script)
1. Run the analysis
    1. [Run the speech to text conversion](#run-the-speech-to-text-conversion)
    1. [Convert the json output through the python script](#convert-the-json-output)
    1. [Download and review the transcript](#download-and-review-the-transcript)
1. Extra transcription features
    1. [Give hints to the converter](#give-hints-to-the-converter)

### Create a google project
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. If required login
1. Select the drop down box next to Google Cloud platform text
[[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%206%20files/wiki_images/select_project_dropdown.png]]
1. Select `NEW PROJECT`
1. Enter project name
1. Press `CREATE`
1. The project id is given in the top left box with heading `Project info`. Make a copy of it, it will be used in he next step.

### Set up the cloud storage
Google stores the cloud data in Cloud Storage Buckets. Each bucket is its own file system. The following will create a bucket with the name `project-id`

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

### Enable the speech to text API
The Speech-to-Text API is what will analyse the audio can convert it to text. It is disabled by default, so it needs to be enabled.

1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. Enter "Speech" in the search box
1. Select the `Cloud Speech-to-Text API` result
1. Select Enable

### Upload the audio file to cloud storage
1. Download the audio file from [cloudstor](https://cloudstor.aarnet.edu.au/plus/s/xOxMnFcg1BkbR7s)
    1. The link is password protected - ask your demonstrator for the password
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "Storage"
1. Select the `Storage` result
1. Select the bucket you created earlier, it should take you do a view of the files in the bucket
1. Click `Upload files`
1. Use the file browser to select the audio file
1. A progress dialogue will appear showing the upload progress

### Upload the python conversion script
The output from the speech to text is in json. It contains all the results but it is not in transcript form. The python script converts the json to transcript form. 

Google provides a cloud based command line interface called Cloudshell. It in in Cloudshell that you will type in the commands to analyse the audio. The python script will be uploaded into Cloudshell so it can run in it later in the workshop. 

1. Download the [audio_transcript.py python script](https://cloudstor.aarnet.edu.au/plus/s/sVMHPfFVhpqNGNq/download) onto your computer
    * You might get a warning saying this type of is potentially dangerous - this is not relevant in this case so download it.
1. Open the Cloudshell terminal
    1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
    1. Check the correct project is selected
    1. Click on the CloudShell icon [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%208%20files/wiki_images/start_cloudshell.png]]
    1. A command line terminal should appear at the bottom third of the window [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%208%20files/wiki_images/cloudshell_terminal.png]]
1. In the terminal upload the python script
    1. Click the three vertical dots in the CloudShell menu bar [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%208%20files/wiki_images/cloudshell_upload_file.png]]    
    1. Select `Upload file`
    1. Use the file browser to select the python script
    1. A progress dialogue will appear showing the upload progress
    1. Once it shows the transfer is finished go to the next step

### Run the speech to text conversion
Once everything is set up the conversion of the audio to text is a couple of simple commands. 

N.b. To paste text into the Cloudshell you can use the Shift+Ctrl+v key combination.

1. Get your cloud bucket name and replce `bucket-name` in the command below
    1. `gcloud ml speech recognize-long-running gs://bucket-name/interview.flac --language-code='en-AU' > interview.json`
1. In the Cloudshell terminal paste the command and press enter
1. It can take a little time, what for it to finish

### Convert the json output
The output from the speech to text conversion is now stored in `interview.json`. You can have a look at it with the command `less interview.json`. All the information is there, just not in a convenient form. 

N.b Press `q` to exit less when you are finished looking at the contents of `interview.json`

The python script you uploaded earlier will clean it up. 

1. Paste the following command into Cloudshell and press enter
    * `python3 audio_transcript.py interview.json > interview.txt`

The transcript of the interview is now in the file `interview.txt`.

### Download and review the transcript
You can now download the transcript to your computer. 

1. Paste the following command into Cloudshell and press enter
    * `cloudshell dl interview.txt`
1. A progress dialogue will appear showing the download progress
1. You can now read through the transcript like you would any other file.

### Give hints to the converter
If there are specific acroynms or names that are used in the audio being transcribed, you can give hints to converter so it has a better chance to recognise them.  

It is done with an addition to the comment `--hints=`

1. Try the following to help the converter recognise the CARS acronym in the interview. 
    * `gcloud ml speech recognize-long-running gs://bucket-name/interview.flac --language-code='en-AU' --hints=CARS > interview_with_cars.json`
1. Convert to readable text
    * `python3 audio_transcript.py interview_with_cars.json > interview_with_cars.txt`
1. Download to your computer
    * `cloudshell dl interview_with_cars.txt`
1. Where the previous transcript didn't recognise CARS correctly it should be recognised better. 


## Video analysis (optional)
We will use the same project and cloud bucket as used in the speech to text analysis, this makes preparation simpler.

1. Prepare
    1. [Enable the video intelligence API](#enable-the-video-intelligence-api)
1. Upload the content to the cloud
    1. [Upload the video file](#upload-the-audio-file)
    1. [Upload the python conversion script to convert from json](#upload-the-python-conversion-script)
1. Run the analysis
    1. [Run the video analysis](#run-the-speech-to-text-conversion)
    1. [Convert the json output through the python script](#convert-the-json-output)
    1. [Download the shot by shot analysis](#download-the-shot-by-shot-analysis)
1. Review the analysis
    1. [Shots with computers](#shots-with-computers)
    1. [Shots with signs](#shots-with-signs)
    1. [Miscategorisation](#miscategorisation)

### Enable the video intelligence API
The Cloud Video Intelligence API is what will analyse the video. It is disabled by default, so it needs to be enabled.

1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. Enter "Video" in the search box
1. Select the `Cloud Video Intelligence API` result
1. Select Enable

### Upload the video file
1. Download the [video file](https://cloudstor.aarnet.edu.au/plus/s/DYRskirwcRdvrk1/download) to your computer
1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
1. In the search bar enter "Storage"
1. Select the `Storage` result
1. Select the bucket you created earlier, it should take you do a view of the files in the bucket
1. Click `Upload files`
1. Use the file browser to select the audio file
1. A progress dialogue will appear showing the upload progress

### Upload the python conversion script
The output from the video analysis is in json. It contains all the results but it is not in a convenient form. The python script converts it from json. 

Google provides a cloud based command line interface called Cloudshell. It in in Cloudshell that you will type in the commands to analyse the audio. The python script will be uploaded into Cloudshell so it can run in it later in the workshop. 

1. Download the [shot_by_shot.py python script](https://cloudstor.aarnet.edu.au/plus/s/CACFGoWqW9PaNdQ/download) onto your computer
1. Open the Cloudshell terminal
    1. Go to the [Google Cloud Platform dashboard](https://console.cloud.google.com/home/dashboard)
    1. Check the correct project is selected
    1. Click on the CloudShell icon [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%208%20files/wiki_images/start_cloudshell.png]]
    1. A command line terminal should appear at the bottom third of the window [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%208%20files/wiki_images/cloudshell_terminal.png]]
1. In the terminal upload the python script
    1. Click the three vertical dots in the CloudShell menu bar [[https://github.com/katiemillsau/datavisualisationuwa/blob/master/Week%208%20files/wiki_images/cloudshell_upload_file.png]]
    1. Select `Upload file`
    1. Use the file browser to select the python script
    1. A progress dialogue will appear showing the upload progress
    1. Once it shows the transfer is finished go to the next step

### Run the video analysis 
Once everything is set up the video analysis is a couple of simple commands. 

N.b. To paste text into the Cloudshell you can use the Shift+Ctrl+v key combination.

1. Get your cloud bucket name and replce `bucket-name` in the command below
    1. `gcloud ml video detect-labels gs://bucket-name/video.mp4 > video.json`
1. In the Cloudshell terminal paste the command and press enter
1. It can take a little time, what for it to finish

### Convert the json output
The output from the video analysis is now stored in `video.json`. You can have a look at it with the command `less video.json`. All the information is there, just not in a convenient form. 

The python script you uploaded earlier will clean it up. 

1. Paste the following command into Cloudshell and press enter
    * `python3 shot_by_shot.py video.json > video.csv`

The information about which objects are in the video when is now in the file `video.csv`.

### Download the shot by shot analysis
You can now download the shot by shot analysis to your computer. 

1. Paste the following command into Cloudshell and press enter
    * `cloudshell dl video.csv`
1. A progress dialogue will appear showing the download progress

### Review the analysis
The analysis identifies objects in the whole video and shot by shot breakdown of images in each shot. The csv file five columns:
* Item category
* Item
* Start time 
* End time
* Confidence in % values

### Shots with computers
Two examples of when the the analysis works well are for computers and for signs. 
1. Open `video.csv`
1. Turn on autofiltering
1. Check for all computer equipment
    1. In the item column select the following filters
        * computer
        * computer hardware
        * computer keyboard
        * computer monitor
        * computer terminal
        * desktop computer
    1. You will see a list of start and end times in the video where these computer equipment is in shot

### Shots with signs
1. In the item column select the following filters
    * sign
    * signage
1. You will see a list of start and end times in the video where these signs are in shot
    * It picks up the two large signs
    * But does not pick up the information sign at 151 seconds

### Miscategorisation
There are a small number of unusual tags like `dance` and `bus` which are not present in the video at all. 







