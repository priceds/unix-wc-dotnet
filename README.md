# 🧮 Unix `wc` Tool — .NET 10 Implementation

A modern, cross-platform implementation of the Unix **`wc` (word count)** command, built using **.NET 10**.

This project is part of the **codingchallenges.fyi** challenge series and focuses on clean architecture, performance, and correctness — not just passing test cases.

---

## 🚀 What This Tool Does

The `wc` command counts:
- 📄 **Lines**
- 🔤 **Words**
- 🧵 **Characters**
- 💾 **Bytes**

This implementation faithfully mirrors the behavior of the original Unix `wc` utility while being written entirely in **modern C#**.

---

## ✨ Features

✔ Supports standard `wc` flags  
✔ Efficient streaming (handles large files)  
✔ Cross-platform (Windows / Linux / macOS)  
✔ Clean, testable, production-style code  
✔ No unnecessary dependencies  

---

## 🧾 Supported Flags

| Flag | Description |
|-----|------------|
| `-l` | Count number of lines |
| `-w` | Count number of words |
| `-c` | Count number of bytes |
| `-m` | Count number of characters |
| _(no flag)_ | Outputs lines, words, and bytes |

---

## 📌 Example Usage

```bash
dotnet run -- -w sample.txt
