## Step By Step Guide
### Step 1.
Make sure that you have a file called predictor.dat in the same directory as the affign.exe executable, this is necessary for face prediction and landmark detection.   

### Step 2.
Launch Affign and select the input and output directories using the appropriate browse buttons.

The input directory should contain the images that you want to align in the order that you want them aligned. **The first valid image of this directory is important.** This is the reference image, and after the alignment process finishes, all aligned images will have the same size (height & width) and the faces will appear in the same location as the reference image. Affign will automatically try to find a valid reference if the first image is not valid. If you want the resulting images to be a certain size, then ensure that your reference image is the right size.   

Note that the images in the input directory should remain unchanged, and altered copies are saved to the output directory. The output directory should be a different directory where you want the aligned images to be generated (unless you want all images to be in the same directory). As of version 0.1.1 the names of the output files will be the original name of the image with "_aligned" appended to it.

![dirselect](https://i.imgur.com/eS7Pc9O.png)

### Step 3.
Configure the alignment process by clicking on the "Configure" button. A window should appear with options for the resulting images.   

* First choose if you want your images to be automatically compiled into a video or to be saved as individual image files. This is done by clicking the radio buttons labelled either "Output as a Video" or "Output as an Image Sequence"   

* The aptly named "Image Sequence File Extension" drop down menu only affects the file extension when outputting to an image sequence. The file type for video depends upon the codec used (talked about later) but for now I believe OpenCV, and therefore Affign, **only supports the .avi format for videos**.   

* The "Video Name" and "Video Frame Rate" only take affect when outputting to video. The default video name is "default" and therefore an outputted video will be called "default.avi." The frame rate affects how fast you want new frames to be displayed in frames per second.   

Once you are done configuring as you please, click "OK" to save your configuration. If you restart Affign you will need to change the configuration again.   

![configuration](https://i.imgur.com/8g99EnR.png)

### Step 4.
Click the "Process" button when you are ready to generate your aligned images. Affign will display text to the log at the bottom of the screen with details of the operation. If you want to stop the process early, click the "Stop" button. This should not be necessary otherwise.   

If you opted to output as a video, then a codec selection window should appear (see below).   

![codec](https://i.imgur.com/PEQZ5fs.png)

This is OpenCV's default codec selector, which should detect codecs that exist on your computer. Pick the codec you want and configure it if needed. Unfortunately, there is no guarantee that you will have a codec that works properly to produce a playable video, but I suggest trying the available ones on small sets of images (you don't want to waste time on thousands of images if it won't work) until you find one that works. If you don't, then don't worry as you are still able to output as a sequence of images and compile them into a video yourself. There are many tools to do that, and I suspect many people will want to compile the video themselves in their video editor of choice.   

If you did output as video and found a codec to use, then click "OK" when you are ready to continue processing. Otherwise the process should continue on its own. Let the process run until completion, which is pictured below.   

![completed](https://i.imgur.com/jjlw2E4.png)

Your images or your video should now be available in your output directory, along with a handy file called "log.txt" that gives you some details about the process. Remember that facial detection doesn't always work, so if any images failed then they will not be included with the other files. But, the names of those images will be included in log.txt so you can still align them by hand if you so desire.

![output](https://i.imgur.com/hU5whUK.png)

## Tips
### Use Cases
Affign cannot be used to align all images magically! It works by detecting the face and using the positions of facial landmarks to 'move' an image into the right spot. This means it need to detect your face, and the shape predictor is trained for faces that are facing the camera directly. This prevents Affign from working as expected in a few situations:   
* If your project includes pictures that do not show a clear, front-facing image of your face, then these images might fail to be detected.
* If your project contains images that contain multiple faces, then Affign will skip the image as it does not know which to use.