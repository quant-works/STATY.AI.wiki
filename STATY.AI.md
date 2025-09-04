**STATY.AI** is an open-source web app that lets you download and run open-source Large Language Models (LLMs) locally on your PC with a user-friendly interface.  

This guide explains how to get started with the STATY.AI portable version. This means you don't need Python installed - everything is bundled in a single folder! When you're done using it, simply delete the folder. 

If you'd like to see a short video preview of what to expect, click on the short video preview [here](https://netcase.hs-osnabrueck.de/index.php/s/MIAqswlCO0Y5UEI).

To get started with STATY.AI, you only need to download two things:

* **Ollama**, a software for managing Large Language Models locally on your PC.  
* **STATY.AI**, a web App for running open access Large Language Models (LLMs) locally on your PC.

# Windows

**1. Download and Install Ollama:**  
Download and install Ollama from https://ollama.com. 


**2. Download and Extract the STATY.AI App:**  
Download the app for your operating system from [here](https://netcase.hs-osnabrueck.de/index.php/s/7T4dQJhPnOiemgx).  
In case you're looking for a document-classifier version of STATY.AI, you can find it [here](https://netcase.hs-osnabrueck.de/index.php/s/GZ5JndL9Rh4rtIC).
> [!TIP]
> For faster extraction, right-click on the downloaded file and select "7-Zip" -> "Extract Here". If you don't have 7-Zip, you can download it for free from 7-Zip: https://7-zip.de/. Extracting with 7-Zip should take about 2 minutes.

**3. Start the App:**  
Double-click on `run_staty_ai.exe`. Windows may display a blue window warning you about the app. Don't worry, this is because it's a Python application. Click on "More information" and then "Run anyway" to proceed. The app will open in your default web browser. It may take a while for everything to load.

# macOS

**1. Download and Install Ollama:**  
Download and install Ollama from https://ollama.com. 

**2. Download the STATY.AI App:**   
Download the app for your operating system from [here](https://netcase.hs-osnabrueck.de/index.php/s/7T4dQJhPnOiemgx). 

**3. Grant Permissions:**  
Right-click on the folder `staty_ai` and select `New Terminal at Folder`. Then, copy and paste the following command in the Terminal and press Enter:  
`xattr -dr com.apple.quarantine run_staty_ai`   
**Note:** This step is necessary because STATY.AI is a Python application, and macOS requires permission to run downloaded applications.

**4. Start the App:**  
Double-click on `run_staty_ai.exe`. The app will open in your default web browser. It may take a while for everything to load.

# Using STATY.AI
The app also includes a terminal window for Python-related output, giving you a real Python experience.

**To Close the App:** 
1. Close the terminal window.
2. Then, close the web browser window.

> [!TIP]
> * 8GB RAM minimum is recommended. Response speed scales with CPU/GPU power.
> * Expect a slight delay for the first AI response due to initialization.
> * 'Chat with your data' is an experimental feature with best performance on high-end PCs.

**Happy chatting with your AI!**

**STATY.AI source code:** For developers who prefer the source code, the STATY.AI project is available [here](https://github.com/quant-works/STATY.AI). 



