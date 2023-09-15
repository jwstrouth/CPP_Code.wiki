# the class form
```
class class-name
{
private data and functions
access-specifier:
data and functions
access-specifier:
data and functions
//...
access-specifier:
data and functions
} object-list;
```
# access-specifier are
- public
- private
- protected

by default the data and functions are private

# class is syntactically similar to a structure in the C language
```
struct mystr
{
   void func1();
private:
   int i;
};
```
# union can be used like a class
```
union myun
{
   void swap();
   int i;
  char c;
};
```

# friend function
- allows nonmember functions access to private members of the class
- has access to all private and protected data of the class
```
class myclass
{
   int a, b, c;
public:
   friend int sum(myclass x);
};

int sum(myclass x)
{
   return x.a + x.b;
}
```

# forward declaration
- if a class is used in another class before it is defined then you can make it forward declared 
```
class C1; // forward declaration

class C2
{
public:
   friend int add(C1 a, C2 b);
}
```

# friend class
- one class can be a friend of another class
- the friend class and all functions have  access to all private data in other class
```
class Max
{
public:
   friend class Min;
};

class Min
{
public:
   int show(Max x);
};
```

# inline function
- the function code is expanded at the point of each invocation, similar to using a function-like macro

# parameterized constructors
- you can pass parameters to constructors

# special one parameter constructor case
```
class X
{
   int j;
public:
	X(int i){ j = i;}
}

X ob = 99; // like X ob = X(99)
```

# class member can be made static
- tells compiler to make only one copy of the variable
```
class B
{
   static int a;
public:
   void show(){}
};

int B::a; // define a
```

# static member functions
- the function cannot access other member of the class directly
- the function does not have a this pointer
```
class A1
{
   static int i;
public:
   static int geti();
};

int A1::i; //defined

int A1::geti()
{
	return i; 
}
```

# when constructors and destructors are executed
- when class is instantiated the constructor is called
- when the class object goes out of existence then the destructor is called
- for example, if this is done on the stack then the constructor is called at the point it is defined and the destrcutor is called when the stack is exited (exit function)
- global object's constructors execute before the main() is called
- you can add copy constructor if you need addition coding, for example, objects passed by value
```
class A
{
   A(const A &a){}
}
```

# scope resolution operator
- the operator is ::
```
int i;

void f()
{
   int i;
   ::i; //global i
}
```
# the class has a this point that can access all data and function members
```
class B
{
   int i;
public:
   void show(){ cout << i << "\n"; }
   B();
};

B *pB = 0;

B::B()
{
   pB = this;
}
```

# pass object by value
- a copy of the object is made as it is passed to the function
- the copy constructor will show the objects construction happening

# return object from function
- a temporary object is created that holds the return value
- after it has been returned then the temporary copy is destroyed

# assign one object to another if of the same type
- the object data on the lwft is copied into the object on the right

# Example Code Output

![Screenshot from 2023-09-14 13-46-18](https://github.com/jwstrouth/CPP_Code/assets/31066967/b025ac05-d65f-4ab0-b245-611054df0019)

