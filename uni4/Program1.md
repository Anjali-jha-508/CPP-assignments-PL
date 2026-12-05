# Function Template

Write a C++ program to calculate square of a number with different datatypes using Function Template

```cpp
#include<iostream> 
using namespace std;

template <class Type> 
Type square (Type num) { 
  return num*num; 
}

int main() { 
int n1=3; 
  cout<<"Square of "<<n1<<" = "<<square(n1)<<endl; // Type is replaced with int 
float n2=3.3; 
  cout<<"Square of "<<n2<<" = "<<square(n2)<<endl;// Type is replaced with float
double n3=3.678;
  cout<<"Square of "<<n3<<" = "<<square(n3)<<endl;// Type is replaced with double

return 0;
}
```
