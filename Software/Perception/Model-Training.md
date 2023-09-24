Scripts are in the [mrobosub_ml ](https://gitlab.eecs.umich.edu/mrobosub/mrobosub_ml)repo

* Use VideoToImages.py to turn GoPro videos into images
  * usage: python3 VideoToImages.py PATHTOVIDEOFILE \[wb\]
* Use Preprocessing.py to resize image to desired size
* Use LabelBox to generate a JSON file for training
* Use LabelAndPartition.py to turn JSON file into image (png files, moves original image files) and label (.txt files) path
  * usage: python3 generateTrainingFiles.py \[JSONFILE\]