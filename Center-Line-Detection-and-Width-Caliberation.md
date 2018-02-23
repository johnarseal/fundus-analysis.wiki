Detecting center line using a naive raster-scan fashion. The code is in center_line.py (both 4-connect and 8-connect definition of internal pixels can be found, currently we are using 8-connect)  

we make a statistics of 20 test images about their resulting center line points.  
There are 389 centerline segments(8-connect) per images.  
We also draw a cumulated distribution of center line segments, and then decide to use the threshold of 10 to remove any centerline segments whose area is smaller than 10, because this removes 10% (intuitively choose 10%) of total segments
![cumulated distribution of segments centerline](https://github.com/johnarseal/fundus-analysis/blob/master/centSeg_stat_cum.png)  
In the picture below, green dots are the centerline we want to remove (area smaller than 10)  
![](https://github.com/johnarseal/fundus-analysis/blob/master/01_test.png)  
After removing small segments, there are 106 centerline segments(8-connect) per images.  
