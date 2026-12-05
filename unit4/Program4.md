# Pointer Arithmetic

```cpp
#include <iostream>
using namespace std;

int main() { 
  int arr[4] = {5, 10, 15, 20}; 
  int *p = arr; // Pointer points to first element 
  cout << "Using pointer arithmetic:" << endl; 
  cout << "*p = " << *p << endl; // First element 
  cout << "*(p+1) = " << *(p+1) << endl; // Second element 
  cout << "*(p+2) = " << *(p+2) << endl; // Third element 
  cout << "*(p+3) = " << *(p+3) << endl; // Fourth element 
return 0; 
}
```
