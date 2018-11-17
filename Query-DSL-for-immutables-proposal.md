Current document outlines some ideas for improving Criteria API

### Criteria (aka sql where clause)
For each attribute codegen Constraint classes depending on its type

```java
interface ObjectConstraint<T> {
   equalTo(T other)
}
```
