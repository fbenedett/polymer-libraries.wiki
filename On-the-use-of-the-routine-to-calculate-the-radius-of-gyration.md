One of the most useful information in polymer physics is the concept of radius of gyration.
Polymer-libraries offers two overloaded function to calculate this quantity. 
One is:  
double radius_gyration(long current_frame, long num_atoms, double *alval)  
that takes as argument the frame at which the radius of gyration has to be computed, the number of atoms and a vector that story the trajectory.  
The second routine is more general and it could be applied to a subsection of a given chain or, in case of different chains/objects present, to the interested section that one want to study.
This second routine is:  
double radius_gyration(long current_frame, long num_atoms, double *alval, long start, long end)  
the arguments are similar to the first routine but two more variables appear in the function, they are "start" and "end".  "start" and "end" represent the indexes of the section of chain/object that one want to analyze.
