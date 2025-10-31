# 🧩 SetLib — Nested Set Class in C++17

A small library implementing a mathematical **Set** whose elements can be numbers, strings, or even **other Sets** (nested).  
Includes **Doxygen docs** + **UnitTest++ (30+ tests)** + **coverage reports**.  
Built for Fedora / terminal workflow.

---

## ⚙️ Features
- Encapsulation + header/implementation split (`Set.h` / `Set.cpp`)
- Copy constructor, copy assignment, destructor (defaulted)
- Operators: `==`, `!=`, `<<`, `>>`
- Nested sets supported (sets inside sets)
- Basic set operations:
  - `add`, `remove`, `contains`
  - `unionWith`, `intersectionWith`, `differenceWith`
  - `subsetOf`, `size`, `isEmpty`
- Doxygen documentation support
- UnitTest++ test coverage (85%+)
- Simple parser for `{1, 2, {3, "a"}, "bee"}` syntax

---

## 🚀 Quickstart (Fedora)

```bash
sudo dnf install -y cmake gcc-c++ doxygen graphviz gcovr
# (UnitTest++ already built manually earlier)

cd ~/setlib
mkdir -p build && cd build
cmake -DENABLE_COVERAGE=ON ..
cmake --build . -j
ctest --output-on-failure
