The following step require that you have already generated a file called "output.dat" with the script "to_dat".

To analyze the trajectory we need to read the file that contain and put the data into the memory.
To do that we use the following code:

    #include "polymer_lib.h"
    int main(){
     // Here we read, convert and load the input file called output.dat 
     string s;
     int num_frames, num_atoms_sim;
     double *temp_data;
     s="output.dat";
     frames_atoms_size(s, num_frames, num_atoms_sim);
     temp_data=new double[num_atoms_sim*num_frames*coords];
     load_matrix(temp_data, s);
     
     return 0;
    }

Congratulations! With this small piece of code you have loaded the file into one dimensional array.
The routine "frames_atoms_size" initialize the two variables "num_frames" and "num_atoms_sim", these two variables contain respectively the number of frames and the number of atoms in the simulation.
After this the routine "load_matrix" put in the array "temp_data" the trajectory contained in the file "output.dat".
To compile the code one have to use the following command:  
g++ -fopenmp -O3 -llapack  namefile.cpp Tstatistic.cpp -o namefile_out  
We will explain later the use of "Tstatistic.cpp", for the moment consider it as an essential external file useful to compile your file.

