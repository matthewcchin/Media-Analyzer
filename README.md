# Hawthorne Media Analyzer

### Context
The Media Analyzer is a program that automates advertizement analysis. It is designed to ingest ads and process them in batches. Processing steps include audio conversion to wav format, transciption, video still sampling (for video ads only), image encoding, and analysis.
Analysis steps include determining the length of the ad, determining the voiceover gender (videos only), and a contextual analysis by OpenAI's gpt model. All features are returned to the csv that was provided as input.

### Data

Ad data is aggregated by Pathmatics. The source data should be prepared for processing in a csv file and be stored as “media_list.csv” in the project folder. At minimum, the file should contain the link to the creative, the ad spend, and impressions. Column headers for these three columns must match the sample media_list.csv file verbatim.

### Packages
The following packages are used in this program. These can be conveniently installed using the requirements.txt file. Follow the instructions in the Setup: Environment section regarding installation.<br>
openai>=1.6.1<br>
tiktoken>=0.5.1<br>
pandas>=1.3.0<br>
pydub>=0.25.1<br>
torch>=1.9.0<br>
torchaudio>=0.9.0<br>
transformers>=4.9.0<br>
yt-dlp>=2021.12.1<br>
numpy<1.27.0<br>
ipykernel>=6.0.0<br>
soundfile>=0.10.3<br>
ipywidgets>=7.6.3<br>
scikit-learn>=1.7.0<br>
pyannote.audio<br>
huggingface_hub<br>
safetensors<br>
requests == 2.32.4<br>


### Setup: Environment

The Media Analyzer program leverages a portable environment to ensure package compatibility. Follow these steps to create a designated environment for this program:
<br>
On Anaconda:<br>
	&emsp;1) Open Anaconda Prompt (It can be opened from the Windows start menu. Do not confuse with Command Prompt or Terminal)<br>
	&emsp;2) Change directories to the folder containing the python notebook.<br>
	&emsp;3) Create a designated environment called "Media_Analyzer_Env" and install the required packages with the following script:<br>
		&emsp;&emsp;&emsp;conda create -n Media_Analyzer_Env python=3.10<br>
		&emsp;&emsp;&emsp;conda activate Media_Analyzer_Env<br>
		&emsp;&emsp;&emsp;pip install -r requirements.txt<br>
		&emsp;&emsp;&emsp;python -m ipykernel install --user --name=Media_Analyzer_Env --display-name "Python (Media_Analyzer)"<br>
		&emsp;&emsp;&emsp;conda deactivate<br>
	&emsp;4) In JupyterLab or JupyterNotebook, set the kernel for the to "Python (Media_Analyzer)" before running the code in the notebook.<br>
	&emsp;5) Two of the packages cannot be installed through pip. You must install these directly as follows:<br>
		&emsp;&emsp;a. ffmpeg: Download ffmpeg from https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-full.7z<br>
			&emsp;&emsp;Extract the file. Type the location of the .exe file into the ffmpegPath.txt file in the project folder.<br>

<br>
### Setup: API Key
This program uses an openai API. You will need a key to access the API. This key is linked to the organization's account and API calls will be charged against the account. To protect the key, we recommend storing it as an environmental variable using the steps below. This step only needs to be done once for the computer or environment in which you are working; you never need repeat this step unless you set up a new account with the LLM. Note that the name of the key is case sensitive and must match exactly.<br>


##### If you use Anaconda:<br>
  &emsp;Launch Anaconda Prompt (this is different than the Windows command prompt)<br>
  &emsp;run: conda active base<br>
  &emsp;then run: setx AI_API_Key "your_API_Key"<br>
<br>
##### For Windows (without Anaconda):<br>
  &emsp;From the Windows start menu, select "Settings"<br>
  &emsp;Go to "System" > "Advanced System Settings"<br>
  &emsp;From the "Advanced" tab, select the "Environmental Variables" button<br>
  &emsp;Select "New"<br>
  &emsp;Name the variable "AI_API_Key"<br>
  &emsp;Enter the key as the variable value; click "OK"<br>

### Setup: HuggingFace Token
The Voice/Gender ID will require a Hugging Face account and access token as it uses the voice-gender-classifier ECAPA model and pyannote-audio for speaker diarization and gender classification of audio segments. <br>
Create a Hugging Face Account and Token by following these steps: <br>
	&emsp;1. Sign in or sign up at huggingface.co <br>
	&emsp;2. Go to your token settings page <br>
	&emsp;3. Click "New Token" <br>
	&emsp;4. Name it something like "VoiceGender" <br>
	&emsp;5. Set permissions to Read <br>
	&emsp;6. Copy your token for later use <br>

### Setup: Question Configuration

The program uses a question configuration file to organize all the questions that will be passed to the LLM. Each question must be defined with the following:<br>
	&emsp;1) The field name of the field in which the answer will be stored.<br>
 	&emsp;2) A role for the AI to assume. As a default, use "You are a marketing analyst classifying ad features."<br>
	&emsp;3) The primary source for the information. If the question is based on the audio transcript, enter "transcript", otherwise, enter "visual".<br>
 	&emsp;4) A status for the question. Statuses will result in different behaviors. Chose from one of the following:<br>
  	&emsp;&emsp;new -- This indicates the question is new and must be asked for all creatives.<br>
   	&emsp;&emsp;existing -- This indicates the question is not new and should only be asked for new creatives that have yet to be analyzed.<br>
    &emsp;&emsp;replace -- This indicates that the field is not new but the question may have changed and all existing values in that field should be replaced by new ones. <br><br>
As a default, use "existing". A combination of questions with new, existing, and replace statuses is allowed. There is no limit to the number of questions that may be asked, but new or updated questions may result in longer processing times and/or cost related to token usage.<br>

### AI Model

The program is currently configured to use the gpt-4.1-mini model. This can be updated to another vision-capable OpenAI model by simply changing the name of the model in the code. The model selected must be accessible from the chat completions endpoint and be vision capable. Visit the OpenAI website for documentation and pricing guides.<br>

### Parameters
Important parameters set during throughout the code include:<br>
&emsp;batch_size&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;controls how many ads are processed at a time<br>
&emsp;batch_start&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;identifies the first ad in the batch; batches are generated sequentially, skipping duplicates<br>
&emsp;batch_end&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;identifies a stopping point and controls how many batches will be processed<br>
&emsp;OVERWRITE_EXISTING&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;set to True only when attempting to replace all previous values; default = False<br>
&emsp;SECONDS_BETWEEN_CALLS&emsp;&emsp;&emsp;&emsp;controls the buffer time between API calls to avoid token limits<br>
&emsp;SECONDS_BETWEEN_BATCHES&emsp;&emsp;&emsp;&emsp;controls the buffer time between batches to avoid token limits<br>

### Running the Code

Run the code sequentially from top to bottom. The Data Management section contains crucial steps to ensure proper data wrangling, such as assigning an ID and flagging duplicates. The sections below it define critical functions for media processing. Each process includes a batching function that loops the process through all media in the defined batch. These batching functions are not called until the batch processing section at the end of the program. During batch processing, each batching function is called successively for the batch. The process runs in a loop for multiple batches until all the media from batch_start to batch_end have been processed.

A log file is generated for each batch. These are stored in a folder called "log" and each is timestamped. The log can be used for troubleshooting or evaluating performance.

Note that the voice gender determination model has longer observed processing times than any other process in the program. To significantly decrease processing time, this process can be commented out in the batch processing section. The remaining code will run as expected.
 
