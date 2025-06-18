Hmm, after consideration, I don't plan to directly expose Java's own List. Instead, the following are provided:  
```Java  
IntArrayList;  
LongArrayList;  
DoubleArrayList;  
FloatArrayList;  
ObjectArrayList;  
BooleanArrayList;  
```  
Compared to Java's own ArrayList, these are more efficient. You can quickly create a new list using the `.of(T...)` method.  
