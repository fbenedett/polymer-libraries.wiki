In molecular dynamic simulations the concept of "periodic box" is used very often.  A periodic box is a simulated space with a given geometry (usually cubic but it can have other geometries) where if a chain "exit" from a side it reappear on the opposite side.  An illustration of this space is given in the image.  Have a periodic box means that our molecules may feel the presence of their copies.  
  
  
![](https://github.com/fbenedett/polymer-libraries/blob/master/img/periodic_boundary_conditions_explained.png)

Often the molecular dynamic programs offer an option to unwrap the molecules but in particular cases it may be dangerous if the software does not do it in the proper way.
Polymer-libraries offer a routine to unwrap the chains.  this routine works well with linear and circular chains since its logic assume a consecutio of position and indexes (i.e. two consecutive indexes are bonded).
It is possible to use the same routine for more complex cases, although, to do this, this would need some adjustments.
Considering the code that we had in the previous section we could remap a chain in the following way:

    double sizebox_x=100.0, sizebox_y=100.0, sizebox_z=100.0;
    remap_noboundary(data, num_frames, num_atoms, sizebox_x, sizebox_y, sizebox_z);

Where sizebox_x y and z represent the size of your box (in this example the box was a cube with side 100).
This kind of remapping can be used, as illustrated, for a simple linear or circular chain, for multiple molecules the code become more complex.

For this purpose we have the routine "remap_part".
First we need to know, exactly, which indexes we want to remap.  These indexes must belong to an object like a string or a ring.  The following example is given for a system composed by a given number of rings ("n_loops") of the same size ("total_atoms_per_ring").  
  
    #pragma omp parallel for shared(data)
    for(int numf=0; numf<num_frames;++numf){  //looping on the frames
      double *chainx=new double[totalatoms_per_ring];
      double *chainy=new double[totalatoms_per_ring];
      double *chainz=new double[totalatoms_per_ring];
      int start_coord=numf*num_atoms*coords;   //the starting coordinate for the current frame (corresponding to the first coordinate of the first bead of the system) for "data" is given by num_frames*total_number_of_atoms*number_of_coordinates
      for(int nl=0;nl<n_loops;++nl){          //looping on the rings
        int l0;
        for(int k=nl*totalatoms_per_ring, pos=0; k<nl*totalatoms_per_ring + totalatoms_per_ring, pos<totalatoms_per_ring;++k, ++pos){
          l0=start_coord + k*coords;
          chainx[pos]=data[l0];
          chainy[pos]=data[l0+1];
          chainz[pos]=data[l0+2];
        }
        // remapping the chainx chainy chainz
        remap_part(chainx, chainy, chainz, totalatoms_per_ring+1, sizebox_x, sizebox_y, sizebox_z); 
        // putting back in data the chain that we have remapped
        for(int k=nl*totalatoms_per_ring, pos=0; k<nl*totalatoms_per_ring + totalatoms_per_ring, pos<totalatoms_per_ring;++k, ++pos){
          l0=start_coord + k*coords;
          data[l0]=chainx[pos];
          data[l0+1]=chainy[pos];
          data[l0+2]=chainz[pos];
        }
     }
     delete[] chainx;
     delete[] chainy;
     delete[] chainz;
    }

In this way we can remap multiple rings or string of the same size.  It is possible to remap multiple objects of different sizes but at this point the code become even more complicated and eludes the objectives of this guide.



