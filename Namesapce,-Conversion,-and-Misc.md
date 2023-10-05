# namespace

```
namespace
{
	//declaration
};
```

- namespace is the scope of everything under namespace

```
namespace Count
{
	int lower bound;
	int upperbound;

	class Counter
	{
		int count;

	public:
		Count(){ Reset(); }
		void Reset(int n)
		{ 
			if(n <= upperbound)
		   	{
		       		count = 0;
                   	}
		}
		int Run()
		{
			if(count > lowerbound)
			{
				return count--;
			}
			else
			{
				return lowerbound;
			}
	];
};

Count::lowerwbound = 0;
Count::upperbound = 100;

do
{
	Count::Counter ob;
	int i = ob.Run();
} while(i < Count::uppaerbound);
```

# using keyword

```
using namespace name
using name::member

// from example above

using namespace Count

lowerwbound = 0;
upperbound = 100;

do
{
	Counter ob;
	int i = ob.Run();
} while(i < uppaerbound);
```

# Unnamed Namespaces

```
namespace
{
	//declaration
}
```
• only known within scope of the file

# Standard std Namespace

```
#include <iostream>
using namespace std;

cout << "Hello World" << endl;
```

# Creating Conversion Functions

```
operator type(){ return value; }

class stack
{
	int tos;
	public:
		stack(){}
		operator int(){ return tos; }
};

stack s;
int j = s;
```

# const Member Functions and mutable
- const member function can't modify object that invoked it
- mutable member can modity const funtion invocation
 
# volatile Member Function
- volatile function treats the this pointer as a volatile pointer

# explicit Constructor
- keep implicit conversion from taking place
```
class A
{
	int a;
	public:
	A(){}
};
A a = 4 // implicit conversion

class B
{
	int a;
	public:
	explicit B(){}
}

B b = 5; // compiler error
```

# Using the asm Keyword

```
asm("op-coe");

int main()
{
	asm int 5; // generates interrupt 5

	return 0;
}
```

# Linkage Specification

```
extern "C" void myFunction();
```
- cause myFunction to be link as a C function

# Array-Based IO
- #include <strstream>
