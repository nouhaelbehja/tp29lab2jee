# TP 29 — Lab 2 : RabbitMQ avec Docker

Ce TP présente la mise en place de RabbitMQ et l'utilisation de son interface d'administration pour créer un exchange, une file et leur liaison, puis publier et consulter un message.

## Objectifs

- Démarrer RabbitMQ dans un conteneur Docker.
- Créer un exchange de type `direct` et une file durable.
- Configurer un binding entre l'exchange et la file.
- Vérifier le routage d'un message depuis l'interface Web.

## Prérequis

- Docker installé et démarré.
- Un navigateur Web.
- Pour le squelette Java fourni : JDK 25 et Maven.

## 1. Démarrer RabbitMQ

Télécharger l'image utilisée dans le TP, puis lancer le conteneur :

```bash
docker pull rabbitmq:3.12.9-management
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management
```

Le port `15672` donne accès à l'interface d'administration ; le port `5672` est utilisé pour les connexions AMQP.

![Téléchargement de l'image et lancement du conteneur RabbitMQ](docs/images/01-docker.png)

## 2. Accéder à l'interface d'administration

Ouvrir [http://localhost:15672](http://localhost:15672) et se connecter avec l'utilisateur `guest` et le mot de passe `guest` pour cet environnement local.

L'onglet **Overview** permet de consulter l'état du serveur, les connexions, les exchanges, les files et les compteurs de messages.

![Vue d'ensemble du serveur RabbitMQ](docs/images/02-overview.png)

## 3. Créer l'exchange

Dans **Exchanges**, créer un exchange avec les paramètres suivants :

| Paramètre | Valeur |
| --- | --- |
| Virtual host | `/` |
| Name | `2iteExchange` |
| Type | `direct` |
| Durability | `Durable` |
| Auto delete | `No` |
| Internal | `No` |

Un exchange `direct` route les messages vers les files dont la clé de liaison correspond exactement à la clé de routage du message.

![Exchange 2iteExchange dans la liste des exchanges](docs/images/03-exchange.png)

## 4. Créer la file

Dans **Queues and Streams**, créer une file classique nommée `2iteQueue`, dans le virtual host `/`, avec la durabilité activée.

![File 2iteQueue créée dans RabbitMQ](docs/images/04-queue.png)

## 5. Lier l'exchange à la file

Ouvrir `2iteExchange`, puis ajouter un binding vers la file `2iteQueue`. Laisser la **Routing key** vide pour reproduire la configuration des captures.

```text
Publication → 2iteExchange (direct) → binding : clé vide → 2iteQueue
```

![Binding de l'exchange vers la file 2iteQueue](docs/images/05-binding.png)

## 6. Publier un message

Dans la section **Publish message** de `2iteExchange`, laisser la clé de routage vide et saisir le payload suivant :

```text
Hi I'm Nouha from RabbitMQ WebUI
```

Cliquer sur **Publish message**. La notification **Message published.** confirme la publication.

![Publication du message depuis l'interface Web](docs/images/06-publication.png)

## 7. Consulter le message

Ouvrir `2iteQueue`, puis utiliser **Get Message(s)** avec un nombre de messages égal à `1`. Le contenu affiché permet de vérifier que le message publié via `2iteExchange` a atteint la file.

La capture utilise le mode **Nack message requeue true** : après consultation, le message est remis dans la file.

![Message reçu dans la file avec son payload](docs/images/07-reception.png)

## Contenu du dépôt

```text
tp29lab2jee/
├── README.md
├── docs/images/           # Captures du TP
├── pom.xml               # Configuration Maven, Java 25
└── src/main/java/com/example/Main.java
```

Le code Java est actuellement un squelette de démonstration sans dépendance RabbitMQ. Les manipulations présentées ici sont réalisées dans l'interface Web.

## Résultat

Les captures illustrent le déploiement du serveur, la création de `2iteExchange` et `2iteQueue`, leur liaison et la consultation du message envoyé depuis l'interface d'administration.
