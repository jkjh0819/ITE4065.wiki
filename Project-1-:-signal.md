This project solves multi-pattern matching problem.
<br />

# Basic Idea

In single thread, use [Aho-Corasick algorithm](https://en.wikipedia.org/wiki/Aho%E2%80%93Corasick_algorithm).

<br />

### Aho-Corasick Algorithm

Aho-Corasick algorithm is a string search algorithm. Diffrence with KMP algorithm is to find multi pattern within an input. 

This algorithm make a finite state automaton and use failure link to protect backtracking. 

In single thread, Aho-Corasick time complexity is `O(m+n+k)` (m : total sum of pattern length, n : input length, k : the number of pattern).

<br />

# Implementation

There are three steps to satisfy Signal project requirements.

<br>

## 1. Make Finite State Automaton  

Implementation of this step is [AhoCorasick::makeGraph()](https://github.com/jkjh0819/ITE4065/blob/master/project1/ahocorasick.cpp#L42).

Finite State Automaton is implemented by 2d array. Row means each node. Column means each edge composed of a small letter. 

<br />

 (1) Define init state as the number of patterns(words).

 (2) Check whether enough memory is assigned. Enough memory means

 `(the number of patterns + total length of patterns + init state) * 26(the number of small letters)`, 

because each node means a letter of a pattern.

 (3) Initialize all 2d array value to -1(no edge connected).

 (4) loop 5-6 from start to end of patterns

 (5) After follow pre-made edges, not reaching end of current pattern, add edge from current state to new state. 

 (6) Reaching end of current pattern, add edge from current state to new final state(< init state). If any edge is added until get at end of current pattern, swap current state row and new final state row. Then, make edge from current state to new final state. 

<br />

## 2. Add/Delete Operation 

Implementations of this step are [AhoCorasick::addWord(vector<string>)](https://github.com/jkjh0819/ITE4065/blob/master/project1/ahocorasick.cpp#L32) and [AhoCorasick::deleteWord(string)](https://github.com/jkjh0819/ITE4065/blob/master/project1/ahocorasick.cpp#L152).

<br />

- Add

  Before new input query is entered, all words to add are in buffer. After new input query is entered, all words to add are inserted to patterns of finite state automaton. It calls makeGraph().

- Delete

  Because patterns are managed by vector, add index of deleted word to set. It will be checked at search time.

<br />

## 3. Search Matched pattern 

 Implementation of this step is [AhoCorasick::search(string)](https://github.com/jkjh0819/ITE4065/blob/master/project1/ahocorasick.cpp#L107).

<br />

 (1) Initialize check map. It will be used to check whether found word or not.

 (2) loop 3-4 from start to end of input string 

 (3) From init states, follow edges until meet -1. During following edges, save followed edges.

 (4) During following edges, if current state is under init states, it means final state. Therefore, add followed edges to result vector unlessit is found word.

<br />

# Example

Input as follows

```
4
ca
aa
bc
cad
Q caaba
```

Then, Finite State Automaton follows

|      | a    | b    | c    | d    |
| ---- | ---- | ---- | ---- | ---- |
| 0    | -1   | -1   | -1   | 3    |
| 1    | -1   | -1   | -1   | -1   |
| 2    | -1   | -1   | -1   | -1   |
| 3    | -1   | -1   | -1   | -1   |
| 4    | 6    | 7    | 5    | -1   |
| 5    | 0    | -1   | -1   | -1   |
| 6    | 1    | -1   | -1   | -1   |
| 7    | -1   | -1   | 2    | -1   |

Input query is `caaba`. Init state is 4. 

Search process like ` δ(4,caaba,z)┝ δ(5,aaba,c)┝ δ(0,aba,ca) ` . Then `ca` is found. 

Continually, `δ(0,aba,ca) ┝ δ(-1,ba,caa)` . Because state is -1, start `aaba` from init state . 

<br />

# Other Tries

- In multi threads, use KMP algorithm

A thread finds a pattern within input string. 

- Change Aho-Corasick search step to multi threads

Because of thread creation time and shared data, it is slower than single thread Aho-Corasick. 

- Use Thread Pool

Reduce thread creation time. However, because of shared data, it is slower than single thread Aho-Corasick. 

- No shared data

Result vector and check map is shared data before. Change to the way that each thread has each result vector and each check map. Then, combine it in single thread. However, time to initialize check map and to combine all result is too big to reduce time.