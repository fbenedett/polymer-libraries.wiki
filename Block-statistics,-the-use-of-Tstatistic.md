For the current page we refer to the note:  
"Error analysis in Monte Carlo", http://scalettar.physics.ucdavis.edu/michigan/erroranal.pdf  .  
Even if we don't use Monte Carlo methods here we find a similar problem.  The data that we generate is correlated. This mean that the estimation of the errors (variance) for a given observable should be carefully evaluated.  The note we cited explain the theoretical basis of our code.  To take care of this problem the library Tstatistic was created.  The library is composed by two files: Tstatistic.h and Tstatistic.cpp.

Imagine now to have a vector of data, it can be a list of radius of gyration values for a given molecule.  These values have the characteristic of having being generated from a trajectory in a sequential way.  This means that two consecutive values of the radius of gyration represent the molecule in two consecutive temporal moments.  These values are the perfect example for our Tstatistic.


`#include "polymer_lib.h"`  
`... //more include and other code`  
`int main(){`  
`... // more code, to read a file or a trajectory`  

`Tstatistic a;  // declaring a Tstatistic object`  
`for(int i=0; i<Rgvect.size();++i)`  
  `a.Add(Rgvect[i]);  //adding to the Tstatistic object a list of values`  

`int best_bin=a.Get_koptimal();`  
`double MeanSq=a.GetMeanSquare(best_bin);  //obtaining the best estimation of the Mean Square`  
`double aver=a.GetAverage(best_bin);`  

With this code we have created and used a Tstatistic object to correctly estimate the mean square (also the average can be estimated but it's not different from the traditional one).  Internally, Tstatistic, contain a list of bins, each of them offer an estimation of the error.  Using the function "Get_koptimal()" we point to the best bin that estimate the error.

Tstatistic offer also the possibility to store the current status of the statistic on a file such that, if another consecutive chunk of data is generated, it would be possible to extend and improve the statistic.

To save a statistic from a Tstatistic object (in this example "a"):

`ofstream outfile;`  
`outfile.open("saved_stat.txt");`  
`outfile<<a;`  
`outfile.close();`  

Load a previous state of a given statistic can be done in a similar way:  
`ifstream infile;`  
`infile.open("saved_stat.txt");`  
`infile>>a;`  
`infile.close();`  
