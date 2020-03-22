c++的多态可以有运行期多态和编译期多态。运行期多态一般通过继承和虚函数来实现，比如：
```
class Base {
public:
    virtual void foo() {
        std::cout << "Base::foo()" << std::endl;
    }
};

class Derived : public Base {
public:
    void foo() override {
        std::cout << "Derived::foo()" << std::endl;
    }
};

void Dispatch(Base &p) {
    p.foo();
}
```
运行期多态是通过虚函数表来实现动态分发，因此有一定的开销。如果想克服这部分开销，考虑编译期多态（static polymophysim），总结几种方法如下。