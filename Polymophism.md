# a virtual function under the base class can be redefined by the derived class and the virtual keyword is not needed in the derived class

```
class base
{
public:
	virtual int vfunc(){}
};

class derived: public base
{
public:
	int vfunc(){}
};
```

# run-time polymorphism
- the object that the pointer is pointed at will determine which version of the vfunc to call

# the redefinition of the virtual function in the derived class is not function overloading.
- one difference is that the prototype of the function has not changed
- overriding function
- must be nonstatic member of the class
- cannot be a friend

# by reference example

```
void func(base &r)
{
	v.vfunc();
}

base b;
derived d;

func(b) // calls base class vfunc
func(d) // calls derived class vfunc
```

- no matter how many times base class is derived it is still a virtual function that can be redefined in the derived class

```
class derived1; public base
{
public:
	int vfunc(){}
};

class derived2: public derived1
{
public:
	int vfunc(){} // still overriding virtual int vfunc() in base class
};
```

# hierarchical
- if base class virtual function is not overridden by the derived class then the derived class calls the base class virtual function

# pure virtual function
- to make sure derived class override the virtual function then you make it a pure virtual function
- if you do not redefine the pure virtual function in the derived class then you will get compiler error
- a base class that has a pure virtual function is said to be an abstract class
- abstract classes support run-time polymorphism

# one interface, multiple methods design approach
- the derived class defines the operation of the function
- virtual function, abstract class, and run-time polymorphism approach
- from general to specific design
- can be used in libraries
- provide the general design and redefined in the derived class to the specify implementation

# early and late binding
## early binding refers to events happening at compile time
- speed feature
## late binding refers to function calls that are not resolved until run-time
- this is virtual function
- flexibility feature but may cost speed

# Example Code Output

![Screenshot from 2023-09-13 10-30-55](https://github.com/jwstrouth/CPP_Code/assets/31066967/474ea575-41a6-4e8d-8109-04321b335e79)
