+++
title = "Structures de controle"
weight = 4
+++

## Synthaxe
La synthaxe de rust est plutot simple a comprendre et ce langage est similaire aux autres langues de programmation.

## Boucle for
``` Rust
fn main() {
    let mut listeNoms = vec!["Bob", "Jonathan", "Marco"];

    for nom in listeNoms {
        println!("{}", nom);
    }
}
```

## If/else
```Rust
fn main() {
    let n = 5;

    if n < 0 {
        print!("{} is negative", n);
    } else if n > 0 {
        print!("{} is positive", n);
    } else {
        print!("{} is zero", n);
    }
}
```
## Match (équivalent de switch)
```Rust
fn main() {
    let num=3;
    match num{
    1=>println!("One"),
    2=>println!("Two"),
    3=>println!("Three"),
    _=>println!("Rest of the number"),
 }
}
```
## While
```Rust
fn main() {
    let mut n = 1;

    while n <= 50 {
        println!("{}",n); 
        n += 1;
    }
}
```

Source:
https://www.geeksforgeeks.org/rust/rust-switch-case/
https://doc.rust-lang.org/rust-by-example/flow_control/while.html
