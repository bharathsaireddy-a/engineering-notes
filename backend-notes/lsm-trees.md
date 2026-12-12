# LSM-Trees & SSTables: Storage and Retrieval Basics

- **Date:** 2026-12-12
- **Track:** `backend-notes`
- **Tags:** `storage-engines`, `lsm-trees`, `sstables`, `bloom-filters`, `databases`

---

## Intuition: The Vocabulary Notebook Analogy

To understand how databases store and retrieve data under the hood, imagine you are learning a new spoken language (not a programming language). Every day you come across new words and ask someone for their meanings.

### 1. Approach 1 — The Append-Only Notebook
The easiest way to track what you learn is to keep a single notebook and write every new word and its meaning one after another as you hear them.

- **Writes are fast:** You just open the last page and append the new word.
- **Reads are slow:** Later, when you want to find the meaning of a word you wrote down weeks ago, you have to scan your entire notebook from start to finish. Every lookup costs a full scan (`O(N)`).

### 2. Approach 2 — Reserving Alphabetical Pages (Key-Value Organization)
To fix slow lookups, you change how your notebook is organized: you reserve a few pages for each letter (`A`, `B`, `C`, ...) and write words in alphabetical order.

- In this setup, **words are keys** and **meanings are values**—the exact same key-value mapping concept behind a `dict` in Python.
- **Reads become fast:** Finding a word is much easier because everything is sorted.
- **Writes become slower:** Inserting a new word takes more effort because you have to place it in the right sorted spot.

#### The Page-Overflow Problem
What happens when the pages you reserved for a particular letter run out of space? You now have to shift existing words around and readjust the rest of the notebook just to fit one new entry.

---

## How LSM-Trees Solve This

Instead of maintaining one giant, rigid sorted notebook everywhere you go, a **Log-Structured Merge Tree (LSM-Tree)** splits writing and sorting into clean, fast stages.

### 3. SSTables (Sorted String Tables)
An **SSTable (Sorted String Table)** is a file format that stores key-value pairs **sorted by key** on disk. Unlike a fixed set of reserved pages in a notebook, each SSTable segment is written once as a clean sorted file and is **immutable** (never modified in place).

### 4. The Small Pocket Notebook (MemTable) + Segments
You don't carry your huge dictionary everywhere. Instead:

1. **Write to a small pocket notebook first (`MemTable`):** Whenever you learn a new word, you write it into a small, fast in-memory structure (in databases, backed by an append-only Write-Ahead Log on disk for crash safety).
2. **Flush to immutable SSTable segments:** Once your pocket notebook gets full, you sort its entries and save it as a new, small **SSTable segment** on disk, then start a fresh pocket notebook.
3. **Read path (newest to oldest):** When you need to look up a word:
   - First check your **small pocket notebook (`MemTable`)**.
   - If it's not there, check your **SSTable segments** from newest to oldest.

### 5. Merging Segments with Merge Sort (Compaction)
As days go by, you accumulate many small SSTable notebooks. Every day when you're back home, you combine those separate sorted SSTables into a single larger, clean sorted SSTable using the **Merge Sort** algorithm.

- Because every SSTable segment is already sorted, merging them takes linear time (`O(N)`) with sequential disk I/O.
- If the same word (key) appeared in multiple segments (an update or deletion), compaction keeps only the **most recent version** and discards older duplicates.

### 6. Bloom Filters: Knowing When a Word Isn't There
There is still one painful case: **what if you look up a word that isn't in your notes at all?**

Without extra help, you would have to check your MemTable and then scan through *every single* SSTable segment on disk before concluding the word doesn't exist.

**Bloom Filters** solve this:
- Each SSTable has a compact, in-memory **Bloom Filter** summarizing which keys it contains.
- When you search for a word, the Bloom Filter answers in `O(1)` time:
  - **"Definitely not here"** → Skip reading that SSTable completely (zero wasted disk reads).
  - **"Might be here"** → Go check the SSTable (small false-positive rate, zero false negatives).

---

## Quick Recap

| Concept in Analogy | Database Concept | Purpose |
| :--- | :--- | :--- |
| Writing words sequentially at the end | **Append-Only Log / WAL** | Fast `O(1)` durable writes |
| Word → Meaning mapping | **Key-Value Pair** | Fast lookup by key (like Python `dict`) |
| Small pocket notebook | **MemTable** | Fast in-memory writes & recent reads |
| Saved sorted notebooks | **SSTable Segments** | Immutable sorted key-value files on disk |
| Merging notebooks at home via Merge Sort | **Compaction** | Keeps segment count bounded & removes old duplicates |
| Quick checklist before opening a notebook | **Bloom Filter** | Avoids disk reads for missing keys |

---

## Engineering Takeaways
- **Write-optimized:** Random writes turn into fast in-memory writes + sequential disk flushes/merges.
- **Read tradeoff:** Reads may check the MemTable and multiple SSTables, which is why **Bloom Filters** and **background compaction** are essential.
- **Where you see this in practice:** Storage engines like **RocksDB**, **LevelDB**, **Cassandra**, and **ScyllaDB** rely on LSM-Tree designs.
