c++的多态可以有运行期多态和编译期多态。运行期多态一般通过继承和虚函数来实现，比如：
```c++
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
运行期多态是通过虚函数表来实现动态分发，因此有一定的开销。

采用现代c++编程，如果想在编译期就依据类型信息决定调用哪些函数，实现编译期多态，总结几种方法如下。
## CRTP
CRTP（Curiously Recurring Template Pattern）定义一个模板基类，子类继承这个基类时将子类本身的类型作为模板参数，实例化基类的类型。基类里由于有了子类的类型作形参，因此可以把自己static_cast成子类，进而调用子类的方法。该技巧可用来实现编译期多态：
```c++
#include <iostream>

template <typename T>
struct Base {
    template <typename View>
    void draw(View &&view) const {
        if constexpr (T::drawable) {
            const T *derived = static_cast<const T *>(this);
            derived->draw_impl(view);
        } else {
            this->draw_impl(view);
        }
    }

    template <typename View>
    void draw_impl(View &&view) const {
        std::cout << "Base::draw()" << std::endl;
    }
};

struct Derived1 : Base<Derived1> {
    static constexpr bool drawable = true;
    template <typename View>
    void draw_impl(View &&view) const {
        std::cout << "Derived::draw(view)" << std::endl;
    }
};

struct Derived2 : Base<Derived2> {
    static constexpr bool drawable = false;
};

template <typename T, typename View>
auto Dispatch(View &&view, Base<T> &&drawer) {
    drawer.draw(view);
}

int main() {
    auto view = "view";
    Dispatch(view, Derived1());
    Dispatch(view, Derived2());
}
```

## 函数的编译期多态
## 类的编译期多态
