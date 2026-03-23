# C vs C++ for DSA - Quick Reference

## Why C++ over C for DSA

* Built-in data structures (vector, map, set)
* STL algorithms (sort, binary_search, etc.)
* Less boilerplate, faster coding

[C vs C++ differnce in dsa](/coding_data/C_vs_C++_in_dsa.md)
---

# 1. Input / Output

## C

```c
printf("%d", x);
scanf("%d", &x);
```

## C++

```cpp
#include <iostream>
using namespace std;

cout << x;
cin >> x;
```

---

# 2. Arrays vs Vectors

## C

```c
int arr[5];
```

## C++

```cpp
#include <vector>
vector<int> arr = {1,2,3};

arr.push_back(4);
arr.size();
```

---

# 3. Strings

## C

```c
char str[100];
```

## C++

```cpp
#include <string>
string str = "hello";

str.length();
```

---

# 4. Sorting

```cpp
#include <algorithm>

vector<int> v = {3,1,2};
sort(v.begin(), v.end());

// Descending
sort(v.begin(), v.end(), greater<int>());
```

---

# 5. Binary Search

```cpp
binary_search(v.begin(), v.end(), x);

lower_bound(v.begin(), v.end(), x);
upper_bound(v.begin(), v.end(), x);
```

---

# 6. Pair

```cpp
#include <utility>
pair<int,int> p = {1,2};

p.first;
p.second;
```

---

# 7. Stack

```cpp
#include <stack>
stack<int> st;

st.push(1);
st.pop();
st.top();
```

---

# 8. Queue

```cpp
#include <queue>
queue<int> q;

q.push(1);
q.pop();
q.front();
```

---

# 9. Deque

```cpp
#include <deque>
deque<int> dq;

dq.push_back(1);
dq.push_front(2);
```

---

# 10. Set (Unique + Sorted)

```cpp
#include <set>
set<int> s;

s.insert(1);
s.erase(1);
s.find(1);
```

---

# 11. Map (Key-Value)

```cpp
#include <map>
map<int,int> mp;

mp[1] = 10;
mp.find(1);
```

---

# 12. Unordered Map (Faster)

```cpp
#include <unordered_map>
unordered_map<int,int> mp;
```

---

# 13. Priority Queue (Heap)

```cpp
#include <queue>
priority_queue<int> maxHeap;

// Min Heap
priority_queue<int, vector<int>, greater<int>> minHeap;
```

---

# 14. Looping

```cpp
for(int x : arr) {
    cout << x;
}
```

---

# 15. Useful STL Functions

```cpp
max(a,b);
min(a,b);
swap(a,b);
reverse(v.begin(), v.end());
count(v.begin(), v.end(), x);
accumulate(v.begin(), v.end(), 0);
```

---

# 16. Template You Should Use in DSA

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(NULL);

    // code here
}
```

---

# ⚡ C vs C++ Syntax Cheatsheet (DSA Focus)

## 1. Input / Output

| C                | C++        |
| ---------------- | ---------- |
| printf("%d", x); | cout << x; |
| scanf("%d", &x); | cin >> x;  |

---

## 2. Arrays vs Vector

| C                    | C++              |
| -------------------- | ---------------- |
| int arr[5];          | vector<int> arr; |
| manual size tracking | arr.size()       |
| fixed size           | dynamic size     |

---

## 3. Strings

| C              | C++         |
| -------------- | ----------- |
| char str[100]; | string str; |
| strlen(str)    | str.size()  |

---

## 4. Sorting

| C                   | C++                       |
| ------------------- | ------------------------- |
| write your own sort | sort(v.begin(), v.end()); |

---

## 5. Searching

| C                      | C++                          |
| ---------------------- | ---------------------------- |
| linear/binary manually | binary_search()              |
| —                      | lower_bound(), upper_bound() |

---

## 6. Data Structures

| C             | C++          |
| ------------- | ------------ |
| manual arrays | vector       |
| —             | stack, queue |
| —             | set, map     |

---

## 7. Looping

| C                    | C++              |
| -------------------- | ---------------- |
| for(int i=0;i<n;i++) | for(int x : arr) |

---

## 8. Memory

| C           | C++        |
| ----------- | ---------- |
| malloc/free | new/delete |

---

## 9. Constants

| C               | C++                     |
| --------------- | ----------------------- |
| #define PI 3.14 | const double PI = 3.14; |

---

## 10. Namespace

| C | C++                  |
| - | -------------------- |
| — | using namespace std; |

---

# 🧠 Golden Rules (Read This Daily)

* Never write `.len()` → always `.size()`
* Never mix `a[]` and `nums[]`
* Prefer `vector` over arrays
* Use STL before writing logic manually

---

# 🚀 Minimal DSA Template

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(NULL);

    // your code
}
```

---

# Final Advice

* Pick C++ only
* Practice daily
* Focus on writing clean, consistent code

This cheatsheet is enough to eliminate 90% of your syntax mistakes in DSA.
