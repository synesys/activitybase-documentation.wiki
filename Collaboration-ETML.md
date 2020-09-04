Description de projet
=

But
-
Créer une solution pour connecter différents modules d'actuateurs/senseurs à un microcontrolleur (PIC32 ou ESP32). A priori, les composants à développer sont:

* 1 PCB pour adapter la connectique de microcontrolleur (PIC32 et ESP32)
  * Présenter les interfaces (IO, UART, I2C, SPI, etc) sous forme de jumpers
  * Connectique pour l'alimentation (USB)

* 1 PCB par module d'actuateurs/senseurs (relayboard, photosenseurs, etc.)
  * Présenter l'interface sous forme de jumpers
  * Connectique pour le chaînage (pour les bus série et parallèle)
  * Connectique pour l'alimentation (quand nécessaire)

* Un ensemble de librairies (prototypes) pour l'interaction logicielle avec les modules d'actuateurs/senseurs,
  sous forme de 1 classe C++ par module
  * implémente la logique de
    * commande des modules d'actuateurs (p.ex. allumer ou éteindre un relais, ou alimenter un dimmer avec un PWM donné)
    * détection d'événements pour les modules de senseurs
  * le constructeur accepte en arguments:
    * le pinout du module (pins du microcontroller à utiliser)
    * les paramètres spécifiques au modules (p.ex. le seuil pour un capteur de lumière)

Modules
-
* Relayboard 8 canaux (solid state)
* 8 photosenseurs (à définir)

Requis et livrables
-
Voici les contraintes et requis pour la solution:

* Pouvoir connecter les différents modules (en chaînant les bus de données)
* L'alimentation doit pouvoir être centrale: un port USB sur le `microcontroller-adapter` fournit le courant pour tous les modules

Voici le livrable souhaité:
* Conception et validation de la solution matérielle: PCB, connectique (modularité, fiabilité, aisance d'utilisation)
* Choix et validation des composants (fiabilité, coût, réactivité)
* Production des PCB et schéma: adapteurs PIC32 et ESP32, et modules acteurs/senseurs
* Prototypage de code pour valider l'interaction avec chaque module

Implémentation matérielle
-
Selon les proposition du diplômant. Voici une idée de base:
![device-controller - brainstorm v0](https://user-images.githubusercontent.com/115681/91841670-0cd5cb80-ec53-11ea-90f1-4d37dedad0bd.png)

Implémentation logicielle
-
Voici une ébauche de l'interface à implémenter (OOP):

* class Module
  * Interface : interface  // maybe a helper class for i2c, spi, etc. interface setup
  * State : state  // state object structure depends on the type of module
  * set(state)
* class Sensor : Module
* class Actor : Module
* class Actor_Relayboard8 : Actor

* class State
  * to_json()
  * from_json()
* class State_Relayboard8 : State

* class Controller
  * int : scl  // controller i2c is always master, so no sck
  * int : sda  // i2c
  * int : sclk // spi
  * int : mosi // spi
  * int : miso // spi
  * int : ss   // spi
  * ...
  
* class Controller_Pic32 : Controller
* class Controller_Esp32 : Controller