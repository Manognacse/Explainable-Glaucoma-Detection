# Dataset and data handling

This project uses RIM-ONE DL. The report describes 485 images: 311 development images
(195 normal, 116 glaucoma) and 174 held-out images (118 normal, 56 glaucoma).
Expert optic-disc and optic-cup reference segmentations were used for the main
handcrafted-feature evaluation.

The dataset images and reference segmentation masks are **not redistributed** in this
repository. Obtain them from the dataset's official distribution source and follow its
terms and any applicable access conditions. Update notebook paths for your own Colab
or local environment.

The report describes the held-out partition as coming from a different data-capture
source from the development partition, but it is still within RIM-ONE DL. This is not
validation on a separate external dataset. The report also notes that patient overlap
could not be verified.
