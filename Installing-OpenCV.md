# OpenCV Install Guide
Opencv is the standard library for vision processing used pretty much everywhere. The library is open source and contributed to by MIT, Google and thousands of developers across the globe. 
Now the install of opencv on your local machine can be a bit tricky, you have to both install the libraries on your system as well as link them into your project. In this document we will go through this process to get you up and running.

# Note about versions
Opencv has 2 major versions: version 2.4 and version 3 (currently 3.2). v2.4 is more widely used for longer, and you will find more guides specifically referencing it. However v3.2 is more up to date and includes more features and speed improvements, and is in most cases backwards compatible with the v2.4 programs and tutorials. In this tutorial we will be downloading v3.2.

# Windows
## Download and Unpack OpenCV
1. Download OpenCV for Windows
2. Unpack self-extracting archive with admin rights
3. Move the _opencv_ folder to your desired location
4. Set the OpenCV environment variable and add it to the systems path

## Setting the OpenCV environment variable
1. Open CMD prompt with admin priveliges
2. Run the following commands. _Ensure that the directory is the same as where you placed your opencv folder_
> setx -m OPENCV_DIR D:\opencv\Build\x64\vc14
3. You can check to see if the environment path has been set by navigating your explorer to:
> %OPENCV_DIR%\bin

## Using the Library (Visual Studios)
1. Create a new C++ project
* Select **Console Application**
