c++11中引入了变长模板（variadic templates）：```template <typename ...T>```，由此可以向一个模板类传递任意长度、任意类型的类型参数。假设我们定义了一个接受变长模板参数的模板类，我们想检查传递进来的参数是否都是整数类型（short, int, long等，借用type_traits里的```std::is_integral<T>```）。那如何遍历这些参数进行一一检查呢？这里介绍两种方法。

## 模板递归
通过模板特例化和模板递归，可以达到遍历的目的。首先定义一个一般化的版本，比如```template <typename ...T> struct all_integral_t;```。它不负责具体的判断任务，具体的判断由特化的版本完成。然后定义一个递归终止的特化版本，以及递归形态的特化版本：
```
#include <type_traits>
#include <iostream>

// Declaration
template <typename ...T>
struct all_integral_t;

// Termination
template <typename T>
struct all_integral_t<T> {
    static constexpr bool value = std::is_integral<T>::value;
};

// Recursion
template <typename Head, typename ...Tails>
struct all_integral_t<Head, Tails...> {
    static constexpr bool value = std::is_integral<Head>::value && all_integral_t<Tails...>::value;
};
```
可以拿这段代码测试：
```
int main() {
    std::cout << all_integral_t<int>::value << std::endl;                // true
    std::cout << all_integral_t<int, short, long>::value << std::endl;   // true
    std::cout << all_integral_t<int, float, double>::value << std::endl; // false
}
```
