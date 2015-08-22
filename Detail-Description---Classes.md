## Classes General
The classes for the GEOLSsim are listed in this page. The page is build ongoing, therefore the first information for all classes is always the date of last editing.  


## Class: Brushfunction_01.java
This class implement a Matrix - Cluster and a Element Force Value. The Force can be changed with a Brush Function. The user can handle this process very universal 

Input Variables: Width, Length, Zero Force, Applied Force, Applied Force Position 

After the Simulation the user is allowed to simulate a new Cluster, to simulate a new applied force with the new calculated values (current run) or a simple exit this tool.  
Backbone is a 3D array, this can be implement as a hexagonal pattern too, as describe in Sciddica.

Methods:  
public static void Gm() - method for the "Good" bye task  
public static void PrintMatrix(double[][] ForceMatrix, int MB, int ML) - print the transfer cluster  
public static double[][] FillMatrix (double[][] ForceMatrix, int MB, int ML, double MZF) - fill the matrix with initial conditions  
public static int [] InputForcePosition(int[] Pos, int MB, int ML) - The user enter the force position   
public static double [][] BrushPoint(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force just to the point  
public static double [][] BrushSmall(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force to middle and neighbor  
public static double [][] BrushMedium(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force to middle, neighbor and neighbor  
public static double [][] BrushTall(double [][] ForceMatrix, int MB, int ML, double Fo, int [] Pos ) - Force to middle, neighbor, neighbor and neighbor  

Main:  
int Repeatnew=0; variable to set the cluster to null  
int Repeatold=0; variable to calculate with the old values    
int MatrixWidth; cluster width  
int MatrixLength; cluster length  
double MatrixZeroForce; initial force, zero force  
int BrushSize=0; variable for the switch - brush size  
double MatrixForce; force  
int [] ForcePosition= new int [2]; force middle position  
double[][] ForceMatrix= new double [MatrixWidth][MatrixLength]; the matrix, the cluster  

Also see doxigen :)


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
This short code implements a Random Integer between Zero and the border of, here the Multivier. The Multivier will given from the parent class and this code Method returns the Solution.  

Methods:  
public static int RandomSol(int Multivier) - gives an random number back between zero and Multivier.  

Main:  
no main class  


## Class: Test_RandomSolution.java
Just a short test bench for the RandomSol class.


## Class: ClusterObject




