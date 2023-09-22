# Generic Function or Class
- the means to create generic function or classes to handle different types of data
- many algorithm are same for different types of data

```
template <class X> void swap(X &a, X &b)
{
   X temp;

   temp = a;
   a = b;
   b = temp;
}
```

# two data types

```
template <class X1, class X2> void show(X1 a, X2 b)
{
   cout << "Data 1: " << a << ", Data 2: " << b << endl;
}
```

# Explicitly Overloading

```
template <class X> void func(X a, X b)
{
	cout << "Template: Data 1: " << a << ", Data 2: " << b << endl;
}

void func(int a, int b)
{
   cout << "Int: Data 1: " << a << ", Data 2: " << b << endl;
}
```

# Overload Function Template

```
template <class X> void func(X a)
{
   cout << "Temp1: Data 1: " << a << ", Data 2: " << b << endl;
}

template <class X, class Y> void func(X a, Y b)
{
   cout << "Temp2: Data 1: " << a << ", Data 2: " << b << endl;
}
```

# Generic Class

```
template <class X> class A
{
   X i;
public:
   A(X a){ i = a; }
   show()
   {
      cout << "Data: " << i << endl;
   }
};

A<int> x(10);
A<float> y(10.0);
x.show();
y.show();
```

# Default Argument

```
template<class X=int> class A
{
   X a;
public:
   A(X i){ a = i; }
};

A<> i(10);
```

# typename and export keys

# Power Of Templates
- reuse code
- harding code, once you have tested and debugged code you have a solid component
- STL (standard template library) uses templates at its foundation

