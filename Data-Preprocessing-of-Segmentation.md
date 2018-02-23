Firstly, extract only the green channel

Then, Mainly tried 2 contrast-enhancement pre-processing methods, they are  
1. Histogram equalizer
2. A filter-based contrast enhancement. Use the name supPoly (suppress-poly enhance) in code  

There is no clear clear improvement.

But then we still pick the 2nd enhancement and do the masking to eliminate noise in the black background, as well as border elimination(blur the border)  
From the training log we can see the performance improved for 1%~2%, and the converging rate also increase.  
The final resulting images are marked as mpe, abbreviation for (mask-poly-elimination)  
A sample image is shown below  
![training sample](https://github.com/johnarseal/fundus-analysis/blob/master/23_training.png)

After Segmentation, we remove small segments whose area is smaller than 1% of the total segment area
