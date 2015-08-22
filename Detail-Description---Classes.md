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
public static void PrintMatrix(double[][] ForceMatrix, int MB, int ML) -
public static double[][] FillMatrix (double[][] ForceMatrix, int MB, int ML, double MZF) -
public static double [][] BrushPoint(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) -
public static double [][] BrushSmall(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) -
public static double [][] BrushMedium(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) -
public static double [][] BrushTall(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) -

Main:  
int ClusterWeidth;
int ClusterLength;
int Passages;
int BrushSize;
int ForceMax;
double [][] Cluster; 
int Force;
int ForcePosition[]= new int[2];

Also see doxigen :)

## Class: RandomSolution.java


## Class: ClusterObject




