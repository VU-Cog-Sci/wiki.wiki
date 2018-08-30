# Save data path in .bash_profile
In order to avoid writing the whole path to the dataset every time we want to open it, we can save the path as a variable in the terminal. To do this, we first have to open the dotfile .bash_profile. 
For MAC OS X, this can be done by navigating to the home directory and, then, making all dotfiles visible by pressing SHIFT + COMMAND + DOT. Now, look for the .bash_profile file and open it with a text editor. Alternatively, you can also open `.bash_profile` using the terminal by navigating to it and opening it with a terminal text editor (e.g. nano, vim).

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image4.png)

Once you opened the file, copy in the absolute path to the freesurfer folder, e.g.:

`export sub_path=/Users/UserName/PathToProject /ProjectName/derivatives/freesurfer`


# Load the data
To cut the brain, we use tksurfer, based on (and installed with) Freesurfer. The steps are based on their guide: (https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferOccipitalFlattenedPatch).
 
 
Navigate to the folder of the dataset, e.g.
 
```cd $sub_path```
 
Open the dataset using tksurfer, the subject id, hemisphere, and optional parameters:
 
```tksurfer sub-002 lh inflated -curv -annotation aparc.a2009s```
 
The example code above will load the third subject (sub-002), left hemisphere (lh), inflated (inflated), showing ‘curvature’ (-curv), which means that grey and white matter boundaries are projected onto the inflated brain. Last but not least, it loads annotations from a brain atlas (aparc.a2009s).
 
The loaded data should look like this:

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image8.png)

Also, the tools section should look like this:

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image2.png)

Here are the most important buttons for cutting:
1. Curvature: Turning curvature on and off (in the image above, curvature is hidden by the brain atlas).
1. Turning the brain atlas on and off
1. Cutting a line
1. Cutting a closed line
1. Fill Uncut Area
1. Degree of Rotation: With the arrow buttons above, you can rotate the brain in space. The bar to the left can be used to change the degree of rotation per click on the arrow buttons.
1. The label shows the name of the brain region that the mouse is hovering over at that moment. We will use the names of brain regions in combination with the brain atlas to locate the cutting points.

# Cutting the brain
We used an example flatmap from [http://gallantlab.org/huth2016/](http://gallantlab.org/huth2016/) as a template for the cutting locations to standardize the output images. We will make six cuts in total. Note that the cuts extend to the outer edge of the medial wall where the lateral surface would begin. There are no cuts on the lateral surface.
For each cut, select the points (left-click) and then press the Cut icon (button 3). 
Make the points fairly close together; if they are too far apart, the cut fails.
Furthermore, when you click on the brain, you will see stars appearing at the position you clicked on (see below).  

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image3.png)

Make sure that when you create lines, do not click on an already existing star or an already created line (this can especially happen in the last step) because this will make the cut fail.

Let’s start with the lines:
 
1.     Turn off the brain atlas (button 2) to see the brain’s curvature. Then look for the calcarine gyrus. Start cutting at the calcarine gyrus (at the edge of V1) and follow it until the first sulcus appears, then go straight until the midbrain.
            
Click on button 3 to cut a line.
![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image11.png)

2.     Turn on the brain atlas (button 2) and look for the precuneus. Start cutting at the location where precuneus, paracentral and parietal superior meet. Go from that point along the precuneus down to the center.

Click on button 3 to cut a line.
![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image1.png)

3.     Next, draw a line from the corner of the lateral view (G_Front_sup), passing between cingular medial posterior (blue) and cingular medial anterior (dark blueish) to the midline.
 	
![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image5.png)

Click on button 3 to cut a line.
 
4.     Start at the intersection of front superior gyrus/ front middle gyrus and a draw line passing through trans_frontopol., then going along the line of the G_rectus down to the center of the brain.

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image10.png)

Click on button 3 to cut a line.
 
5.     Start at around half length of the temporal inferior(light yellow) and go through it towards the temporal pole (yellow), then passing through the temporal pole and go to the midline while passing temporal superior polar plan(light green).

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image6.png)
	
Click on button 3 to cut a line.
 
6.     Start cutting from the top the corpus callosum and cut around the corpus callosum including the subcallosal part and all non-annotated areas (including hippocampal gyrus), going back up to the top of the corpus callosum. As stated above, make sure not to click on any of the already cut lines because then the cut will fail.

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image7.png)
 	
Click button 4 (cutting a closed line).
 
7.     As the last step, click on an area outside the closed line, then click on button 5 (Fill Uncut Area) and you should get the black filling shown below.

![UI](https://github.com/VU-Cog-Sci/wiki/blob/master/imgs/flatten/image9.png)

# Saving the cuts
To save the cuts, Select File->Patch->Save Patch As as with the following name:
            
            `lh.full.patch.3d`
 
for the left hemisphere and
 
            `rh.full.patch.3d`
 
for the right hemisphere.
 

# Calculating the flatmap
Navigate to the surface folder (…/derivatives/freesurfer/subjectNumber/surf/), e.g.
 
```cd $sub_path
cd sub-002/surf```
 
Then, run the following command (preferably on Aeneas and in a tmux):
 
```mris_flatten lh.full.patch.3d lh.full.flat.patch.3d```
 
for the left hemisphere and:
 
```mris_flatten lh.full.patch.3d lh.full.flat.patch.3d```
 
for the right hemisphere.
 

# Check if it worked
To check if it worked, just load the created flatmap into tksurfer, like:
 
```tksurfer sub-002 lh inflated -patch lh.full.flat.patch.3d -curv```
 
 
 
