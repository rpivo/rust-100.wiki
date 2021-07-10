The previous lesson made use of the **array** type.

```rs
fn main() {
    let a = [1,2,3];
    for n in a { println!("{}", n); }
}

// 1
// 2
// 3
```
Arrays are not **growable**. This means that you must define the size (and amount of memory) that the data takes when you first declare the variable. You cannot adjust that size after the initial declaration.

You can also use the `[T; N]` (type and count) syntax to declare an array containing `N` number of `T` types. In the example below, `a` is an array that contains `1` three times.

```rs
fn main() {
    let a = [1; 3];
    
    for n in a { println!("{}", n); }
}

// 1
// 1
// 1
```

You can access a particular index of an array with bracket notation.

```rs
fn main() {
    let a = [1, 2, 3];
    
    println!("{}", a[2]); // 3
}
```