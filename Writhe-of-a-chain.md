A proper definition of writhe can be found in wikipedia:  https://en.wikipedia.org/wiki/Writhe  .
In the simulations where the polymer torsion is considered this quantity can be useful.  Simulations that want to reproduce DNA behavior may want to calculate this observable (as also the twist of a chain).
Polymer-libraries offer several routines to compute this value for a chain (open or closed), let's see them:

`double writhe_of_frame(double *chain_x, double *chain_y, double *chain_z, long NbSegments)`  
This routine take three arrays as input and the size of the chain (NbSegments).  It assume a closed configuration (rings or knots).  It return a double that contain the writhe.

`double get_writhe(int pos1,int pos2,vector<double> &x,vector<double> &y,vector<double> &z)`  
This routine is more general, it allow to measure the writhe of a given chunk of a chain.  Vectors x,y,z contain the coordinate of the curve that one want to measure, pos1 and pos2 are the indexes relative to the vectors that one want to measure.  If pos1 is zero and pos2 is the size of the vectors (the three vectors must have the same size, we refer to this size as "N") then the routine assume a circular (close) geometry. If pos1>pos2 this make the algorithm assume again a closed geometry and will make it take subchain from pos1 to 0 and from 0 to pos2.
Also in this case the function return a double value that contain the writhe of the chain selected.

There is one last function that involve the estimation of the writhe, this routine is more complex compared to the others two.  In this case we want to calculate the writhe around a given bead of a chain.  To do that we consider a range of indexes (a symmetric window) around a given index.  This procedure is repeated for every bead/index in the chain.  The geometrical assumption are complex here.  Since the routine estimate the writhe for a given window around a given index there may be multiple cases.   If the indexes of the window around a given point are bigger than the size of the entire chain then the writhe obtained will be like if the chain is closed.
This behavior make sense if the chain is closed, in fact if we want to estimate the writhe around the last point of a chain (let's say the point N-1) we will need to consider the points in the window "N-1-half_window_size" and "0+half_window_size" (the start of the chain).  In case the chain is not closed one will have to ignore the first and the last values corresponding to some indexes.
In all the cases where the indexes for the window are bigger than 0 and smaller than "N" (size of the chain) we are in cases where the topology of the chain does not matter.  
The routine for this is:
`void get_writhe_new(vector<int> half_windows_sizes,const vector<double> &x,const vector<double> &y,const vector<double> &z,vector<vector<double> > & writhe)`  
Where half_windows_sizes is a vector that contain all the size we are interested in, the vectors x,y,z that contain the coordinates of the chain and a final vector of vector that will store all the values of writhe for a given position for a given window size.



