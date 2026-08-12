# Check-if-a-Point-Lies-Inside-a-Circle
This program checks whether a given point (x, y) lies inside a circle centered at the origin (0,0) with a fixed radius of 5. It calculates the distance between the point and the center using the distance formula, then compares it with the radius to determine if the point lies inside or outside the circle.


#include <stdio.h>
#include <math.h>
int main(){
int  x, y, h=0, k=0, r=5;
double d;

printf("Enter the coordinates of the point");
scanf("%d%d", &x, &y);

d = pow((pow((x-h),2) + pow((y-k),2)), 0.5);

if (d<r)
printf("Point lies inside the circle");

else 
printf("Point do not lie inside the circle");

return 0;
}
