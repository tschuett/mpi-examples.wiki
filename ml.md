#include <cassert>
#include <type_traits>

namespace ml {
  template<typename T>
  class is_float : public std::false_type {};

  template<>
  class is_float<float> : public std::true_type {};
}

template<typename T>
void f() {
  static_assert((std::is_same<T,float>()));

  static_assert((ml::is_float<T>()));
}

int main(int argc, char **argv) {
  f<double>();
  f<float>();
}
