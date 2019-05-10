### Path Tracer for Solid Edge
**Description:**
Creates a curve trace path in Solid Edge Drafting by tracking existing points through a range of motion.  
[YouTube Demo](https://www.youtube.com/watch?v=io0iQNUN_Dk)  
Curves will be created by using the point locations at the step interval specified.  
If the points are too close together it may result in a failure to create the curve so a Min. dist value is required.  
So if the distance from the last point to the current point is less then that value then it is skipped.  
The slider can be used to preview the motion before processing.  
Raw point data will also be output to the Documents folder. This is useful in the `CurveByTable `command in part modeling.  
The CSV files are created using the system name of the points so the names don't collide.  
![](https://github.com/LMGiJason/PathTracerForSolidEdge/blob/master/PathTracer2.png)