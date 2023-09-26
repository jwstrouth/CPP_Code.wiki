# From [Learn C++](https://www.learncpp.com/)

- [Smart Pointer Tutorial](https://www.learncpp.com/cpp-tutorial/introduction-to-smart-pointers-move-semantics/)

```
template <typename T>
class Auto_ptr
{
    T*  m_ptr;
public:
    Auto_ptr(T* ptr=nullptr):
    m_ptr(ptr)
    {
        cout << "Auto_ptr: m_ptr Adress: " << m_ptr << endl;
    }

    ~Auto_ptr()
    {
        delete m_ptr;
        cout << "~Auto_ptr\n";
    }

    // transfer pointer ownership
    Auto_ptr(Auto_ptr &a)
    {
        cout << "Auto_ptr Copy Constructor\n";

        m_ptr = a.m_ptr;
        a.m_ptr = nullptr;
    }

    Auto_ptr &operator=(Auto_ptr &a)
    {
        cout << "Auto_ptr Assignment (operator=)\n";

        if(&a == this)
        {
            return *this;
        }

        delete m_ptr;
        m_ptr = a.m_ptr;
        a.m_ptr = nullptr;
        return *this;
    }

    T& operator*() const { return *m_ptr; }
    T* operator->() const { return m_ptr; }
    bool IsNull() const { return m_ptr == nullptr; }
};
```

# Example Code Output

![Screenshot from 2023-09-26 12-10-38](https://github.com/jwstrouth/CPP_Code/assets/31066967/ac0df24a-cd06-4748-a041-67d942b5f7ec)

