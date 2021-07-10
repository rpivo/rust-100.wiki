The previous lesson made use of the **array** type.

```rs
fn main() {
    let a = [1,2,3];
    for n in a { println!("{}", n); }
}
```
Arrays are not **growable**. This means that you must define the size (and amount of memory) that the data takes when you first declare the variable. You cannot adjust that size after the initial declaration.