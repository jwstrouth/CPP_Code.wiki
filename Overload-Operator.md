# Overload operators using the keyword operator.

# create member operator function

```
class loc
{
   int long;
   int lat;
public:
   loc(int lo, int la){ long = lo, lat = la; } 
   loc operator+(loc op2);
};

loc loc::operator+(loc op2)
{
   loc temp;
   temp.long = op2.long + long;
   temp.lat = op2.lat + lat;
   return loc;
}

loc ob1(10, 20), ob2(30, 50)
ob1 = ob1 + ob2;
```

# prefix and postfix example

```
class Calc
{
   int a;
   int b;
public:
   calc(int x, int y){ a = x;, b = y; }
   calc operator++()
   {
      a++
      b++;
   }
};

calc c(10, 20);
c++;
```

# operator restrictions
- . :: .* ?

# operator function using friend

```
class A
{
   int i;
public:
   A(int x){ i = x; }
   friend A operator+(A a1, A a2);
};

A operator+(A a1, A a2)
{
   A t;
   t = a1.i + a2.i;
   return t;
}

A ob1(1), ob2(2);
ob1 = ob1 + ob2;
```

# add flexibility
- add int plus class object using friend function

```
class myC
{
   int x;
public:
   myC(int i){ x = i; }
   myC operator+(myC c, int d);
   myC operator+(int e, myC f);
};

myC operator+(myC c, int
{
   myC t;
   t.x = c.x + d;
   return t;
}

myC operator+(int e, myC f)
{
   myC t;
   t.x = f + myC.x;
   return t;
}

myC ob1(20), ob2(30);
ob2 = ob1 + 10;
ob1 = 20 + ob2;
```

# overload new and delete
• give new and delete operators new functionality

# overload ()
- you give () a way to pass in arbitrary number of parameters

```
class A
{
   int i, j;
public:
   A(int x,int y){ i = x, j = y; }
   A operator()(int x, int y);
   {
      i = x;
      j = y;
   }
};

A a(10, 20)
a(30, 40);  // i and j are now set to 30 and 40 respectively