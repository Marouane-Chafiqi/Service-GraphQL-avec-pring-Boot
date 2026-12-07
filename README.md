# TP 15 - Service GraphQL avec Spring Boot

Petit service GraphQL pour gérer des comptes bancaires et leurs transactions.
Le projet suit les étapes du TP (entités, schéma GraphQL, contrôleur, gestion des exceptions, tests avec GraphiQL, puis ajout des transactions).

## Technologies

- Java 17 ou plus
- Spring Boot 3.3.5
- Spring for GraphQL
- Spring Data JPA
- Base H2 en mémoire
- Lombok
- Maven

## Lancer le projet

1. Ouvrir le dossier `graph` dans IntelliJ (File > Open, puis choisir le `pom.xml`).
2. Attendre que Maven télécharge les dépendances.
3. Activer Lombok : Settings > Build, Execution, Deployment > Compiler > Annotation Processors > "Enable annotation processing".
4. Lancer la classe `GraphApplication`.

L'application démarre sur le port **8083** (voir `application.properties`).

- GraphiQL : http://localhost:8082/graphiql
- Console H2 : http://localhost:8082/h2-console
- Endpoint GraphQL : `POST http://localhost:8082/graphql`

![Le projet dans IntelliJ](<img width="339" height="466" alt="Capture d&#39;écran 2026-12-07 085419" src="https://github.com/user-attachments/assets/bb5ae3ca-3824-4a37-9d8f-801ebeb7608e" />


## Structure du projet

```
src/main/java/ma/projet/graph
    controllers/   CompteControllerGraphQL
    entities/      Compte, TypeCompte, Transaction, TypeTransaction, TransactionRequest
    exception/     GraphQLExceptionHandler
    repositories/  CompteRepository, TransactionRepository
    GraphApplication
src/main/resources
    graphql/schema.graphqls
    application.properties
```

## Base de données H2

Les données sont stockées en mémoire : à chaque redémarrage de l'application, tout est effacé.

Pour se connecter à la console H2 : JDBC URL `jdbc:h2:mem:banque`, utilisateur `sa`, mot de passe vide.
On y retrouve les tables `COMPTE` et `TRANSACTION`.

![Console H2](<img width="704" height="478" alt="Capture d&#39;écran 2026-12-07 091454" src="https://github.com/user-attachments/assets/c8be44e9-8b33-40f8-86ef-d8850ce8aea5" />


## Ce que fait l'API

Requêtes :

- `allComptes` : liste de tous les comptes
- `compteById(id)` : un compte par son identifiant
- `totalSolde` : nombre de comptes, somme et moyenne des soldes
- `compteTransactions(id)` : les transactions d'un compte
- `allTransactions` : toutes les transactions
- `transactionStats` : nombre de transactions, somme des dépôts, somme des retraits

Mutations :

- `saveCompte(compte)` : créer ou modifier un compte
- `addTransaction(transaction)` : ajouter un dépôt ou un retrait à un compte existant

## Tests avec GraphiQL

<img width="1229" height="501" alt="Capture d&#39;écran 2026-12-07 092237" src="https://github.com/user-attachments/assets/9cd888fc-b7cc-4bca-a774-16405b621464" />
<img width="1185" height="408" alt="Capture d&#39;écran 2026-12-07 092311" src="https://github.com/user-attachments/assets/826cafc8-bdf3-46ae-b34a-f4e783e0cffc" />
<img width="1173" height="380" alt="Capture d&#39;écran 2026-12-07 092326" src="https://github.com/user-attachments/assets/874a163f-2d22-4943-a723-462738b47506" />
<img width="1207" height="438" alt="Capture d&#39;écran 2026-12-07 092406" src="https://github.com/user-attachments/assets/1af00450-610d-4dba-873a-df26c757cecc" />
<img width="1195" height="559" alt="Capture d&#39;écran 2026-12-07 092501" src="https://github.com/user-attachments/assets/90fbaf89-49f0-43a5-b884-881117d1e4c9" />


### Requête avec variable

```graphql
query($id: ID) {
  compteById(id: $id) { id type }
}
```

Variables :

```json
{ "id": 1 }
```

### Transactions (étape 8)

Ajouter un dépôt :

```graphql
mutation {
  addTransaction(transaction: { compteId: 1, montant: 500.0, date: "2024/11/18", type: DEPOT }) {
    id
    montant
    type
    compte { id }
  }
}
```

Voir les transactions d'un compte :

```graphql
query { compteTransactions(id: 1) { id montant date type } }
```

Statistiques sur les transactions :

```graphql
query { transactionStats { count sumDepots sumRetraits } }
```

## Remarques

- Le format de date accepté est `"2024/11/18"` (comme dans le TP). Si une erreur de date apparaît, essayer `"2024-11-18"`.
- Dans `addTransaction`, l'argument s'appelle `transaction` dans le schéma, donc le contrôleur utilise `@Argument("transaction")`.
- Les avertissements au démarrage sur `SoldeStats` et `TransactionStats` ("Unmapped fields") sont normaux : ces deux résultats sont renvoyés sous forme de `Map`.
