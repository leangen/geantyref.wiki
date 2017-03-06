# Introduction

This library allows you to
* Check if two types are supertypes of each other
* Get the erasure of a type
* Calculate the _exact supertype_ of a given class

   **Example**

   For
   ```java
   class X<T> implements List<List<T>> {...}
   ```
   and
   ```java
   class Y extends X<String>
   ````
   the exact supertype for interface `List` of `Y` is `List<List<String>>`.
* Get the exact return type of methods, parameter types of methods and constructors, and types of fields (taking type parameters into account)
* Apply capture conversion

With full support for wildcards, array types, raw types and captured types