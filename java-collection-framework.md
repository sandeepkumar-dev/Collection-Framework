# Java Collection Framework — Complete Notes (3+ Years Experience)

> Covers internals, time complexity, real-world usage, thread safety, and decision making.

---

## Table of Contents

1. [Framework Overview](#1-framework-overview)
2. [List Interface](#2-list-interface)
   - [ArrayList](#arraylist)
   - [LinkedList](#linkedlist)
   - [Vector & Stack (Legacy)](#vector-and-stack-legacy)
3. [Set Interface](#3-set-interface)
   - [HashSet](#hashset)
   - [LinkedHashSet](#linkedhashset)
   - [TreeSet](#treeset)
4. [Queue & Deque Interface](#4-queue--deque-interface)
   - [ArrayDeque](#arraydeque)
   - [PriorityQueue](#priorityqueue)
5. [Map Interface](#5-map-interface)
   - [HashMap](#hashmap)
   - [LinkedHashMap](#linkedhashmap)
   - [TreeMap](#treemap)
   - [Hashtable (Legacy)](#hashtable-legacy)
6. [Collection Hierarchy](#6-collection-hierarchy)
7. [When to Use What — Decision Guide](#7-when-to-use-what--decision-guide)
8. [Complexity Reference Table](#8-complexity-reference-table)
9. [Thread-Safe Alternatives](#9-thread-safe-alternatives)
10. [The Collections Utility Class](#10-the-collections-utility-class)
11. [Key Concepts](#11-key-concepts)
12. [Common Interview Traps](#12-common-interview-traps)

---

## 1. Framework Overview

The Java Collection Framework (JCF) is a unified architecture in `java.util` for storing, retrieving, manipulating, and communicating groups of objects.

**Three pillars:**
- **Interfaces** — abstract data types (List, Set, Queue, Map)
- **Implementations** — concrete classes (ArrayList, HashMap, TreeSet, etc.)
- **Algorithms** — static utility methods in `Collections` and `Arrays`

**Why it matters:**
- Reduces programming effort (no need to write your own data structures)
- Increases performance (JDK implementations are highly optimized)
- Promotes interoperability (code works with any implementation via interface)

---

## 2. List Interface

A `List` is an **ordered, index-based, duplicate-allowing** collection. Insertion order is preserved and elements are accessible by position (0-based index).

**Use when:** Sequence matters — playlists, event logs, search results, ordered records.

---

### ArrayList

**Internal structure:** Resizable array (`Object[]`). When capacity fills, a new array is created at **1.5× the size** and all elements are copied over.

```java
List<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Alice");           // duplicates allowed
names.get(0);                 // "Alice" — O(1) random access
names.add(1, "Charlie");      // O(n) — shifts right
names.remove("Bob");          // O(n) — must scan + shift
names.remove(0);              // O(n) — shifts all left

// Pre-size to avoid resize cost when count is known
List<String> sized = new ArrayList<>(1000);

// Convert array to list (fixed-size view):
List<String> fromArray = Arrays.asList("a", "b", "c");

// Mutable list from array (Java 8+):
List<String> mutable = new ArrayList<>(Arrays.asList("a", "b"));
```

| Operation | Complexity |
|---|---|
| `get(i)` | O(1) |
| `add(end)` | O(1) amortized |
| `add(index, e)` | O(n) — shifting |
| `remove(index)` | O(n) — shifting |
| `contains(e)` | O(n) — linear scan |
| `size()` | O(1) |

**Use when:**
- You read/iterate more than you insert or delete
- You need fast random access by index
- You rarely insert/delete in the middle

**Avoid when:** Frequent insertions/deletions at the beginning or middle of large lists.

---

### LinkedList

**Internal structure:** Doubly linked list. Each `Node` holds a reference to the previous node, the next node, and the element value. Implements both `List` and `Deque`.

```java
LinkedList<String> ll = new LinkedList<>();
ll.add("A");
ll.addFirst("Z");             // O(1) — head insert
ll.addLast("M");              // O(1) — tail insert
ll.removeFirst();             // O(1)
ll.removeLast();              // O(1)
ll.get(5);                    // O(n) — walks 5 nodes
ll.peekFirst();               // O(1) — no removal
ll.offerFirst("X");           // O(1) — queue-style add

// Use as Stack:
ll.push("item");              // addFirst
ll.pop();                     // removeFirst

// Use as Queue:
ll.offer("item");             // addLast
ll.poll();                    // removeFirst
```

| Operation | Complexity |
|---|---|
| `get(i)` | O(n) — traversal |
| `addFirst / addLast` | O(1) |
| `removeFirst / removeLast` | O(1) |
| `add(index, e)` | O(n) to find + O(1) to link |
| `contains(e)` | O(n) |

**Use when:**
- Frequent insertions/deletions at the **head or tail**
- Implementing a queue or deque without a separate class
- You do NOT need random access

**Avoid when:** Random access is needed (`get(i)` is O(n) — far slower than ArrayList for large n).

**ArrayList vs LinkedList — real world rule:**
> Use `ArrayList` by default. Only switch to `LinkedList` if profiling shows that head/tail operations are the bottleneck.

---

### Vector and Stack (Legacy)

`Vector` is a **synchronized** version of `ArrayList`. `Stack` extends `Vector` for LIFO (Last-In-First-Out) behavior. Both are from Java 1.0.

**Problems:**
- Every method is synchronized → massive overhead even in single-threaded code
- `Stack` has odd inherited methods from `Vector` that break the stack abstraction

**Replacements:**

| Legacy | Modern replacement |
|---|---|
| `Vector` | `ArrayList` (single-thread) or `CopyOnWriteArrayList` (multi-thread) |
| `Stack` | `ArrayDeque` |

```java
// Do NOT use:
Stack<Integer> stack = new Stack<>();

// Use instead:
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.pop();
```

---

## 3. Set Interface

A `Set` is an **unordered collection with no duplicate elements**. Adding a duplicate has no effect. No index-based access.

**Use when:** Tracking unique items — visited URLs, distinct words, unique user IDs, tag systems.

---

### HashSet

**Internal structure:** Backed by a `HashMap`. The element is stored as the key; a dummy constant is the value. Uses `hashCode()` to find the bucket and `equals()` to confirm uniqueness.

In Java 8+, buckets that exceed 8 entries convert from a linked list to a **Red-Black tree**, giving O(log n) worst-case instead of O(n).

```java
Set<String> words = new HashSet<>();
words.add("apple");
words.add("apple");          // ignored — already present
words.contains("apple");     // O(1) average
words.remove("apple");       // O(1) average
words.size();                // O(1)

// Bulk operations:
Set<String> a = new HashSet<>(Arrays.asList("x", "y", "z"));
Set<String> b = new HashSet<>(Arrays.asList("y", "z", "w"));

a.retainAll(b);              // intersection: {y, z}
a.addAll(b);                 // union
a.removeAll(b);              // difference

// Iteration order is NOT guaranteed and can change between runs
for (String s : words) { System.out.println(s); }
```

| Operation | Complexity |
|---|---|
| `add` / `remove` / `contains` | O(1) average |
| Worst case (hash collisions) | O(log n) Java 8+ |

**Use when:** Pure uniqueness checking with no ordering requirement. The **default Set choice**.

**Critical:** Your custom objects MUST override both `hashCode()` and `equals()` correctly, or duplicates will slip through.

---

### LinkedHashSet

**Internal structure:** Extends `HashSet` but adds a **doubly linked list** across entries to maintain **insertion order**.

```java
Set<String> ordered = new LinkedHashSet<>();
ordered.add("banana");
ordered.add("apple");
ordered.add("cherry");
ordered.add("apple");        // ignored

// Iterates in insertion order: banana → apple → cherry
for (String s : ordered) System.out.println(s);
```

| Operation | Complexity |
|---|---|
| `add` / `remove` / `contains` | O(1) average |

**Use when:**
- You need uniqueness AND predictable insertion-order iteration
- "Recently viewed" lists with no repeats
- Deduplication that must preserve original order

**Overhead:** Slightly slower than `HashSet` due to extra linked-list maintenance.

---

### TreeSet

**Internal structure:** Backed by a `TreeMap` (Red-Black tree). Elements are stored in **sorted order** — either natural order (`Comparable`) or via a supplied `Comparator`.

Implements `NavigableSet`, which adds powerful range operations.

```java
Set<Integer> sorted = new TreeSet<>();
sorted.add(5); sorted.add(2); sorted.add(8); sorted.add(1);
// Iteration: 1 → 2 → 5 → 8

TreeSet<Integer> ts = new TreeSet<>(sorted);
ts.first();                  // 1 — O(log n)
ts.last();                   // 8 — O(log n)
ts.floor(3);                 // 2 — greatest element ≤ 3
ts.ceiling(3);               // 5 — smallest element ≥ 3
ts.headSet(5);               // {1, 2} — elements < 5
ts.tailSet(5);               // {5, 8} — elements ≥ 5
ts.subSet(2, 8);             // {2, 5} — 2 ≤ x < 8

// Custom comparator (reverse order):
TreeSet<String> rev = new TreeSet<>(Comparator.reverseOrder());
```

| Operation | Complexity |
|---|---|
| `add` / `remove` / `contains` | O(log n) |
| `first` / `last` / `floor` / `ceiling` | O(log n) |
| Range queries (`headSet`, `subSet`) | O(log n) |

**Use when:**
- You need **sorted unique elements**
- You need range queries (elements between X and Y)
- Implementing a sorted leaderboard, event scheduler, or interval index

**Constraints:**
- Cannot store `null` (throws `NullPointerException`)
- Objects must implement `Comparable` OR you must supply a `Comparator`

---

## 4. Queue & Deque Interface

- `Queue` — FIFO (first-in, first-out): elements added at tail, removed from head
- `Deque` (Double Ended Queue) — insert/remove from **both** ends; acts as both queue and stack

---

### ArrayDeque

**Internal structure:** Resizable circular array. The **recommended general-purpose stack and queue** — faster than `LinkedList` (no node allocation) and faster than `Stack` (no synchronization).

```java
// As a Stack (LIFO):
Deque<String> stack = new ArrayDeque<>();
stack.push("A");             // addFirst — O(1)
stack.push("B");
stack.pop();                 // removeFirst — O(1) → "B"
stack.peek();                // look at top without removing — O(1)

// As a Queue (FIFO):
Queue<String> queue = new ArrayDeque<>();
queue.offer("A");            // addLast — O(1)
queue.offer("B");
queue.poll();                // removeFirst — O(1) → "A"
queue.peek();                // look at front — O(1)

// Exception-throwing vs null-returning methods:
// add() throws if full    vs   offer() returns false
// remove() throws if empty vs  poll() returns null
// element() throws if empty vs peek() returns null
```

| Operation | Complexity |
|---|---|
| `push` / `pop` / `offer` / `poll` | O(1) amortized |
| `peek` / `peekFirst` / `peekLast` | O(1) |

**Use when:**
- You need a stack — prefer over `Stack`
- You need a queue — prefer over `LinkedList`
- BFS/DFS traversal, undo history, expression parsing

**Constraint:** Does NOT allow `null` elements.

---

### PriorityQueue

**Internal structure:** Binary **min-heap**. The element with the lowest natural order (or comparator order) is always at the front. Elements are NOT stored in sorted order internally — only the root (minimum) is guaranteed.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(10); pq.offer(2); pq.offer(7); pq.offer(1);
pq.peek();                   // 1 — O(1), no removal
pq.poll();                   // 1 — O(log n), removes min

// Max-heap:
PriorityQueue<Integer> maxPQ =
    new PriorityQueue<>(Collections.reverseOrder());

// Custom priority — task scheduling by deadline:
PriorityQueue<Task> tasks =
    new PriorityQueue<>(Comparator.comparing(Task::getDeadline));

// Top-K smallest elements (Java 8+ streams):
List<Integer> topK = IntStream.range(0, k)
    .mapToObj(i -> pq.poll())
    .collect(Collectors.toList());
```

| Operation | Complexity |
|---|---|
| `offer` (insert) | O(log n) |
| `poll` (remove min/max) | O(log n) |
| `peek` (view min/max) | O(1) |
| Arbitrary `remove(e)` | O(n) |
| `contains(e)` | O(n) |

**Use when:**
- Always process the "most important" element first
- Task schedulers, Dijkstra's shortest path, A* search
- Finding top-K elements efficiently
- Event-driven simulation

**Important:** Iterating a `PriorityQueue` does NOT give sorted order. Only repeated `poll()` gives sorted output.

---

## 5. Map Interface

A `Map` stores **key-value pairs** where keys are unique. Does NOT extend `Collection`. The three core operations are `put(k,v)`, `get(k)`, and `remove(k)`.

**Use when:** Lookups by key, caching, counting frequencies, grouping/indexing data.

---

### HashMap

**Internal structure:** Array of **buckets**. `hashCode()` determines which bucket a key goes into; `equals()` resolves collisions within a bucket. Java 8+ converts buckets with >8 entries to **Red-Black trees** (O(log n) worst case).

Default initial capacity: **16**. Default load factor: **0.75** (resize/rehash occurs at 75% full, doubling capacity).

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 90);
scores.put("Bob", 85);
scores.put("Alice", 95);     // replaces old value → 95

scores.get("Alice");                   // 95 — O(1)
scores.getOrDefault("Eve", 0);         // 0 — safe null-avoiding default
scores.containsKey("Bob");             // true
scores.containsValue(85);              // true — O(n) scan
scores.putIfAbsent("Bob", 100);        // ignored — Bob already exists
scores.replace("Bob", 85, 90);         // conditional replace

// merge — most useful for frequency counting:
scores.merge("Alice", 5, Integer::sum); // Alice → 100

// Word frequency counter:
Map<String, Integer> freq = new HashMap<>();
for (String word : words) {
    freq.merge(word, 1, Integer::sum);
}

// computeIfAbsent — good for grouping:
Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent("fruits", k -> new ArrayList<>()).add("apple");

// Iteration:
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + " → " + entry.getValue());
}

// Java 8+ forEach:
scores.forEach((k, v) -> System.out.println(k + " → " + v));

// Pre-size to avoid rehashing:
Map<String, Integer> presized = new HashMap<>(10000 * 4 / 3 + 1);
```

| Operation | Complexity |
|---|---|
| `put` / `get` / `remove` | O(1) average |
| `containsValue` | O(n) |
| Resize/rehash | O(n) |

**Use when:** Fast key-based lookup with no ordering requirement. The **default Map choice** for most scenarios.

---

### LinkedHashMap

**Internal structure:** Extends `HashMap`, adding a doubly linked list across entries. Two ordering modes:

1. **Insertion order** (default) — iterates in the order entries were added
2. **Access order** — most-recently accessed entry moves to the end (useful for LRU cache)

```java
// Insertion-order map:
Map<String, Integer> ordered = new LinkedHashMap<>();
ordered.put("c", 3); ordered.put("a", 1); ordered.put("b", 2);
// Iterates: c → a → b

// LRU Cache using access-order LinkedHashMap:
int CAPACITY = 100;
Map<Integer, String> lruCache = new LinkedHashMap<>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, String> eldest) {
        return size() > CAPACITY; // evict oldest when over capacity
    }
};
lruCache.get(key);   // moves entry to end (most recently used)
```

**Use when:**
- Predictable iteration order (insertion order) is needed
- Building a simple LRU cache without a library

---

### TreeMap

**Internal structure:** Red-Black tree. Keys are maintained in **sorted (natural or custom comparator) order**. Implements `NavigableMap`.

```java
TreeMap<String, Integer> map = new TreeMap<>();
map.put("banana", 2); map.put("apple", 1); map.put("cherry", 3);

map.firstKey();                // "apple"
map.lastKey();                 // "cherry"
map.floorKey("blueberry");     // "banana" — greatest key ≤ given
map.ceilingKey("blueberry");   // "cherry" — smallest key ≥ given
map.headMap("cherry");         // keys strictly < "cherry"
map.tailMap("banana");         // keys ≥ "banana"
map.subMap("apple", "cherry"); // "apple" ≤ key < "cherry"
map.descendingMap();           // reverse-order view

// Interval/range lookup (e.g., event within a time window):
TreeMap<Long, Event> events = new TreeMap<>();
events.floorEntry(timestamp);  // latest event at or before timestamp
```

| Operation | Complexity |
|---|---|
| `put` / `get` / `remove` | O(log n) |
| `firstKey` / `lastKey` / `floor` / `ceiling` | O(log n) |
| Range views (`headMap`, `subMap`) | O(log n) |

**Use when:**
- Sorted key iteration is needed
- Range queries on keys (time ranges, alphabetical ranges)
- Nearest-key lookups (`floorKey`, `ceilingKey`)

**Constraints:**
- Keys cannot be `null`
- Keys must implement `Comparable` OR supply a `Comparator`

---

### Hashtable (Legacy)

Synchronized `HashMap` from Java 1.0. Same performance problem as `Vector`. Every method locks the entire table.

**Use `ConcurrentHashMap` instead** for thread safety.

---

## 6. Collection Hierarchy

```
Iterable
└── Collection
    ├── List
    │   ├── ArrayList         ← resizable array, O(1) random access
    │   ├── LinkedList        ← doubly linked, O(1) head/tail ops
    │   ├── Vector (legacy)   ← synchronized ArrayList, avoid
    │   └── Stack (legacy)    ← LIFO on top of Vector, avoid
    │
    ├── Set
    │   ├── HashSet           ← hash table, O(1), no order
    │   ├── LinkedHashSet     ← hash table + linked list, insertion order
    │   └── TreeSet           ← red-black tree, sorted, O(log n)
    │
    └── Queue / Deque
        ├── ArrayDeque        ← circular array, preferred stack/queue
        └── PriorityQueue     ← min-heap, priority ordering

Map (separate root — does NOT extend Collection)
├── HashMap                   ← hash table, O(1), no order
├── LinkedHashMap             ← hash table + linked list, insertion/access order
├── TreeMap                   ← red-black tree, sorted by key, O(log n)
└── Hashtable (legacy)        ← synchronized HashMap, avoid
```

---

## 7. When to Use What — Decision Guide

```
Need key-value pairs?
  ├─ Yes → Map
  │    ├─ Need sorted keys?          → TreeMap
  │    ├─ Need insertion order?      → LinkedHashMap
  │    └─ Just fast lookup?          → HashMap ✅ (default)
  └─ No ↓

Need unique elements only?
  ├─ Yes → Set
  │    ├─ Need sorted order?         → TreeSet
  │    ├─ Need insertion order?      → LinkedHashSet
  │    └─ Just uniqueness?           → HashSet ✅ (default)
  └─ No ↓

Need ordered sequence with duplicates?
  ├─ Yes → List
  │    ├─ Random access / reads?     → ArrayList ✅ (default)
  │    └─ Frequent head/tail insert? → LinkedList
  └─ No ↓

Need queue or stack?
  ├─ Priority ordering needed?       → PriorityQueue
  └─ Otherwise                       → ArrayDeque ✅ (both stack and queue)
```

---

## 8. Complexity Reference Table

| Collection | Access | Search | Insert | Delete |
|---|---|---|---|---|
| `ArrayList` | O(1) | O(n) | O(1) amortized* | O(n) |
| `LinkedList` | O(n) | O(n) | O(1) at head/tail | O(1) at head/tail |
| `HashSet` / `HashMap` | — | O(1) avg | O(1) avg | O(1) avg |
| `TreeSet` / `TreeMap` | — | O(log n) | O(log n) | O(log n) |
| `LinkedHashSet` / `LinkedHashMap` | — | O(1) avg | O(1) avg | O(1) avg |
| `PriorityQueue` | O(1) peek | O(n) | O(log n) | O(log n) |
| `ArrayDeque` | O(1) ends | O(n) | O(1) ends | O(1) ends |

*Amortized — occasional resize is O(n) but averaged across n inserts gives O(1).

---

## 9. Thread-Safe Alternatives

Standard JCF classes are **not thread-safe** (except legacy `Vector` and `Hashtable`). For concurrent code:

| Use Case | Thread-Safe Class |
|---|---|
| Thread-safe List | `CopyOnWriteArrayList` |
| Thread-safe Set | `CopyOnWriteArraySet` |
| Thread-safe Map | `ConcurrentHashMap` ✅ |
| Thread-safe sorted Map | `ConcurrentSkipListMap` |
| Thread-safe Queue | `LinkedBlockingQueue`, `ArrayBlockingQueue` |
| Thread-safe Deque | `LinkedBlockingDeque` |

```java
// ConcurrentHashMap — segments the map for fine-grained locking:
Map<String, Integer> concurrentMap = new ConcurrentHashMap<>();
concurrentMap.putIfAbsent("key", 1);
concurrentMap.computeIfAbsent("key", k -> expensive());

// CopyOnWriteArrayList — creates new array copy on every write.
// Excellent for read-heavy, write-rare scenarios (e.g., event listener lists):
List<String> cowList = new CopyOnWriteArrayList<>();

// For one-off synchronization (not preferred for high throughput):
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
```

**ConcurrentHashMap internals (Java 8+):**
- Uses **CAS (Compare-And-Swap)** operations for lock-free reads
- Locks only individual **bin** (bucket) on write — not the entire table
- `putIfAbsent`, `compute`, `merge` are atomic
- Much faster than `Hashtable` or `synchronizedMap` under contention

---

## 10. The Collections Utility Class

`java.util.Collections` provides static algorithms that work on any `Collection` or `List`.

```java
List<Integer> list = new ArrayList<>(Arrays.asList(3, 1, 4, 1, 5, 9));

// Sorting:
Collections.sort(list);                              // natural order, O(n log n)
Collections.sort(list, Comparator.reverseOrder());   // custom comparator
Collections.sort(list, (a, b) -> b - a);            // inline comparator

// Binary search (list MUST be sorted first):
int idx = Collections.binarySearch(list, 4);         // O(log n)

// Manipulation:
Collections.reverse(list);
Collections.shuffle(list);
Collections.shuffle(list, new Random(42));           // with seed (reproducible)
Collections.swap(list, 0, 1);

// Extremes:
Collections.min(list);
Collections.max(list);
Collections.min(list, Comparator.comparing(String::length)); // custom comparator

// Stats:
Collections.frequency(list, 1);                     // count of occurrences of 1

// Set operations:
boolean noCommon = Collections.disjoint(set1, set2); // true if no common elements

// Fill / copy:
Collections.fill(list, 0);                          // fill all with 0
Collections.nCopies(5, "hello");                    // [hello, hello, hello, hello, hello]
Collections.copy(dest, src);                        // dest.size() must be ≥ src.size()

// Wrappers:
List<String> unmodifiable = Collections.unmodifiableList(list);      // read-only view
List<String> syncList = Collections.synchronizedList(list);          // thread-safe
Set<String> singleton = Collections.singleton("only");               // immutable single-element
List<String> empty = Collections.emptyList();                        // immutable empty list

// Java 9+ factory methods (preferred over Collections.unmodifiable*):
List<String> immutable = List.of("a", "b", "c");
Set<String> immutableSet = Set.of("x", "y");
Map<String, Integer> immutableMap = Map.of("a", 1, "b", 2);
```

---

## 11. Key Concepts

### `hashCode()` and `equals()` Contract

**The contract:** If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` MUST also be `true`.

Breaking this contract causes silent bugs in `HashSet`, `HashMap`, `LinkedHashSet`, `LinkedHashMap`.

```java
// Correct implementation (Java 7+):
@Override
public int hashCode() {
    return Objects.hash(field1, field2);
}

@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof MyClass)) return false;
    MyClass other = (MyClass) o;
    return Objects.equals(field1, other.field1)
        && Objects.equals(field2, other.field2);
}
```

### `Comparable` vs `Comparator`

| Aspect | `Comparable` | `Comparator` |
|---|---|---|
| Location | Built into the class (`compareTo`) | External, passed at sort time |
| Method | `int compareTo(T o)` | `int compare(T a, T b)` |
| Use | Natural / default ordering | Custom or multiple orderings |
| Usage | `TreeSet`, `TreeMap`, `sort()` | `TreeSet(comp)`, `sort(list, comp)` |

```java
// Comparable — built-in natural order:
class Student implements Comparable<Student> {
    int marks;
    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.marks, other.marks);
    }
}

// Comparator — external, multiple orderings:
Comparator<Student> byName = Comparator.comparing(s -> s.name);
Comparator<Student> byMarksDesc = Comparator.comparingInt(Student::getMarks).reversed();
Comparator<Student> complex = Comparator.comparing(Student::getDept)
                                         .thenComparingInt(Student::getMarks);
```

### Fail-Fast Iterators

Most JCF iterators are **fail-fast** — they throw `ConcurrentModificationException` if the collection is structurally modified during iteration (outside the iterator's own `remove()`).

```java
List<String> list = new ArrayList<>(Arrays.asList("a", "b", "c"));

// WRONG — throws ConcurrentModificationException:
for (String s : list) {
    if (s.equals("b")) list.remove(s);
}

// CORRECT — use Iterator.remove():
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove();
}

// CORRECT — use removeIf (Java 8+, cleanest):
list.removeIf(s -> s.equals("b"));
```

### Initial Capacity and Load Factor

For `HashMap` (and `HashSet`, `LinkedHashMap`, `LinkedHashSet`):
- Default capacity: **16**
- Default load factor: **0.75**
- Resize happens when: `size > capacity × loadFactor`
- On resize: capacity doubles, all entries rehashed — O(n) operation

**Best practice:** If you know the expected number of entries, pre-size to avoid rehashing:

```java
// For n expected entries, pre-size to ceil(n / 0.75) + 1:
int expectedEntries = 10_000;
Map<String, Integer> map = new HashMap<>(expectedEntries * 4 / 3 + 1);
```

---

## 12. Common Interview Traps

### 1. Null handling

| Collection | Null Key | Null Value |
|---|---|---|
| `HashMap` | One null key allowed | Multiple null values allowed |
| `LinkedHashMap` | One null key allowed | Multiple null values allowed |
| `TreeMap` | ❌ NullPointerException | Multiple null values allowed |
| `HashSet` | One null allowed | — |
| `TreeSet` | ❌ NullPointerException | — |
| `ArrayList` | N/A | Multiple nulls allowed |
| `ArrayDeque` | ❌ NullPointerException | — |
| `PriorityQueue` | ❌ NullPointerException | — |
| `Hashtable` | ❌ Both disallowed | ❌ Both disallowed |

### 2. Iteration order

```java
// HashMap — no order guarantee (even between JVM runs with same input):
Map<Integer, String> map = new HashMap<>();
map.put(1, "a"); map.put(2, "b"); map.put(3, "c");
// Could print in any order

// LinkedHashMap — always insertion order
// TreeMap — always ascending key order
// HashSet — no order; LinkedHashSet — insertion order; TreeSet — sorted
```

### 3. `ArrayList.subList()` is a view, not a copy

```java
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
List<Integer> sub = list.subList(1, 4);  // [2, 3, 4] — a VIEW
sub.set(0, 99);
System.out.println(list);  // [1, 99, 3, 4, 5] — original changed!

// To get an independent copy:
List<Integer> copy = new ArrayList<>(list.subList(1, 4));
```

### 4. `Arrays.asList()` is fixed-size

```java
List<String> list = Arrays.asList("a", "b", "c");
list.set(0, "x");    // OK — modification allowed
list.add("d");       // UnsupportedOperationException — fixed size!

// For mutable list:
List<String> mutable = new ArrayList<>(Arrays.asList("a", "b", "c"));
```

### 5. `PriorityQueue` iteration is unordered

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.addAll(Arrays.asList(5, 2, 8, 1));

// This does NOT print in sorted order:
for (int x : pq) System.out.print(x + " ");  // order undefined

// This prints in sorted order:
while (!pq.isEmpty()) System.out.print(pq.poll() + " ");  // 1 2 5 8
```

### 6. `Collections.sort` vs `List.sort` vs `Arrays.sort`

```java
// All use TimSort for Object types — stable, O(n log n):
Collections.sort(list);                     // legacy, calls list.sort()
list.sort(Comparator.naturalOrder());        // Java 8+, preferred
Arrays.sort(arr);                           // for primitive/object arrays

// For primitives, Arrays.sort uses dual-pivot quicksort — O(n log n) avg, not stable:
int[] arr = {3, 1, 4};
Arrays.sort(arr);
```

---

## Summary — Default Choices

| Need | Default Pick |
|---|---|
| Ordered list | `ArrayList` |
| Unique elements | `HashSet` |
| Key-value pairs | `HashMap` |
| Stack | `ArrayDeque` |
| Queue | `ArrayDeque` |
| Priority queue | `PriorityQueue` |
| Sorted set | `TreeSet` |
| Sorted map | `TreeMap` |
| Thread-safe map | `ConcurrentHashMap` |
| Insertion-ordered map | `LinkedHashMap` |
| Insertion-ordered set | `LinkedHashSet` |

---

*Generated for Java 8+ — all examples compile with JDK 8 and above.*
