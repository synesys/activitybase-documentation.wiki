Description de projet
=

But
-
Création d'une solution permettant d'interagir avec un ensemble de modules actuateurs et senseurs via l'interface UART d'un PIC32. La solution se compose des éléments suivants:
* Différents PCB pour la connection des composants: alimentation, connectique USB, ESP32, PIC32 et modules actuateurs/senseurs
* Implémentation de la logique de communication: UART entre ESP32 et PIC32 et I2C principalement pour la communication avec les modules
* Documentation technique de la solution: implémentation, interfaces de communication, etc.

La partie de l'étudiant se limite à la partie PIC32 et modules.
Voici le découpage de la prise en charge du développement:
* Le mandataire prend en charge l'ESP32 et fournit un ESP32 programmé permettant de valider la communication UART depuis le PIC32
* L'étudiant prend en charge le device-controller et ses sous-composants

Architecture générale
-
Ces diagrammes d'architecture sont pour but de poser les bases en terme de bus de données et d'interactions intercomposants. L'étudiant est invité à compléter les spécifications durant la phase de pré-projet, avec le soutien régulier du mandataire.

Architecture générale du système (nous focalisons sur la partie *device-controller*): <br>
[![Architecture - general](https://user-images.githubusercontent.com/115681/94992442-597e3080-058a-11eb-8656-b27e843965b0.png)](https://user-images.githubusercontent.com/115681/94992442-597e3080-058a-11eb-8656-b27e843965b0.png)
---
Architecture logique pour le *device-controller*: <br>
[![Architecture - device-controller - logical](https://user-images.githubusercontent.com/115681/94992456-70248780-058a-11eb-9ce6-29de581782ca.png)](https://user-images.githubusercontent.com/115681/94992456-70248780-058a-11eb-9ce6-29de581782ca.png)

Architecture logique pour le *device-controller*: <br>
[![Architecture - device-controller - physical](https://user-images.githubusercontent.com/115681/94992462-7b77b300-058a-11eb-88f9-0906d9832c15.png)](https://user-images.githubusercontent.com/115681/94992462-7b77b300-058a-11eb-88f9-0906d9832c15.png)


Roadmap
-
Le projet s'articule en 2 étapes:

* **Pré-projet** (mi-novembre à mi-décembre 2019) <br>
  L'étudiant joue le rôle de conseiller pour la définition des points en suspens (connectique, dimensionnement, protocoles, configuration, etc.) pour la phase de pré-projet qui se déroule ainsi:
  * Revue des spécifications avec le mandataire
  * Discussion et élaboration de solution sur les points en suspens
  * Mise à jour des spécification selon les solutions choisies

* **Développement itératif** (janvier à juin 2021) <br>
  L'étudiant développe le produit à la manière MVP (Minimal Viable Product) où chaque itération donne lieu à un produit minimal testable.
  L'objectif des itérations est défini chemin faisant et en commun, d'une manière régulière (par exemple toutes les 2 semaines).
  Voici une proposition pour les premières itérations:

  1. Production de *device-pcb-bed* et *device-pcb-pic32* pour proof-of-concept de la connectique, alimentation et USB
  1. Communication UART test entre PIC32 et ESP32 selon le protocole spécifié (ESP32 programmé fourni par le mandataire)
  1. Production de *device-pcb-module* et *device-actor-switch* pour proof-of-concept de la connectique et interaction de base (avec PIC32)
  1. Communication bout-en-bout entre UART de ESP32 et *device-actor-switch* selon les specifications (ESP32 programmé fourni par le mandataire)

Specifications
=

Livrables
-

Composants du livrable:
* **device-controller**: représente la solution dans son ensemble, interagit avec le monde extérieur via le protocole Web-sockets
* **device-pcb-bed**: le PCB permettant de connecter le composants de la solution: ESP32, PIC32, alimentation et USB
* **device-pcb-pic32**: le PCB breakout board permettant de monter le PIC32 sur un header male (facilite le débug et le remplacement)
* **device-actor-***: un ensemble de modules de type actuateurs (relais, dimmers, etc.) se connectant au *device-pcb-bed*
* **device-sensor-***: un ensemble de modules de type senseurs (circuit ouvert/fermé, luminosité, etc.) se connectant au *device-pcb-bed*


Composant device-controller
-
todo


Composant device-pcb-bed
-
todo


Composant device-pcb-pic32
-
todo


Composant device-actor-*
-
Se compose de:
* PCB de design électotechnique avec header pour connection au *device-pcb-bed*
* composant actuateur spécifique et électonique associée
* Protocole de communication UART avec ESP32 et l'actuateur spécifique (capabilities, configuration, commande et interrogation)


Composant device-sensor-*
-
Se compose de:
* PCB de design electotechnique avec header pour connection au *device-pcb-bed*
* composant senseur spécifique et électonique associée
* Protocole de communication UART avec ESP32 le senseur spécifique (capabilities, configuration, commande et interrogation)