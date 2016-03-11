In molecular dynamic simulations the concept of "periodic box" is used very often.  A periodic box is a simulated space with a given geometry (usually cubic but it can have other geometries) where if a chain "exit" from a side it reappear on the opposite side.  An illustration of this space is given in the image.  Have a periodic box means that our molecules may feel the presence of their copies.  
  
  
![](https://github.com/fbenedett/polymer-libraries/blob/master/img/periodic_boundary_conditions_explained.png)

Often the molecular dynamic programs offer an option to unwrap the molecules but in particular cases it may be dangerous if the software does not do it in the proper way.
Polymer-libraries offer a routine to unwrap the chains.  this routine works well with linear and circular chains since its logic assume a consecutio of position and indexes (i.e. two consecutive indexes are bonded).
It is possible to use the same routine for more complex cases, although, to do this, this would need some adjustments.
Considering the code that we had in the previous section we could remap a chain in the following way:

    double sizebox_x=100.0, sizebox_y=100.0, sizebox_z=100.0;
    remap_noboundary(data, num_frames, num_atoms, sizebox_x, sizebox_y, sizebox_z);

Where sizebox_x y and z represent the size of your box (in this example the box was a cube with side 100).
