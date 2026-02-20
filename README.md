Height of a Binary Tree in C

This repository contains a C program to calculate the height of a binary tree using a recursive approach.

📌 Description

The height of a binary tree is defined as the number of edges on the longest path from the root node to a leaf node.
This program dynamically creates a binary tree and computes its height using recursion.

🔹 In this implementation, the height of an empty tree is considered -1, meaning height is measured in terms of edges.
🔹 If you want height in terms of nodes, return 0 instead of -1 when root == NULL.

🧠 How the Program Works

A binary tree node is created using dynamic memory allocation (malloc).

The tree structure is built manually in the main() function.

The height() function:

Recursively finds the height of left and right subtrees

Returns the maximum height plus one

The final height is printed to the console.

🛠️ Features

Binary tree implementation in C

Recursive height calculation

Dynamic memory allocation

Simple and easy-to-understand logic
