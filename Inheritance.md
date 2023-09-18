# base class
- the class being inherited

# derived class
- the class that does the inheriting

# multiple inheritance
- using more than one base class

# class derived-class-name: access bass-class-name { // body of class };

```
class base
{
public:
   void set(int a, int b){ i = a; j = b; }
   void show(){ cout << i << "," << j << "\n"; }

   int i, j;

protected:

private:
};

class derived: public base
{
public:
   void setk(int x) { k = x; }
   void showk() { cout << k << "\n"; }

   int k;

protected:

private:
};
```


if access specifier of base class became private ```class derived: private base...``` then set() and show() of the base class become private by the derived class and can't be access externally.
- if used protected then set() and show of the base class become protected member and can't be access externally.

add another base class
- multiple inheritance

```
class base2
{
public:
   void setl(int c){ l = c; }
   void showl(){ cout << l << "\n"; }

   int l;

protected:

private:
};

class derived2: public base, public base2
{
public:
   void setall(int a, int b, int c){ i = a; j = b, l = c; }
};
```

# constructor and destructor
- base class construct called first followed by derived class constructor
- base derived  destructor called first followed by base class destructor
- multiple inheritance follows same pattern
- first base class called first and then second base class called upon construction
- derived class destructor called first followed by second base class and finally first base class
- constructor initializer list
```
class X
{
    int a, b, i, j;
public:
    const int& r;
    X(int i)
      : r(a) // initializes X::r to refer to X::a
      , b{i} // initializes X::b to the value of the parameter i
      , i(i) // initializes X::i to the value of the parameter i
      , j(this->i) // initializes X::j to the value of X::i
    {}
};
```


# passing parameters to base class

```
derived-constructor(arg-list): base-contructor1(arg-lst)
			       base-constructor(arg-list)
			       //
			       base-constructorN(arg-list)
{
   // body
};
```
Warning: You will need to pass derive class constructor parameter to bass class or you will get a compile error.

```
derived(int val) : base(val) {}
```

# granting access
- using statement
- access declaration (deprecated for new code)

```
class derived: private base
{
public:
   base::j; // make j public to derived class (deprecated for new code)
};
```
- using statement will be needed if overloading base class function
```
class base
{
public:
   int show(int x){};
};

class derived: public base
{
public:
   using base::show;
   void show(){}
}
```

# virtual base class
- if inheriting from 2 derived classes that inherit from one base class
- use scope resolution to clean up ambiguity
```
derived3 ob; //derived from 1 and 2 that derive from base with member i
ob::derived1::i = 10;
```
- what if only one copy of base class is required
- use virtual base class
```
class base{};
class derived1: virtual public base{};
class derived2: virtual public base{};
class derived3: public derived1, public, public derived2{};
```
- only one copy of base class

# Example code output

![Screenshot from 2023-09-13 15-03-13](https://github.com/jwstrouth/CPP_Code/assets/31066967/58dc65a5-789b-49fa-a75e-3e2936aa7b06)
