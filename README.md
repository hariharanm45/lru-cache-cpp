# 🚀 LRU Cache Implementation in C++

A high-performance implementation of the **Least Recently Used (LRU) Cache** using **C++**, designed to achieve **O(1) time complexity** for both `get` and `put` operations.

---

## 📌 Overview

The LRU Cache is a widely used data structure in systems that require efficient memory management, such as:

* Operating Systems (page replacement)
* Databases (query caching)
* Web Browsers (resource caching)

This project demonstrates an optimized approach using:

* **Hash Map (`unordered_map`)** for constant-time access
* **Doubly Linked List** for maintaining usage order

---

## ⚡ Features

* ✅ O(1) time complexity for `get()` and `put()`
* ✅ Efficient memory usage with dynamic allocation
* ✅ Clean and modular C++ implementation
* ✅ Uses **Doubly Linked List + Hash Map**
* ✅ Handles edge cases (capacity overflow, updates, etc.)

---

## 🧠 How It Works

* The **Hash Map** stores key → node mappings for quick lookup.
* The **Doubly Linked List** maintains the order of usage:

  * Most Recently Used → Front
  * Least Recently Used → Back
* On every access:

  * Move the node to the front
* When capacity is exceeded:

  * Remove the node from the back (LRU)

---

## 🏗️ Data Structures Used

| Data Structure     | Purpose                |
| ------------------ | ---------------------- |
| `unordered_map`    | Fast key lookup (O(1)) |
| Doubly Linked List | Maintain usage order   |

---

## 📂 Project Structure

```
lru-cache-cpp/
│── main.cpp        # Implementation of LRU Cache
│── README.md       # Project documentation
```

---

## 🧪 Sample Execution

```cpp
LRUCache lru(2);

lru.put(1, 1);
lru.put(2, 2);
cout << lru.get(1) << endl; // Output: 1

lru.put(3, 3); // Evicts key 2
cout << lru.get(2) << endl; // Output: -1

lru.put(4, 4); // Evicts key 1
cout << lru.get(1) << endl; // Output: -1
cout << lru.get(3) << endl; // Output: 3
cout << lru.get(4) << endl; // Output: 4
```

---

## 🛠️ How to Run

### 🔹 Compile

```bash
g++ main.cpp -o lru
```

### 🔹 Execute

```bash
./lru
```

---

## 🎯 Key Learnings

* Efficient use of **pointers and memory management**
* Combining multiple data structures for optimal performance
* Understanding real-world caching strategies
* Writing clean and maintainable C++ code

---

## 📈 Complexity Analysis

| Operation | Time Complexity |
| --------- | --------------- |
| `get()`   | O(1)            |
| `put()`   | O(1)            |

---

## 💡 Future Improvements

* Add **thread-safe implementation**
* Convert to **template-based generic cache**
* Add **unit tests**
* STL-based version using `list`

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repo and submit a PR.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Author

**Hariharan M**

* 💼 Software Engineering Student
* 🚀 Passionate about Problem Solving & Full Stack Development

---

⭐ If you found this useful, consider giving it a star!
