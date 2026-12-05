# Null Pointer

```cpp
#include <iostream> 
using namespace std;

int main() {
   int *p = nullptr; // Pointer points to nothing 
    if(p == nullptr) { 
      cout << "Pointer is null and does not point to any variable." << endl;
    }
    else { 
      cout << "Pointer points to a variable." << endl; 
    } 
return 0; 
}
```
