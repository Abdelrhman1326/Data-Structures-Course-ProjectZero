# Data Structures Course - Project Zero

A collection of C++ implementations and demonstrations of fundamental data structures and algorithms used in the course.

## Table of Contents

- [Overview](#overview)
- [Repository Contents](#repository-contents)
  - [Linear Data Structures](#linear-data-structures)
  - [Priority Queues and Heaps](#priority-queues-and-heaps)
  - [Trees](#trees)
  - [Graphs](#graphs)
  - [Hash Tables](#hash-tables)
- [How to Run](#how-to-run)
- [Implementation Notes](#implementation-notes)
- [Reference Images](#reference-images)

## Overview

This repository is a hands-on C++ study project covering common data structures, including arrays, linked lists, stacks, queues, priority queues, heaps, binary search trees, graphs, and hash tables.

Most implementations are template-based and include header/template implementation files plus example `main.cpp` programs or test files.

## Repository Contents

### Linear Data Structures

| Data Structure | Description | Files |
|---|---|---|
| [Array List](Array%20List/) | Dynamically sized array list with indexed access and insertion | [Header](Array%20List/ArrayList.h), [Implementation](Array%20List/ArrayList.cpp), [Example](Array%20List/main.cpp) |
| [Singly Linked List](SinglyLinkedList/) | Forward-only linked list with insertion, removal, and traversal operations | [Header](SinglyLinkedList/LinkedList.h), [Template implementation](SinglyLinkedList/LinkedList.tpp), [Example](SinglyLinkedList/main.cpp) |
| [Doubly Linked List](DoublyLinkedList/) | Linked list with forward and backward traversal | [Header](DoublyLinkedList/LinkedList.h), [Template implementation](DoublyLinkedList/LinkedList.tpp), [Example](DoublyLinkedList/main.cpp) |
| [Stack](Stack/) | Array-based stack with dynamic resizing | [Header](Stack/Stack.h), [Implementation](Stack/Stack.cpp), [Example](Stack/main.cpp) |
| [Linked Stack](LinkedStack/) | Stack implemented using a linked list | [Header](LinkedStack/LinkedStack.h), [Template implementation](LinkedStack/LinkedStack.tpp), [Example](LinkedStack/main.cpp) |
| [Queue](Queue/) | Circular array-based queue | [Header](Queue/Queue.h), [Template implementation](Queue/Queue.tpp), [Example](Queue/main.cpp) |

### Priority Queues and Heaps

| Data Structure | Description | Files |
|---|---|---|
| [Array Priority Queue](ArrayPriorityQueue/) | Priority queue implemented with an array | [Header](ArrayPriorityQueue/PriorityQueue.h), [Template implementation](ArrayPriorityQueue/PriorityQueue.tpp) |
| [Linked Priority Queue](LinkedListPriorityQueue/) | Priority queue implemented using a linked-list-backed implementation | [Header](LinkedListPriorityQueue/PriorityQueue.h), [Template implementation](LinkedListPriorityQueue/PriorityQueue.tpp), [Linked-list implementation](LinkedListPriorityQueue/SinglyLinkedList/) |
| [Binary Tree Max Heap](BinaryTreeMaxHeap/) | Max heap with dynamic array storage | [Header](BinaryTreeMaxHeap/maxHeap.h), [Template implementation](BinaryTreeMaxHeap/maxHeap.tpp) |

### Trees

| Data Structure | Description | Files |
|---|---|---|
| [Binary Search Tree](BinarySearchTree/) | BST supporting insertion, search, removal, and depth-first traversals | [Header](BinarySearchTree/BinaryTree.h), [Node](BinarySearchTree/Node.h), [Implementation](BinarySearchTree/BinaryTree.cpp), [Example](BinarySearchTree/main.cpp) |

### Graphs

| Topic | Description | File |
|---|---|---|
| [Graph Algorithms](GraphAlgorithms/) | Breadth-first search, depth-first search, and shortest paths | [BFS](GraphAlgorithms/BFS.cpp), [Iterative DFS](GraphAlgorithms/DFS-Iterative.cpp), [Recursive DFS](GraphAlgorithms/DFS-Recursive.cpp), [Dijkstra's Algorithm](GraphAlgorithms/Dijkstra.cpp), [Illustration](GraphAlgorithms/Dijkstra%20Illustration.png) |

### Hash Tables

| Topic | Description | File |
|---|---|---|
| [Duplicate Sensor Alerts](unordered_map/) | Uses `std::unordered_map` to find repeated zone alerts within a distance of `k` | [C++ example](unordered_map/duplicate_sensor_alert.cpp) |

## How to Run

A C++ compiler such as `g++` is required. Run an implementation's example from the repository root:

```bash
# Array list example
g++ -std=c++17 "Array List/main.cpp" -o array-list && ./array-list

# Singly linked list example
g++ -std=c++17 SinglyLinkedList/main.cpp -o singly-linked-list && ./singly-linked-list

# Doubly linked list example
g++ -std=c++17 DoublyLinkedList/main.cpp -o doubly-linked-list && ./doubly-linked-list

# Stack example
g++ -std=c++17 Stack/main.cpp -o stack && ./stack

# Queue example
g++ -std=c++17 Queue/main.cpp -o queue && ./queue

# Linked stack example
g++ -std=c++17 LinkedStack/main.cpp -o linked-stack && ./linked-stack

# Binary search tree example
g++ -std=c++17 BinarySearchTree/main.cpp -o binary-search-tree && ./binary-search-tree

# unordered_map problem example
g++ -std=c++17 unordered_map/duplicate_sensor_alert.cpp -o duplicate-sensor-alert && ./duplicate-sensor-alert
```

Some demos read input or use assertions, so check the corresponding `main.cpp` or test file before running.

## Implementation Notes

- `.h` files declare public interfaces and, for template classes, generally include an accompanying `.tpp` implementation file.
- Array-based structures manage dynamic memory with constructors and destructors.
- Linked-list implementations use nodes and pointers to demonstrate fundamental list operations.
- Graph algorithms use adjacency-list representations and traversal or shortest-path techniques.
- Binary tree traversals include preorder, postorder, and inorder visits.
- Priority queue and heap examples demonstrate top-element, insertion, and removal behavior.

## Reference Images

- [Class Code Separation Rules](class%20code%20separation%20rules.png)
- [Why Use `.tpp` Instead of `.cpp`](why%20to%20use%20.tpp%20instead%20of%20.cpp.png)
