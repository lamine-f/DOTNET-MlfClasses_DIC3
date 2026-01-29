# MlfClasses_DIC3

Projet console C# démontrant les concepts de programmation orientée objet (POO).

## Description

Ce projet implémente un système bancaire simplifié avec deux classes principales :

- **BankCustomer** : Représente un client bancaire
- **BankAccount** : Représente un compte bancaire

## Concepts POO démontrés

- Constructeurs (paramétré et statique)
- Champs publics et privés
- Champs statiques (`static`)
- Champs en lecture seule (`readonly`)
- Génération automatique d'identifiants uniques

## Structure du projet

```
MlfClasses_DIC3/
├── Program.cs        # Point d'entrée
├── BankCustomer.cs   # Classe client
├── BankAccount.cs    # Classe compte
└── MlfClasses_DIC3.csproj
```

## Exécution

```bash
dotnet run
```

## Exemple de sortie

```
BankCustomer 1: Tim Shao 0016726362
BankCustomer 2: Lisa Shao 0016726363
BankCustomer 3: Sandy Zoeng 0016726364
Account 1: Account # 16406415, type Checking, balance 0, rate 0, customer ID 0016726362
Account 2: Account # 16406416, type Checking, balance 1500, rate 0, customer ID 0016726363
Account 3: Account # 16406417, type Checking, balance 2500, rate 0, customer ID 0016726364
```
