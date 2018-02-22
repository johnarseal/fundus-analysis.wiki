Firstly, extract only the green channel

Then, Mainly tried 2 data pre-processing methods, they are  
1. Histogram equalizer
2. A filter-based contrast enhancement. Use the name supPoly (suppress-poly enhance) in code  

There is no clear clear improvement.

Then we do the mask using the mask image and border elimination(blur the border).  
The final resulting images are marked as mpe, abbreviation for (mask-poly-elimination)