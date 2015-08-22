## Classes General

The classes for the GEOLSsim are listed in this page. The page is build ongoing, therefore the first information for all classes is always the date of last editing.  

## Class: Brushfunction_01.java

## Class: Brushfunction_02.jave
This program implement a Matrix - Cluster. The second version of the brush function, here a random calculation is added. The user enter the cluster size, number of applied forces. After a sequence of Clusters will be given in the output, later this matrix should shown graphically.  

Input Variables: Width, Length and Applied Force Sequence Size  
Output: Cluster Matrix numerically and graphically, one per Force 

Backbone is a 3D array, this can be implement as a hexagonal pattern too, as describe in Sciddica

Methods:  
public static void Gm() - method for the "Good" bye task  
public static void PrintMatrix(double[][] ForceMatrix, int MB, int ML) - print the transfer cluster  
public static double[][] FillMatrix (double[][] ForceMatrix, int MB, int ML, double MZF) - fill the matrix with initial conditions   
public static double [][] BrushPoint(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force just to the point  
public static double [][] BrushSmall(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force to middle and neighbor  
public static double [][] BrushMedium(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force to middle, neighbor and neighbor  
public static double [][] BrushTall(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force to middle, neighbor, neighbor and neighbor  

Main:  
int ClusterWeidth; input width  
int ClusterLength; input length  
int Passages; numbers of passages  
int BrushSize; switch to the random Brush function  
int ForceMax; maximal of the random forces  
double [][] Cluster;  the cluster the matrix  
int Force; the random force  
int ForcePosition[]= new int[2]; random force position in the cluster  

Also see doxigen :)

## Class: RandomSolution.java


## Class: ClusterObject




