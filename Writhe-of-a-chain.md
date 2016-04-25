A proper definition of writhe can be found in wikipedia:  https://en.wikipedia.org/wiki/Writhe  .
In the simulations where the polymer torsion is considered it this quantity can be useful.  Simulations that want to reproduce DNA behavior may want to calculate this quantity (as also the twist of a chain).
Polymer-libraries offer several routine to compute this value for a chain (open or closed), let's see them:

double writhe_of_frame(double *chain_x, double *chain_y, double *chain_z, long NbSegments)  
This routine take three arrays as input and the size of the chain (NbSegments).  It assume a closed configuration (rings or knots).  It return a double value that contain the writhe.

double get_writhe(int pos1,int pos2,vector<double> &x,vector<double> &y,vector<double> &z)  
This routine is more general, it allow to measure the writhe of a given chunk of a chain.  Vectors x,y,z contain the coordinate of the curve that one want to measure, pos1 and pos2 are the indexes relative to the vectors, that one want to measure.  If pos1 is zero and pos2 is the size of the vectors (the three vectors must have the same size, we refer to this size as "N") then the routine assume a circular (close) geometry. If pos1>pos2 this make the algorithm assume again a closed geometry and will make it take subchain from pos1 to 0 and from 0 to pos2.