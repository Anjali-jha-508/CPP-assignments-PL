# Pointer to Pointer

```cpp
#include <iostream> 
using namespace std;

int main() { 
  int a = 10; // Normal variable 
  int *p = &a; // Pointer to variable a 
  int **pp = &p; // Pointer to pointer p 
  cout << "Value of a: " << a << endl; 
  cout << "Value via pointer *p: " << *p << endl; 
  cout << "Value via pointer to pointer **pp: " << **pp << endl; 
return 0; 
}
```
