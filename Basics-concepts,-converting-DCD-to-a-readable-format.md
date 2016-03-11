To convert a trajectory generated with HooMD-Blue we developed a small script that generate a x,y,z list of coordinates for each particle, the script is called "to_dat" and its code is the following:

    #!/bin/bash
    
    #usage: script xmlfile dcdfile outputfile
    xmlfile="$1"
    dcdfile="$2"
    outputfile="$3"
    tmpfile=${outputfile}.psf.tmp
    #pathtoscript=${0/to_dat/} #"/home/fbenedet/hoomd_simulations"

    #convert xml file to psf
    vmd -hoomd "${xmlfile}" -dispdev text -eofexit -args $tmpfile <<EOF
    set dest [lindex \$argv 0]
    animate write psf \$dest waitfor all
    EOF

    #use catdcd to convert to xyz trajectories file format, and awk to convert it to simple xyz 
    catdcd -o  >( grep -v generated |awk 'BEGIN{natoms=-1}{if(NF==1&&natoms<0){natoms=$1;print natoms};if(NF==4)print $2,$3,$4}'  > "${outputfile}" ) -otype xyz -s $tmpfile -stype psf ${dcdfile}

    rm $tmpfile


In this script you can see that we are using vmd with the option "-hoomd", in fact this script is specific for HooMD trajectories.
The file should be made executable and it should be used as following:
    ./to_dat trajectory.xml trajectory.dcd output.dat

The script require: VMD and catdcd installed in your /usr/bin/ directory.

Let's give an example for the output format.  To make the example easy let's imagine a system composed by three particles at two different time frames.   The output would be the following:
3
x1_t1, y1_t1, z1_t1  
x2_t1, y2_t1, z2_t1  
x3_t1, y3_t1, x3_t1  
x1_t2, y1_t2, z1_t2  
x2_t2, y2_t2, z2_t2  
x3_t2, y3_t2, x3_t2  

In the first line we can read the number of particles in the simulation.  Using this number and the number of lines we can calculate the number of frames in the trajectory.
"xn", "yn" and "zn" represent the x,y,z coordinate of the particle with index "n" (notice that they are sort) and "tn" represent the time frame.  Obviously in a converted file you will have only three column of numbers with no indication of the frame but since they are sorted it is possible to understand at which frame a give line correspond.

Once we have the converted file we could start to use the C++ code to import the coordinate in an array.

As we said the script "to_dat" was developed for HooMD-Blue although, with some changes, it can be used for any other molecular dynamic software.
