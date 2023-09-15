# array of objects
- similar usage as any type
- beware of parameterized constructors
- use . operator to access object
```
class A
{
   int i;
public
   void show(){ cout << i << "\n"; }
   A(int x){ i = x; }
}

A ob[3] = {1, 2, 3); // if you don't initialize then you will get compile error
ob[1].show()
ob[2].show()
```

# pointer to objects
- use -> operator to access object
- you assign pointer to object if class types are compatible, like abstract class or base class

# this pointer
- the implicit pointer to the object to access functions
- friend function are not members of the class and do not have a this pointer
- static function do not have a this pointer

# pointers to derived type
- a base class pointer can point to a derived class
- a derived class can not point to the base class

#pointer to class members
- data member pointer can point to that class member's data
```
class A
{
   int i;
public:
   void show(){ cout << i << "\n"; }
};

A a;
int A::*data;
void (A::*func)();

data = &A::i;
func = &A::show;
```

# references
- a reference is an implicit pointer
- you don't need the & operator like you do with a pointer
```
// pointer
void funcP(int *p){}
// refernce
void funcR(int &r){}
int x;
funcP(&x);
funcR(x);
```
- return reference from a function
```
char s[80] = "Hello There";
char &replace(int i){ return s[i]; }
replace(5) = 'X';
```
- independent references
```
int a = 10;
int &ref = a;
ref = 100; // ref implicit pointer to 'a' and that makes  'a = 100'
```

# reference of derived type
- implicit pointer to the base class is the pointer to the object of the derived class

# reference restrictions
- cannot reference another reference
```
int a = 10;
int &ref1 = a;
int &ref2 = ref1;
``` 
- cannot obtain address of reference
```
int a = 10;
int &ref = a;
cout << "ref address: " << &ref << "\n";
```
- cannot create arrays of references
```
int &ref[10];
```
- cannot create a pointer to a reference
```
int a = 10;
int &ref = a;
int *p = ref;
```
- you cannot reference a bit-field

# new and delete operators
- new is used to allocate memory
```
class A;
A *a = new A;
int *p = new int;
```
- delete is used to free allocated memory from the new
```
class A;
A *a = new A;
int *p = new int;
int *pA = new int [10];
delete a;
delete p;
delete [] pA;
```

# nothrow alternative
- the new can return null instead of an exception
- you have to check pointer for null
```
int *p = new(nothrow) int;
if(p)
{
// do work
}
```

# placement format of new and delete
```
int *p = new(location) int; // location is the address of the memory
```