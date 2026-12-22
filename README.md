# 🧠 LeetCode Solutions

![Profile Views](https://komarev.com/ghpvc/?username=MuhammadShayan8401&style=for-the-badge)

![Python](https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python)
![LeetCode](https://img.shields.io/badge/LeetCode-Practice-orange?style=for-the-badge&logo=leetcode)
![GitHub](https://img.shields.io/badge/GitHub-Active-black?style=for-the-badge&logo=github)
![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)

---

## 👨‍💻 Author

**Muhammad Shayan Ahmed**
🎓 Bachelor of Software Engineering
🏫 Sir Syed University of Engineering & Technology (SSUET)

---

## 📌 About This Repository

This repository contains my solutions to various **LeetCode problems**, focused on improving my **Data Structures and Algorithms (DSA)** skills.

It serves as a personal coding journal where I regularly practice problems to strengthen my logical thinking and prepare for technical interviews.

---

## 🚀 What You'll Find Here

* Clean and optimized solutions in **Python**
* Focus on **efficient algorithms**
* Practice across multiple DSA topics
* Continuous updates as I solve more problems

---

## 📂 Topics Covered

* Arrays
* Strings
* Hashing
* Linked Lists
* Stacks & Queues
* Trees & Graphs
* Recursion & Backtracking
* Dynamic Programming

---

## 💡 Example Problem

### 🔹 Mirror Pair Minimum Distance

**Problem:**
Find the minimum distance between indices `(i, j)` such that:

* `i < j`
* `reverse(nums[i]) == nums[j]`

---

### ⚡ Solution (Python)

```python
class Solution:
    def minMirrorPairDistance(self, nums):
        index_map = {}
        min_dist = float('inf')

        for i, num in enumerate(nums):
            rev = int(str(num)[::-1])

            if num in index_map:
                min_dist = min(min_dist, i - index_map[num])

            index_map[rev] = i

        return min_dist if min_dist != float('inf') else -1
```

---

## ⏱️ Time & Space Complexity

* **Time Complexity:** O(n)
* **Space Complexity:** O(n)

---

## 📈 Progress

* Problems Solved: **(update as you go e.g. 10+)**
* Active Practice: ✅
* Goal: **100+ LeetCode Problems**

---

## 🎯 Purpose

* Improve problem-solving skills
* Prepare for internships & placements
* Build a strong coding portfolio

---

## 🔗 Connect With Me

* GitHub: https://github.com/MuhammadShayan8401
* LinkedIn: https://www.linkedin.com/in/muhammad-shayan-ahmed-05b847281/

---

⭐ *Feel free to explore, fork, and star the repository!*

<!---LeetCode Topics Start-->
# LeetCode Topics
## Array
| Problem Name | Difficulty |
| ------- | ------- |
| [0154-find-minimum-in-rotated-sorted-array-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0154-find-minimum-in-rotated-sorted-array-ii/) | Hard |
| [0757-set-intersection-size-at-least-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0757-set-intersection-size-at-least-two/) | Hard |
| [0874-walking-robot-simulation](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0874-walking-robot-simulation/) | Medium |
| [1018-binary-prefix-divisible-by-5](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1018-binary-prefix-divisible-by-5/) | Easy |
| [1262-greatest-sum-divisible-by-three](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1262-greatest-sum-divisible-by-three/) | Medium |
| [1306-jump-game-iii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1306-jump-game-iii/) | Medium |
| [1590-make-sum-divisible-by-p](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1590-make-sum-divisible-by-p/) | Medium |
| [1722-minimize-hamming-distance-after-swap-operations](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1722-minimize-hamming-distance-after-swap-operations/) | Medium |
| [1855-maximum-distance-between-a-pair-of-values](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1855-maximum-distance-between-a-pair-of-values/) | Medium |
| [1886-determine-whether-matrix-can-be-obtained-by-rotation](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1886-determine-whether-matrix-can-be-obtained-by-rotation/) | Easy |
| [2078-two-furthest-houses-with-different-colors](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2078-two-furthest-houses-with-different-colors/) | Easy |
| [2141-maximum-running-time-of-n-computers](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2141-maximum-running-time-of-n-computers/) | Hard |
| [2154-keep-multiplying-found-values-by-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2154-keep-multiplying-found-values-by-two/) | Easy |
| [2435-paths-in-matrix-whose-sum-is-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2435-paths-in-matrix-whose-sum-is-divisible-by-k/) | Hard |
| [2452-words-within-two-edits-of-dictionary](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2452-words-within-two-edits-of-dictionary/) | Medium |
| [2751-robot-collisions](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2751-robot-collisions/) | Hard |
| [3190-find-minimum-operations-to-make-all-elements-divisible-by-three](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3190-find-minimum-operations-to-make-all-elements-divisible-by-three/) | Easy |
| [3381-maximum-subarray-sum-with-length-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3381-maximum-subarray-sum-with-length-divisible-by-k/) | Medium |
| [3418-maximum-amount-of-money-robot-can-earn](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3418-maximum-amount-of-money-robot-can-earn/) | Medium |
| [3512-minimum-operations-to-make-array-sum-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3512-minimum-operations-to-make-array-sum-divisible-by-k/) | Easy |
| [3623-count-number-of-trapezoids-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3623-count-number-of-trapezoids-i/) | Medium |
| [3625-count-number-of-trapezoids-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3625-count-number-of-trapezoids-ii/) | Hard |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i/) | Easy |
| [3761-minimum-absolute-distance-between-mirror-pairs](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3761-minimum-absolute-distance-between-mirror-pairs/) | Medium |
## Dynamic Programming
| Problem Name | Difficulty |
| ------- | ------- |
| [1262-greatest-sum-divisible-by-three](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1262-greatest-sum-divisible-by-three/) | Medium |
| [2435-paths-in-matrix-whose-sum-is-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2435-paths-in-matrix-whose-sum-is-divisible-by-k/) | Hard |
| [3418-maximum-amount-of-money-robot-can-earn](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3418-maximum-amount-of-money-robot-can-earn/) | Medium |
## Matrix
| Problem Name | Difficulty |
| ------- | ------- |
| [1886-determine-whether-matrix-can-be-obtained-by-rotation](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1886-determine-whether-matrix-can-be-obtained-by-rotation/) | Easy |
| [2435-paths-in-matrix-whose-sum-is-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2435-paths-in-matrix-whose-sum-is-divisible-by-k/) | Hard |
| [3418-maximum-amount-of-money-robot-can-earn](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3418-maximum-amount-of-money-robot-can-earn/) | Medium |
## Stack
| Problem Name | Difficulty |
| ------- | ------- |
| [2751-robot-collisions](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2751-robot-collisions/) | Hard |
## Sorting
| Problem Name | Difficulty |
| ------- | ------- |
| [0757-set-intersection-size-at-least-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0757-set-intersection-size-at-least-two/) | Hard |
| [1262-greatest-sum-divisible-by-three](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1262-greatest-sum-divisible-by-three/) | Medium |
| [2141-maximum-running-time-of-n-computers](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2141-maximum-running-time-of-n-computers/) | Hard |
| [2154-keep-multiplying-found-values-by-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2154-keep-multiplying-found-values-by-two/) | Easy |
| [2751-robot-collisions](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2751-robot-collisions/) | Hard |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i/) | Easy |
## Simulation
| Problem Name | Difficulty |
| ------- | ------- |
| [0657-robot-return-to-origin](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0657-robot-return-to-origin/) | Easy |
| [0874-walking-robot-simulation](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0874-walking-robot-simulation/) | Medium |
| [2154-keep-multiplying-found-values-by-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2154-keep-multiplying-found-values-by-two/) | Easy |
| [2751-robot-collisions](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2751-robot-collisions/) | Hard |
## Hash Table
| Problem Name | Difficulty |
| ------- | ------- |
| [0874-walking-robot-simulation](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0874-walking-robot-simulation/) | Medium |
| [1015-smallest-integer-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1015-smallest-integer-divisible-by-k/) | Medium |
| [1590-make-sum-divisible-by-p](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1590-make-sum-divisible-by-p/) | Medium |
| [1930-unique-length-3-palindromic-subsequences](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1930-unique-length-3-palindromic-subsequences/) | Medium |
| [2154-keep-multiplying-found-values-by-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2154-keep-multiplying-found-values-by-two/) | Easy |
| [3121-count-the-number-of-special-characters-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3121-count-the-number-of-special-characters-ii/) | Medium |
| [3381-maximum-subarray-sum-with-length-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3381-maximum-subarray-sum-with-length-divisible-by-k/) | Medium |
| [3623-count-number-of-trapezoids-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3623-count-number-of-trapezoids-i/) | Medium |
| [3625-count-number-of-trapezoids-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3625-count-number-of-trapezoids-ii/) | Hard |
| [3761-minimum-absolute-distance-between-mirror-pairs](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3761-minimum-absolute-distance-between-mirror-pairs/) | Medium |
## Math
| Problem Name | Difficulty |
| ------- | ------- |
| [1015-smallest-integer-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1015-smallest-integer-divisible-by-k/) | Medium |
| [3190-find-minimum-operations-to-make-all-elements-divisible-by-three](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3190-find-minimum-operations-to-make-all-elements-divisible-by-three/) | Easy |
| [3512-minimum-operations-to-make-array-sum-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3512-minimum-operations-to-make-array-sum-divisible-by-k/) | Easy |
| [3623-count-number-of-trapezoids-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3623-count-number-of-trapezoids-i/) | Medium |
| [3625-count-number-of-trapezoids-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3625-count-number-of-trapezoids-ii/) | Hard |
| [3761-minimum-absolute-distance-between-mirror-pairs](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3761-minimum-absolute-distance-between-mirror-pairs/) | Medium |
| [3783-mirror-distance-of-an-integer](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3783-mirror-distance-of-an-integer/) | Easy |
## Database
| Problem Name | Difficulty |
| ------- | ------- |
| [0175-combine-two-tables](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0175-combine-two-tables/) | Easy |
| [0176-second-highest-salary](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0176-second-highest-salary/) | Medium |
| [0181-employees-earning-more-than-their-managers](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0181-employees-earning-more-than-their-managers/) | Easy |
| [0584-find-customer-referee](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0584-find-customer-referee/) | Easy |
| [0586-customer-placing-the-largest-number-of-orders](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0586-customer-placing-the-largest-number-of-orders/) | Easy |
| [0596-classes-with-at-least-5-students](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0596-classes-with-at-least-5-students/) | Easy |
| [0620-not-boring-movies](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0620-not-boring-movies/) | Easy |
| [1141-user-activity-for-the-past-30-days-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1141-user-activity-for-the-past-30-days-i/) | Easy |
| [1193-monthly-transactions-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1193-monthly-transactions-i/) | Medium |
| [1327-list-the-products-ordered-in-a-period](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1327-list-the-products-ordered-in-a-period/) | Easy |
## String
| Problem Name | Difficulty |
| ------- | ------- |
| [0657-robot-return-to-origin](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0657-robot-return-to-origin/) | Easy |
| [1930-unique-length-3-palindromic-subsequences](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1930-unique-length-3-palindromic-subsequences/) | Medium |
| [2452-words-within-two-edits-of-dictionary](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2452-words-within-two-edits-of-dictionary/) | Medium |
| [2833-furthest-point-from-origin](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2833-furthest-point-from-origin/) | Easy |
| [3121-count-the-number-of-special-characters-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3121-count-the-number-of-special-characters-ii/) | Medium |
## Greedy
| Problem Name | Difficulty |
| ------- | ------- |
| [0757-set-intersection-size-at-least-two](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0757-set-intersection-size-at-least-two/) | Hard |
| [1262-greatest-sum-divisible-by-three](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1262-greatest-sum-divisible-by-three/) | Medium |
| [2078-two-furthest-houses-with-different-colors](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2078-two-furthest-houses-with-different-colors/) | Easy |
| [2141-maximum-running-time-of-n-computers](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2141-maximum-running-time-of-n-computers/) | Hard |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i/) | Easy |
## Bit Manipulation
| Problem Name | Difficulty |
| ------- | ------- |
| [1018-binary-prefix-divisible-by-5](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1018-binary-prefix-divisible-by-5/) | Easy |
| [1930-unique-length-3-palindromic-subsequences](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1930-unique-length-3-palindromic-subsequences/) | Medium |
## Prefix Sum
| Problem Name | Difficulty |
| ------- | ------- |
| [1590-make-sum-divisible-by-p](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1590-make-sum-divisible-by-p/) | Medium |
| [1930-unique-length-3-palindromic-subsequences](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1930-unique-length-3-palindromic-subsequences/) | Medium |
| [3381-maximum-subarray-sum-with-length-divisible-by-k](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3381-maximum-subarray-sum-with-length-divisible-by-k/) | Medium |
## Tree
| Problem Name | Difficulty |
| ------- | ------- |
| [2872-maximum-number-of-k-divisible-components](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2872-maximum-number-of-k-divisible-components/) | Hard |
## Depth-First Search
| Problem Name | Difficulty |
| ------- | ------- |
| [1306-jump-game-iii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1306-jump-game-iii/) | Medium |
| [1722-minimize-hamming-distance-after-swap-operations](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1722-minimize-hamming-distance-after-swap-operations/) | Medium |
| [2872-maximum-number-of-k-divisible-components](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2872-maximum-number-of-k-divisible-components/) | Hard |
## Binary Search
| Problem Name | Difficulty |
| ------- | ------- |
| [0154-find-minimum-in-rotated-sorted-array-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/0154-find-minimum-in-rotated-sorted-array-ii/) | Hard |
| [1855-maximum-distance-between-a-pair-of-values](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1855-maximum-distance-between-a-pair-of-values/) | Medium |
| [2141-maximum-running-time-of-n-computers](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2141-maximum-running-time-of-n-computers/) | Hard |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i/) | Easy |
## Two Pointers
| Problem Name | Difficulty |
| ------- | ------- |
| [1855-maximum-distance-between-a-pair-of-values](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1855-maximum-distance-between-a-pair-of-values/) | Medium |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i/) | Easy |
## Geometry
| Problem Name | Difficulty |
| ------- | ------- |
| [3623-count-number-of-trapezoids-i](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3623-count-number-of-trapezoids-i/) | Medium |
| [3625-count-number-of-trapezoids-ii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/3625-count-number-of-trapezoids-ii/) | Hard |
## Union-Find
| Problem Name | Difficulty |
| ------- | ------- |
| [1722-minimize-hamming-distance-after-swap-operations](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1722-minimize-hamming-distance-after-swap-operations/) | Medium |
## Trie
| Problem Name | Difficulty |
| ------- | ------- |
| [2452-words-within-two-edits-of-dictionary](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2452-words-within-two-edits-of-dictionary/) | Medium |
## Counting
| Problem Name | Difficulty |
| ------- | ------- |
| [2833-furthest-point-from-origin](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/2833-furthest-point-from-origin/) | Easy |
## Breadth-First Search
| Problem Name | Difficulty |
| ------- | ------- |
| [1306-jump-game-iii](https://github.com/MuhammadShayan8401/leetcode-solutions/tree/main/1306-jump-game-iii/) | Medium |
<!---LeetCode Topics End-->