Welcome to the MultiModalRegistration wiki!

- Abstract Submission Deadline 	May 05 01:00 PM PDT
- Paper Submission Deadline 	May 12 01:00 PM PDT

## Data sets

### Eliceiri's data set

Images are at Joakim's machine under:
**/home/elisabeth/HighRes_Splits.zip**

The folder contains a few folders, and it would be great if you could do the following:

- **"CNN_Training"** (40 images)
- **"CNN_Validation"** for any hyper parameter tuning we need for the proposed method or the GAN training. (25 images)
- **"Registration_Tuning"** for any hyper parameter tuning of registration methods (7 images)

In these folders the images are 2048x2048, each a pair of brightfield and SHG, they would belong by naming like for example "1B_A2_BF.tif" and "1B_A2_SHG.tif", so the first part is the image name and the last gives you which modality - BF or SHG. They are all perfectly registered and of the same size.

For final evaluation we have the folder **"Registration_UltimateTesting"** and in there the following folders:

- **"Both_Transformed_and_References_Patches"** (134 images)
- **"RotationOnly_Transformed_and_References_Patches"** (134 images)
- **"TransformationOnly_Transformed_and_References_Patches"** (134 images)

Here the naming differs a bit, as that at the end of the filename there's either a "_R" or a "_T" for reference or transformed image. Again there's two of each modality. These images are only 834 × 834 to avoid any border effects due to the transformations.

The transformations performed on the images: 

- **"RotationOnly_Transformed_and_References_Patches"**: random rotations in [-60,+60] degrees
- **"TransformationOnly_Transformed_and_References_Patches"**: random translations in [-614,614] pixels (~=[-30,30]% of original image size)
- **"Both_Transformed_and_References_Patches"**: both such rotations and translations

For all three, the transformations are picked in random, but such that a third of them qualifies as "small transformations", a third as "medium" and a third as "large". 
- **"Small"** is defined by a transformation that results in an average displacement of corners <100px
- **"Medium"** is defined by a transformation that results in an average displacement of corners in [100px, 200px]
- **"Large"** is defined by a transformation that results in an average displacement of corners >200px





### Zurich data set

## Evaluation of Registration

Results tables can be found [here.](https://docs.google.com/spreadsheets/d/1E91v8KGmwibnIe6uYzKiNUQMrGkTyB5ShEgfMMGDGJA/edit?usp=sharing)

To evaluate the quality of our feature representation, we perform the following registration tasks:

- Johan's method on latent spaces resulting of the proposed method, both ways: L1->L2, L2->1
- Johan's method on image translation by pix2pix: generated HE -> original HE, generated SHG -> original SHG
- Johan's method on image translation by CycleGAN: generated HE -> original HE, generated SHG -> original SHG
- MI on latent spaces resulting of the proposed method, both ways: L1->L2, L2->1
- MI on image translation by pix2pix: generated HE -> original HE, generated SHG -> original SHG
- MI on image translation by CycleGAN: generated HE -> original HE, generated SHG -> original SHG
- SIFT on latent spaces resulting of the proposed method, both ways: L1->L2, L2->1
- SIFT on image translation by pix2pix: generated HE -> original HE, generated SHG -> original SHG
- SIFT on image translation by CycleGAN: generated HE -> original HE, generated SHG -> original SHG
- Elicieri's method

Further possibilities: UMDRIT (-> content/attirbute splitting + registration of latent spaces), but it's a bit out of the story line of that we find representations that are good enough to facilitate monomodal registration.

## Evaluation of Equivariances
Still needs some discussion.

## Evaluation of "Channel-Control"
Still needs some discussion. Maybe improved registration by Johan's method?

## Evaluation of Hyperparameter Stability
Still needs some discussion. 


## Milestone 1
https://github.com/elisabethwetzer/MultiModalRegistration/milestone/1
