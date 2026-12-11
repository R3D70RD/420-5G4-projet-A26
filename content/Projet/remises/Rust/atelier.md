+++
title = "Atelier"
weight = 3
+++

Votre atelier, avec un éventuelle lien vers un repos git.

## Exercices

Q1.
```Rust
fn afficher(s: String) {
    println!("{s}");
}

fn main() {
    let message = String::from("bonjour");
    afficher(message);
    println!("{message}");
}
```
Q2.

```Rust
fn main() {
    let r;
    {
        let x = 5;
        r = &x;
    }
    println!("{r}");
}
```
Q3.

```Rust
fn main() {
    let mut nombres = vec![1, 2, 3];
    let premier = &nombres[0];
    nombres.push(4);
    println!("{premier}");
}
```



## Corrige:

Q1.
```Rust
fn afficher(s: &str) {
    println!("{s}");
}

fn main() {
    let message = String::from("bonjour");
    afficher(&message);
    println!("{message}");
}
```

Q2.
``` Rust
fn main() {
    let x = 5;
    let r = &x;
    println!("{r}");
}
```
Q3.
```Rust
fn main() {
    let mut nombres = vec![1, 2, 3];
    let premier = nombres[0]; 
    nombres.push(4);
    println!("{premier}");
}
```