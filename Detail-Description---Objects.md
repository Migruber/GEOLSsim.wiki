## Page Description
In this page all new created objects are described. The page is build ongoing, therefore the first information for all chapters - classes is always the date of last editing. 


## Vector3D_Double
Short object to save a double array[] - as example the x,y,z component of the angles in the 3D place. 

Input (x_double, y_double, z_double) to a Vector3D - double [3]  

Vector3D_double double[3]:  
[0] first double position x  
                           [1] second double position y  
                           [2] third double position z  

Methods:  
Set(set object information)(return null)  
         Get(get object information)(return array[3])  
         SetX(set [0])(return null)  
         SetY(set [1])(return null)  
         SetZ(set [2])(return null)  
         SetX(get [0])(return [0])  
         SetY(get [1])(return [1])  
         SetZ(get [2])(return [2])  


## Vector3D_Int
Short object to save a int array[] - as example a x,y,z loop in the 3D place.   
Object is more memory gently as the double object.  

Input (x_int, y_int, z_int) to a Vector3D - int [3]  

Vector3D_Int int[3]:  
[0] first String position x  
                        [1] second String position y  
                        [2] third String position z  

Methods:  
Set(set object information)(return null)  
         Get(get object information)(return array[3])  
         SetX(set [0])(return null)  
         SetY(set [1])(return null)  
         SetZ(set [2])(return null)  
         SetX(get [0])(return [0])  
         SetY(get [1])(return [1])  
         SetZ(get [2])(return [2])  


## Vector3D_String  
Short object to save a string array[] - as example the x,y,z information of the angles in the 3D place. 

Input (x_String, y_String, z_String) to a Vector3D - String [3]

Vector3D_String String[3]:  
[0] first String position x  
                           [1] second String position y  
                           [2] third String position z  

Methods:  
Set(set object information)(return null)  
         Get(get object information)(return array[3])  
         SetX(set [0])(return null)  
         SetY(set [1])(return null)  
         SetZ(set [2])(return null)  
         SetX(get [0])(return [0])  
         SetY(get [1])(return [1])  
         SetZ(get [2])(return [2])  

## ObjectHexBottomV1

This object is the hard of the hexagonal cluster.

## Vector3D_2Duble1Bool
 
Special Vector3 class, with the init conditions 2 times double and 1 float var.
used in object class "ObjectHexBottomV1" for Input, InputClac, Force Middle and Outputs. The bool var is to "actives" or better to trigger an event.  

Input (x_Double, y_Double, z_Bool) to a Vector3D 

public Vector3D_2Double1Bool(double x, double y, boolean z){}

Methods:  
public double getX(){}  
public double getY(){}  
public boolean getZ(){}  
public void setX(double x){}  
public void setY(double y){}  
public void setZ(boolean z){}  
public void setXYZ(double x, double y, boolean z){}  
public void setXdefault(){this.x=0.0d;} // double 0.0d is pos. zero - default state   
public void setYdefault(){}   
public void setZdefault(){}  
public void setXYZdefault(){}  
public static Vector3D_2Double1Bool[] SetVector3D_2D1B_ArrayDefault(Vector3D_2Double1Bool[] hexfull){}  
public static Vector3D_2Double1Bool[] SetVector3D_2D1B_Array(Vector3D_2Double1Bool[] hexfull){}  
public Vector3D_2Double1Bool[] GetVector3D_2D1B_Array(Vector3D_2Double1Bool[] hexfull){}  
public static Vector3D_2Double1Bool SetVector3D_2D1B_LineDefaut(Vector3D_2Double1Bool hexfull){}  
public static Vector3D_2Double1Bool SetVector3D_2D1B_Line(Vector3D_2Double1Bool hexfull, double x, double y, boolean z){}  
public Vector3D_2Double1Bool GetVector3D_2D1B_Line(Vector3D_2Double1Bool[] hexfull, int line){}   
public static Vector3D_2Double1Bool SetVector3D_2D1B_ElementDefault(Vector3D_2Double1Bool hexfull,  int element){}  
public static boolean GetVector3D_2D1B_Element3(Vector3D_2Double1Bool hexfull[], int line){}  
public void printVector(){}  

Note:  
Double set default = 0.0d positive zero  
Bool - Boolean set default = false - not active  
Object maybe a little overload - 01 Bugs is set, low priority