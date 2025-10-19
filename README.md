# Mon Projet Maven

Ceci est un projet Maven simple qui démontre la structure et l'utilisation d'une application Java de base.

## Résumé

Petite application java qui simule un outil de montage photo et vidéo.

## Structure du Projet

```
projet
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── App.java
│   │   └── resources
│   │       └── application.properties
│   ├── test
│       └── java
│           └── com
│               └── example
│                   └── AppTest.java
├── pom.xml
└── README.md
```

## Prérequis

- Kit de Développement Java (JDK) 8 ou supérieur
- Apache Maven 3.6 ou supérieur

## Compilation du Projet

Pour compiler le projet, naviguez vers le répertoire du projet et exécutez la commande suivante :

```
mvn clean install
```

## Exécution de l'Application

Après avoir compilé le projet, vous pouvez exécuter l'application en utilisant la commande suivante :

```
mvn exec:java
```

## Exécution des Tests

Pour exécuter les tests, utilisez la commande suivante :

```
mvn test
```

## Configuration

Les propriétés de configuration de l'application se trouvent dans le fichier `src/main/resources/application.properties`. Vous pouvez modifier ce fichier pour changer les paramètres de l'application.

## Licence

Ce projet est sous licence MIT. Consultez le fichier `LICENSE` pour plus de détails.
