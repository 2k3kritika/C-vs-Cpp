# C vs C++ for DSA - Quick Reference

## Why C++ over C for DSA

* Built-in data structures (vector, map, set)
* STL algorithms (sort, binary_search, etc.)
* Less boilerplate, faster coding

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

# Final Advice

* Use vector instead of arrays
* Use STL instead of writing everything manually
* Focus on logic, not syntax struggle

This is all you need to start solving DSA problems efficiently in C++.
