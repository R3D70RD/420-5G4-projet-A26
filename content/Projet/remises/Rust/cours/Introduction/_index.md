+++
title = "Introduction Rust"
weight = 1
+++

Rust est un langage de programmation développé par Graydon Hoare, un employé de Mozilla, en 2006.

Il est considérer comme le meilleur langage de programmation dans la sécurité mémoire.

>[!tip]- Installation
> Lien d'installation de rust : https://rust-lang.org/tools/install/
>
>Lien de la documentation rust: https://doc.rust-lang.org/book/
>
> Installer l'extension sur vs code: rust-analyzer

## Une gestion de la mémoire manuelle


## Partie code
Exemple de code en rust:

```Rust
fn main() {
    println!("Bonjour !");
}
```
Commande de compilation dans le terminal:
```bash
$ rustc main.rs
```
- `rustc` est le compilateur
- `main.rs` est le nom du fichier à compiler

Commande d'exécution:
```bash
$ ./main
```
## Règle sur les variables
1. Les variabels doivent être attribué avec `let`.
2. Les variables sont immuables. Donc, ils ne peuvent pas être modifié.
Cependant, il y a des exceptions.

`mut` permet de modifié la variable dans un programme. 
Exemple de code en rust:
```Rust
use std::io::{self, Write};
use rand::RngExt;

fn main(){
    let mut rng = rand::rng();
    let number = rng.random_range(1..=10);
    println!("Devine un chiffre de 1 à 10");
    print!("Tape ton choix: ");
    io::stdout().flush().unwrap();
    let mut guess = String::new();
    io::stdin()
        .read_line(&mut guess)
        .expect("Echec");
    println!("Votre choix: {}",guess);
    println!("Chiffre aléatoire: {}", number)
    if guess.trim().parse::<u32>().unwrap() == number {
        println!("Bravo! Tu as trouvé le chiffre!");
    } else {
        println!("Perdu! Le nombre était {}", number);
    }
}
```
- `use` Fait appel a des libraries
- `let` Déclare la variable
- `mut` Permet le modification de la variable
- `&mut guess` Envoie une référence à une variable pour que la méthode read_line() initalise la réponse de l'utilisateur dans le String.

```Bash
Devine un chiffre de 1 à 10
Tape ton choix: 3
Votre choix: 3

Chiffre aléatoire: 9
Perdu! Le nombre etait 9.
```
>[!tip]-Rust permet l'encodage en `UTF-8`.
>Donc, on peut aussi inclure des emojis dans nos variables.
>Cependant, l'émoji est une variable `char`.
>
>Voici un exemple:
>```Rust
>fn main(){
>    let emojiRire = '😂';
>   println!("Emoji: {}",emojiRire)
>}
>```
>Résultat:
>```Bash
>Emoji: 😂
>```


Source:
https://rust-lang.org/
https://rust-lang.org/learn/
https://rustlings.rust-lang.org/
https://code.visualstudio.com/docs/languages/rust

