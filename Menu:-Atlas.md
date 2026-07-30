Atlas: align slices to Allen CCF mouse atlas

## Choose histology atlas slices

Select slices in the CCF atlas corresponding to each slice. 

This brings up a new interface displaying a slice in the CCF atlas: 

**Steps to choose CCF slices:**

* Scroll wheel = move the CCF slice in/out of plane (**shift+scroll = scroll faster**)

**1. Set atlas tilt (i.e. slice plane) with the top row "tilt" buttons** 

This sets the plane at which the brain was sliced. This assumes the whole brain was sliced on the same axis.

It's usually easiest to set this on the slice with the largest asymmetry, e.g. if the left and right hippocampus are noticeably different sizes on a slice.

Use the lower-left buttons "Previous/next histology slice" to navigate to the most asymmetrical histology slice: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/3adef6d6-6db8-455b-b3cc-a1399a3c4ac8" />

Use the **scroll wheel** to move the atlas slice in/out of the plane until it's similar to the histology slice: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/d6d48873-8e57-4dea-a135-5efbed7e2edc" />

Press the **tilt buttons** above the atlas slice, combined with the **scroll wheel**, until landmarks on the atlas slice match the histology slice: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/51a07ae4-087f-4ba2-8831-3ccdda6819e3" />

Once you're happy with the tilt, **do not change it**, unless you want to re-set all of the slices later.

**2. Select atlas slice for each histology slice** 

Navigate to the first histology slice: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/76e16797-79c2-4790-9d58-8fb9a93cc6f7" />

Use the **scroll wheel** to find the closest matching atlas slice for that histology slice: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/70e2809d-3523-4352-82ab-2d311f37be0f" />

When you're happy with the match, press "Set slice". Note that this sets the title to green and labels the slice as SET: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/f3c5daeb-e2ad-4611-85e1-db5f577a058f" />

Repeat the process for other slices. 

**Recommended quick process:** the **Interpolate slices** button interpolates the distances between all SET slices, and applies to all NOT SET slices. You can therefore SET the **first** and **last** slices, then press **Interpolate slices**, and all slices are now SET: 

<img width="1007" height="300" alt="image" src="https://github.com/user-attachments/assets/0fcf4d05-43b9-4760-978b-8bd9ac4d41df" />

After interpolating, navigate through all slices, and adjust the slice and press SET to fine-tune if necessary. 


**3. Save slices (and auto-align atlas to histology)** 

Once all slices are set, close the atlas slice chooser (press X in the top-right corner), and confirm saving slices: 

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/986617aa-4aa6-4b8d-8ea8-fc06ae5a31fe" />


To run first-pass auto-alignment between the atlas and histology, choose "Yes" in the next dialog box: 

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/c37cdea8-b319-458e-9a65-bd6af52ed85e" />


After auto-aligning, an overlay of histology and atlas will be displayed to give an idea of success: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/9008dd75-8385-4cdf-9e03-c21173ddf337" />


## Align atlas slices to histology

### Automatic

Automatic alignment is usually done after choosing atlas slices, but can be run (or re-run) from this menu item. 

Automatic alignment is done by estimating an affine transformation from the atlas slice to a grayscale version of the histology image. The two images need to be roughly similar for this to work, so will likely not work on a partial slice, or with a fluorescence image in which most of the anatomical slice features are not visible. 

**To improve fit:** This alignment relies on finding a threshold to detect the slice from the background, which is done using the currently set color limits. If the slice and background are too similar (e.g. a brightfield channel is included), try adjusting the brightness until the slice is more clearly distinct from the background:

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/53a5742a-b981-4975-9db8-9b61aac01e62" />


### Manual

Manual alignment is done by selecting corresponding points on the histology and atlas slices. This is done by nonlinear fitting, and overwrites the automatic alignment. 

This can be done on any subset of slices. To manually align: select this menu item, then click corresponding points on each slice to adjust the fit: 

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/f91ca80a-46b1-43d6-9b6c-564c04c47161" />

A minimum of 4 matched points are required. You can select multiple points on a slice at a time, as long as those are clicked in order on the other slice (e.g. you can click 3 points on the histology slice, and then the 3 corresponding points on the atlas slice). 




