+++
title = "Structure"
weight = 7
+++

Dans Rust, on peut créé une classe de données nommé `Struct`(structure). 
Celui-ci garde les propriétés de base d'un objet dans ses accolades. 

On peut utilisé une structure en utilisant une instance  en indiquant le nom de notre structure.
Voici un example:
```Rust
struct Etudiant {
    actif: bool,
    nom: String,
    prenom: String,
    courriel: String,
    password: String,
    age: u64,
}

fn main() {
    let etudiant1 = Etudiant {
        actif: true,
        nom: String::from("Cartier"),
        prenom: String::from("Jacques"),
        courriel: String::from("marco123@example.com"),
        password: String::from("marco123@example.com"),
        age: 16,
    };
}
```