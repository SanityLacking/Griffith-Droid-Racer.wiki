# Download and Unpack OpenCV
1. Download OpenCV for Windows
2. Unpack self-extracting archive with admin rights
3. Move the _opencv_ folder to your desired location
4. Set the OpenCV environment variable and add it to the systems path

# Setting the OpenCV environment variable
1. Open CMD prompt with admin priveliges
2. Run the following commands. _Ensure that the directory is the same as where you placed your opencv folder_
> setx -m OPENCV_DIR D:\opencv\Build\x64\vc14
3. You can check to see if the environment path has been set by navigating your explorer to:
> %OPENCV_DIR%\bin
