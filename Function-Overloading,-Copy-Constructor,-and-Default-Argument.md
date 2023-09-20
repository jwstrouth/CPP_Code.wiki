# function overloading

- different types of parameters or different number of parameters

```
int func(int i);
double func(double i);
```

# overload constructor
- initialized or uninitialized constructors

```
class data
{
   public:
      date*();
      date(char *d);
      date(int m, int d, int y);
};
```

# copy constructor

- initialization from assignment
- passed by value
- returned from function

```
class A a;
class B b;
a = b;
int func(A a)
B func()
```
- derived class overloads base class function needs to use the using keyword

```
class base
{
public:
   int func(int i);
};

class derived: public base
public:
   using base::func;
   void func(int i, int j);
```

# Address of overloaded function

```
int func(int i)

int (*fp)(int a)

fp = func
```

# default function argument

```
int func(int i = 1)

func(2)
func()
```

# default argument verses overloading

- shorthand implementation of overloading

```
int func(int i, int j, int l = 0)

func(1, 2, 3)
func(1, 2) // uses l = 0 as default value
```

# function overloading ambiguity

- compiler gets confused with types, like float and double

```
float conv(float f)
double conv(double d)

conv(10.0);
conv(10);
```
- may get compiler error for this case

