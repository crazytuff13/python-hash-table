# Python Hash Table

A Python implementation of a hash table data structure 
built from scratch using Object-Oriented Programming.

## Features
- Custom hash function that converts keys into numbers
- Add key-value pairs to the hash table
- Remove key-value pairs from the hash table
- Lookup values by key instantly
- Handles hash collisions using nested dictionaries

## How It Works
The hash function takes a key (string) and converts each 
character into its ASCII value, then sums them up to 
create a unique number. That number determines where the 
value gets stored, allowing for fast retrieval.

## Technologies Used
- Python
- Object-Oriented Programming (OOP)
- Dictionary data structures
- ASCII character encoding

## Example
```python
ht = HashTable()

ht.add("name", "Alice")
ht.add("age", "25")
ht.add("city", "Calgary")

print(ht.lookup("name"))
# Output: Alice

print(ht.lookup("age"))
# Output: 25

ht.remove("city")
print(ht.lookup("city"))
# Output: None
```

## Why Hash Tables?
Hash tables are one of the most important data structures 
in computer science. They allow for near instant lookups 
and are commonly asked about in technical interviews!

## Author
crazytuff13
