# Remotely Update Batch scripts or other type of programs
* Fork this repository or create you're own with a .txt file and call it latestversion.text
![image](https://user-images.githubusercontent.com/87980431/166949455-720b77e4-f061-41f7-a4e8-9ba25582022c.png)
* in this text file we are going to insert the latest version number for example mine is 2.0
* then you are going to copy the link of the raw text
![image](https://user-images.githubusercontent.com/87980431/166958049-3e73c3c6-e0ed-44e5-aa79-3b95e9e2fb98.png)
* each update should be uploaded as a release and should be titled according to the version number ( do not forget to update the text file)
![image](https://user-images.githubusercontent.com/87980431/167011666-bf6dc469-b327-46fd-a7da-231f34cd545a.png)
* then you would have to install [curl](https://curl.se/windows/dl-7.83.0/curl-7.83.0-win64-mingw.zip)
* to install curl: 
1. download [curl](https://curl.se/windows/dl-7.83.0/curl-7.83.0-win64-mingw.zip)
2. extract the zip file
3. copy the content of the bin folder to c:\windows

* to add the update feature to the batch script: 
```batch
@echo off
::delayed expansion must be enabled for the variables to work properly
setlocal enabledelayedexpansion
::here we define the current version of the batch
set version=1.0
::here we paste the raw text link we copied from github 
set url=https://raw.githubusercontent.com/yesdopepe/batchupdate/main/latestversion.txt
::here we get the content of the link which is the number of the latest version
FOR /F "tokens=* USEBACKQ" %%F IN (`curl %url%`) DO (
SET latestver=%%F
)
cls
::this part is optional, incase you wanted to display the versions
echo the latest version is %latestver%
echo current version is %version%
::here it's going to check if the version numbers match
if "%version%"=="%latestver%" echo you are up to date! & goto end
if not "%version%"=="%latestver%" echo you need to update
echo updating...
::here its going to invoke a web request to download the file from the releases to the desired location, make sure that you set title of the release to the version number that is written in the text file
powershell Invoke-WebRequest -Uri https://github.com/yesdopepe/batchupdate/releases/download/%latestver%/test.bat -OutFile c:\users\administrator\Documents\test.bat
:end
exit
```