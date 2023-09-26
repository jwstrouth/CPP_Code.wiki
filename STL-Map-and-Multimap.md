# Map
- used to link a unique key to a value
- key and value are of different types
- map and multimap differ where with a map the keys are unique and keys are not unique for multimap
- example, a part list, where the name of the part is map to the value
- a list of key/value pairs

```
#include <map>
#include <iostream>
using namespace std;

int main()
{
	map<char, int> m;
	int i;
	char ch = 'A';

	for(int i=0;i<26;i++)
	{
		m.insert(pair<char, int>('A'+i, 65+i);
	}

	map<char, int>::iterator p;

	p = m.find(ch);
	cout << "Key: " << ch << ", Value: " << p->second << endl;

	return 0;
}
```

# Map Performance
- insert and delete takes place in logarithmic time

# using operator[]
- from example above, m[ch]
- uses the key instead of an index
- if key is not in map then it is insert
- the [] implementation is to always succeed

```
m[KEY] = VALUE
```
- if KEY is not in map then the KEY will be added with VALUE
- the KEY must be unique
- if you try to add the same KEY a second time with a different VALUE then it will fail

# insert class object
- class for key
- class for value
- insert class key paired with class value
- must define < operator for key object

```
class name
{
	string str;
public:
	string get(){ return str; }
};

class phonenum
{
	string str;
public:
	string get(){ return str; }
};


bool operator<(name a, name b)
{
	return a.get() < b.get();
}
```

# greater function in map usage

```
map<string, int, greater<string>> m;
```
- stores string keys in reverse order

# Multimap
- allows nonunique keys, i.e, one key can have several values
- example, store clients (value) with same city (key)
- performance similar to Map, logarithmic

```
multimap<string, string> names;

names.insert(pair<string, string>("Jones", "Fred");
names.insert(pair<string, string>("Jones", "Alice");

mulitmap<string, string>::iterator p;
string n = "Jones";

p = names.find(n)
if(p != names.end())
{
	do
	{
		p++;
	} while(p != names.upper_bound(n));
}
```