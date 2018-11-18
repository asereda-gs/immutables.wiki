Current document outlines some ideas for improving Criteria API

### Criteria (aka sql where clause)
For each attribute codegen Constraint classes depending on its type

```java
interface ObjectConstraint<T, C extends ModelConstraint<T>> {
   C equalTo(T value);
}

interface ComparableConstraint<T extends Comparable<T>, C extends ModelConstraint<T>> {
   C lessThan(T value);
   C atMost(T value);
   C greaterThan(T value);
   C atLeast(T value);
}
```
