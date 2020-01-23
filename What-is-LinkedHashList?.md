A LinkedHashSet is an ordered version of HashSet that maintains a doubly-linked List across all elements. When the iteration order is needed to be maintained this class is used. When iterating through a HashSet the order is unpredictable, while a LinkedHashSet lets us iterate through the elements in the order in which they were inserted. When cycling through LinkedHashSet using an iterator, the elements will be returned in the order in which they were inserted.

`LinkedHashSet<String> hs = new LinkedHashSet<String>();`

# Difference beetwen HashSet and LinkedHashSet

HashSet is unordered and unsorted Set.
LinkedHashSet is the ordered version of HashSet.

The **only difference** between HashSet and LinkedHashSet is that:
**LinkedHashSet maintains the insertion order.**

When we iterate through a HashSet, the order is unpredictable while it is predictable in case of LinkedHashSet.

The reason for how LinkedHashSet maintains insertion order is that:
The underlying used data structure is Doubly-Linked-List.

