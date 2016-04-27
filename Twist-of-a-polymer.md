Before discussing the routines that analyze the twist of a polymer we need to discuss the current implementation of the polymer model that we are using in our simulations.
To constrain the torsion of a beaded chain we had to add a reference frame to each bead.  This reference frame is composed of four not-selfavoiding beads.  The details about the beads and the potentials involved are described in 
the following paper nar.oxfordjournals.org/content/43/4/2390 (supplementary material go in details).
The 4 beads that form the reference frame for a given bead are connected trough two perpendicular dihedral angles to the following reference beads.  If we look at the image we can establish two dihedral potentials.  One between the beads P<sub>1</sub>1C1C2P<sub>1</sub>2  and a perpendicular one between P<sub>2</sub>1C1C2P<sub>2</sub>1.  The other beads are there for symmetry since the phantom beads are not mass-less and friction-less.

![](https://github.com/fbenedett/polymer-libraries/blob/master/img/segment.png)

To calculate the twist of a polymer, in our case, we need also the position of the phantom beads.  In particular we need axial beads and one of the periaxial.
The selection of the periaxial bead it should follow a rule, if we call C1 to Cn the axial beads, then P<sub>1</sub>1 to P<sub>1</sub>n the first sequence of periaxial beads, we should always take this sets of beads to calculate the twist.  It would be an error to use mixed periaxial beads like P<sub>1</sub> and P<sub>2</sub>. 

To analyze the twist of a given section we then need the positions of its phantom beads.
One of the function that allow us to calculate the twist is:
`double get_twist(int pos1, int pos2, vector <double> &chain_x, vector <double> &chain_y, vector <double> &chain_z, vector <double> &ph_x, vector <double> &ph_y, vector <double> &ph_z, vector <double> &th_x, vector <double> &th_y, vector <double> &th_z)`
The function take two integer values: pos1 and pos2.  These values indicate which section of a given segment/polymer/beaded chain we want to analyze.  ph_x,y,z  are the vectors that contain the coordinates of the axial phantom beads of the segment.  th_x,y,z are the vectors that contain the coordinates of the periaxial phantom beads of the segment/polymer/beaded chain.
The routine will consider a closed topology when pos1 is 0 and pos2 is N+1, where N is the size of the beads in the segment.