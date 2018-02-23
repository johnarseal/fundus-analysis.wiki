Detecting center line using a naive raster-scan fashion. The code is in center_line.py  

we make a statistics of 20 test images about their resulting center line points.  
The segments(8-connect) of centerline is 389 per images.  
We also draw a cumulated distribution of center line segments, and then decide to use the threshold of 10 to remove any centerline segments whose area is smaller than 10.

