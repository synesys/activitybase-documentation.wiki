Description de projet
=

Contexte
-
L'établissement [Crazy School](http://www.crazyschool.fr) en partenariat avec [Synesys](http://www.synesys.ch) souhaite modulariser la partie électronique de sa solution interactive IoT, utilisée dans ses multiples escape-rooms ludo-éducatifs.

But
-
Création d'une solution permettant d'interagir avec un ensemble de modules actuateurs et senseurs via l'interface UART d'un PIC32 (voir les [spécifications détaillées](#spécifications)).

La solution se compose des éléments suivants:
* **PCBs génériques pour la connectique entre les composants**: alimentation, connectique USB, ESP32, PIC32 et modules actuateurs/senseurs
* **PCB spécifique pour chaque module actuateur/senseur**: par exemple un module de 8 relais, un module de 8 capteurs de lumière, etc.
* **Implémentation de la logique sur PIC32**: de communication UART vers ESP32 et I2C pour la communication avec les modules actuateurs/senseurs
* **Documentation technique de la solution**: implémentation, interfaces de communication, etc.

La partie de l'étudiant se limite à la partie PIC32 et modules.
Voici le découpage de la prise en charge du développement:
* **Le mandataire prend en charge l'ESP32** et fournit un ESP32 programmé permettant de valider la communication UART depuis le PIC32
* **L'étudiant prend en charge le device-controller et ses sous-composants**: PIC32 et modules actuateurs/senseurs

Roadmap
-
Le projet s'articule en 2 étapes:

* **Pré-projet** (mi-novembre à mi-décembre 2019) <br>
  L'étudiant joue le rôle de conseiller pour la définition des points en suspens (connectique, dimensionnement, protocoles, configuration, etc.) pour la phase de pré-projet qui se déroule ainsi:
  * **Revue des spécifications** avec le mandataire
  * **Discussion et élaboration** de solution sur les points en suspens
  * **Mise à jour des spécification** selon les solutions choisies

* **Développement itératif** (janvier à juin 2021) <br>
  L'étudiant développe le produit à la manière MVP (Minimal Viable Product) où chaque itération donne lieu à un produit minimal testable.
  L'objectif des itérations est défini chemin faisant et en commun, d'une manière régulière (par exemple toutes les 2 semaines).
  Voici une proposition pour les principales itérations:

  1. **Production du composant *device-pcb-bed* et *device-pcb-pic32*** pour proof-of-concept de la connectique, alimentation et USB
  1. **Communication UART test entre PIC32 et ESP32** selon le protocole spécifié (ESP32 programmé fourni par le mandataire)
  1. **Production de du composant *device-actor-switch*** pour proof-of-concept de la connectique et interaction de base (avec PIC32)
  1. **Communication bout-en-bout entre UART de ESP32 et *device-actor-switch*** selon les specifications (ESP32 programmé fourni par le mandataire)
  1. **Ajustement de l'adressage des modules** par les clés `id` et `mid` contenues dans les messages échangés
  1. **Production du composant *device-sensor-switch*** avec implémentation des messages `event` et `query`
  1. **Ajout de la partie configuration** des modules par implémentation de la logique pour les messages `configure` et `capabilities`

Principes d'architecture
-
Ces diagrammes d'architecture ont pour but de poser les bases en termes de bus de données et d'interactions intercomposants. L'étudiant est invité à compléter les spécifications durant la phase de pré-projet, avec le soutien régulier du mandataire.

Notes:
* Nous focalisons sur la partie PIC32, ses modules actuateurs/senseurs et la communication UART (avec ESP32)
* Les composants nommés *device-** sont décrits en détail dans la section des [spécifications](#spécifications)
* Pour agrandir un diagramme: click de droite et "ouvrir dans un nouvel onglet"

**Principe d'architecture générale du système**: <br>
<img src="https://user-images.githubusercontent.com/115681/95015492-81829800-064d-11eb-8eb0-1098e48dab53.png" height="500" />

---

**Principe d'architecture logique pour le *device-controller***: <br>
<img src="https://user-images.githubusercontent.com/115681/95015698-a9263000-064e-11eb-9447-214f14fe5ca5.png" height="500" />

---

**Principe d'architecture physique pour le *device-controller***: <br>
<img src="https://user-images.githubusercontent.com/115681/95015696-a88d9980-064e-11eb-844f-726e8c06ee3b.png" height="500" />


Spécifications
=

Livrables
-

Composants du livrable:
* [documentation](#composant-documentation): la documentation et les sources des composants développés
* [device-controller](#composant-device-controller): représente la solution dans son ensemble, interagit avec le monde extérieur via le protocole Web-sockets
* [device-pcb-bed](#composant-device-pcb-bed): le PCB permettant de connecter le composants de la solution: ESP32, PIC32, alimentation et USB
* [device-pcb-pic32](#composant-device-pcb-pic32): le PCB breakout board permettant de monter le PIC32 sur un header male
* [device-actor-*](#composant-device-actor-): un ensemble de modules de type actuateurs (relais, dimmers, etc.) se connectant au *device-pcb-bed*
* [device-sensor-*](#composant-device-sensor-): un ensemble de modules de type senseurs (circuit ouvert/fermé, luminosité, etc.) se connectant au *device-pcb-bed*
* [device-pic32](#composant-device-pic32): le logiciel implémenté dans PIC32 permettant d'interagir avec l'UART et les modules

Composant documentation
-
Se compose de:
* **Documentation générale** du projet
* **Documentation synthétique** pour chaque module développé
* **Code source** implémenté dans les PIC32, self-documenté via les blocks de commentaires
* **Schémas des circuits** logiques et physiques (source et raster)
* **inventaire des composants**: bill of material

Ces éléments de documentation seront stockés dans un repository github, avec la structure de répertoires suivante ?
* device-controller/
  * documentation.md
  * device-pcb-bed/
    * documentation.md
    * raster.?
    * schema.?
  * device-pcb-pic32/
    * documentation.md
    * raster.?
    * schema.?
  * device-actor-*/
    * documentation.md
    * device-actor-switch
      * documentation.md
      * raster.?
      * schema.?
    * device-actor-dimmer
      * ...
    * ...
  * device-sensor-*/
    * documentation.md
    * device-sensor-switch
      * documentation.md
      * raster.?
      * schema.?
    * device-brightness-dimmer
      * ...
    * ...
  * device-pic32/
    * documentation.md
    * code source pour PIC32

**Note**: les fichiers `documentation.md` peuvent être synthétiques et minimalistes.


Composant device-controller
-
Composant abstrait représentant la solution dans son ensemble. Le terme `device-controller` est utilisé pour intégrer le composant dans solutions business et permet de s'y référer de manière abstraite (boite noire avec une spécification d'entrées/sorties) et de s'affranchir du détail.


Composant device-pcb-bed
-
Un PCB qui accueille tous les autres composants et présente l'interface pour l'alimentation, et les connections USB vers ESP32 et PIC32 pour la maintenance.

Facteur de forme:
- Indéfini (par principe: le plus compacte possible)

Connecteurs externes:
- USB pour l'alimentation générale (5VDC, ampérage arbitraire)
- USB pour la programmation du PIC32
- USB pour la programmation de ESP32
- Connecteurs pour les modules

Composant device-pcb-pic32
-
Un PCB breakout board pour PIC32 permettant de le connecter au *device-pcb-bed* via un header. Ceci facilite le debug et le remplacement du PIC32.

Composant device-actor-*
-
Se compose de:
* Composant actuateur spécifique et électronique associée
* Schémas et PCB avec header pour connection au *device-pcb-bed*
* 
* Sous-protocole de communication UART spécifique entre ESP32 et l'actuateur spécifique (clés `state` et `config`)

Exemples de modules actuateurs:
* [device-actor-switch](#device-actor-switch)
* [device-actor-dimmer](#device-actor-dimmer))

### device-actor-switch
Specifications:
* Fonction: activer et désactiver un ensemble de 8 relais, chaque relais peut être commandé individuellement
* Commutation: 220VAC 10A / 30VDC 10A (par exemple [SRD-03VDC-SL-C](https://datasheetspdf.com/datasheet/SRD-03VDC-SL-C.html))
* Connectique: idéalement, 1 cosses à visser avec 3 connecteur pour chaque relais 
* Protocole UART: [actor.switch](#actorswitch))

### device-actor-dimmer
* Fonction: activer ou non un relais
* Commutation: 220VAC 10A avec fréquence de découpage PWM variable  #FIXME
* Protocole UART: [actor.dimmer](#actordimmer))

Composant device-sensor-*
-
Se compose de:
* Schémas et PCB avec header pour connection au *device-pcb-bed*
* Composant senseur spécifique et électronique associée
* Sous-protocole de communication UART spécifique entre ESP32 et le senseur spécifique (clés `state` et `config`)

Exemples de modules senseurs:
* [device-sensor-switch](#device-sensor-switch)
* [device-sensor-brightness](#device-sensor-brightness)

### device-sensor-switch
* Fonction: détecter les flancs d'une signal continu allant de 0 à 3.3v (le signal étant commandé par un interrupteur poussoir ou à bascule) 
* Signal: possibilité d'avoir des GND distincts (c'est à dire une alimentation séparée et distante pour appliquer le signal à la borne)  #FIXME
* Protocole UART: [sensor.switch](#sensorswitch)

### device-sensor-brightness
* Fonction: détecter la luminosité appliquée sur un capteur, valeur d'étalonnage configurable par le [protocol UART](#protocole-uart)  #FIXME
* Composants: le capteur de luminosité est à choisir #FIXME 
* Protocole: [sensor.brightness](#sensorbrightness)

Composant device-pic32
-
Ce composant représente le logiciel exécuté par PIC32, qui commande les *device-actor-** (actuateurs) et *device-sensor-** (senseurs). Il implémente le [protocol UART](#protocole-uart) qui communique avec ESP32 (qui prend en charge la communication avec le monde extérieur via protocole Web-sockets sur WIFI).

### Protocole UART
Le protocole UART définit les messages échangés entre le PIC32 et l'ESP32. Il est implémenté dans le PIC32 par les soins de l'étudiant. La partie ESP32 est implémentée par le mandataire.

Les messages de ce protocole sont encodés en JSON (?) et sont de 4 types possibles:
[command](#message-command),
[event](#message-event),
[configure](#message-configure),
[query](#message-query)
et
[capabilities](#message-capabilities).

Les messages peuvent être envoyés soit par PIC32 (messages `event`) ou par ESP32 (messages `command`, `query`, `configure` et `capabilities`). Le PIC32 répond aux messages reçus de la part d'ESP32. En cas d'erreur de traitement d'un message par PIC32, la réponse a envoyer est définie dans la section [réponses en cas d'erreur](#réponses-en-cas-derreur).

L'expression générique d'un message est:
```
{
    "message": <type de message (string)>,
    "module": <type de module (string)>,
    "mid": <identifiant de module (entier non-signé)>,
    "id": <identifiant d'élément du module (entier non-signé)>,
    "state|config": <contenu défini par les sous-protocoles (format variable)>
}
```
* `message` contient le type de message
* `module` contient le module visé (inexistant dans les messages `configure`)
* `mid` contient identifiant de module (plusieurs modules peuvent être connectés à un PIC32)
* `id` contient l'identifiant d'élément d'un module (chaque module contient en général 8 élément, par exemple 8 relais pour le module `actor.switch`)
* `state` ou `config` contient les informations définies par les [sous-protocoles spécifiques aux modules](#sous-protocole-spécifique-aux-modules-actuateurssenseurs) (inexistant dans les messages `capabilities`)

#### Message `command`
Les message de type `command` permettent de modifier l'état des actuateurs.

Exemple de message reçu:
```
{
    "message": "command",
    "module": "actor.switch",
    "mid": 0,
    "id": 0,
    "state": true
}
```
Réponse:
```
{
    "message": "state",
    "module": "actor.switch",
    "mid": 0,
    "id": 0,
    "state": true

}
```

#### Message `event`
Les messages de type `event` sont envoyés lorsqu'un changement d'état est détecté sur un senseur.
Exemple de message reçu:
```
{
    "message": "event",
    "module": "sensor.switch",
    "mid": 0,
    "id": 0,
    "state": true
}
```

#### Message `query`
Les messages de type `query` permettent d'interroger l'état d'un senseur.

Exemple de message reçu:
```
{
    "message": "query",
    "module": "sensor.switch",
    "mid": 0,
    "id": 0
}
```
Réponse:
```
{
    "message": "state",
    "module": "sensor.switch",
    "mid": 0,
    "id": 0,
    "state": true
}
```

#### Message `capabilities`
Le message de type `capabilities` permet de renseigner sur les modules connectés (lorsque possible) et leur configuration.

Exemple de message reçu:
```
{
    "message": "capabilities"
}
```
Réponse:
```
{
    "message": "capabilities",
    "config": {
        "sensor.brightness": {
            0: {
                0: {
                    "threshold": 1000
                },
                1: {
                    "threshold": 1000
                }
            }
        },
        "sensor.switch": {
            0: {
                0: {
                    "debounce_time": 100
                },
                1: {
                    "debounce_time": 100
                }
            }
        },
        "actor.switch": {
            0: {
                0: {
                    "close_timeout": 60,
                    "open_timeout": 0
                },
                1: {
                    "close_timeout": 60,
                    "open_timeout": 0
                }
            }
        }
    }
}
```

#### Message `configure`
Les messages de type `configure` permettent de modifier la configuration d'un ou plusieurs actuateurs ou senseurs. Par exemple, modifier les seuils de détection des senseurs pour l'envoi des messages `event`.

Exemple de message reçu:
```
{
    "message": "configure",
    "module": "sensor.brightness",
    "mid": 0,
    "id": 0,
    "config": {
        "threshold": 1000,
    }
}
```
Réponse, contient la configuration complète de l'élément de module donné:
```
{
    "message": "configure",
    "module": "sensor.brightness",
    "mid": 0,
    "id": 0,
    "config": {
        "threshold": 1000,
        "debounce_time": 100
    }
}
```

#### Réponses en cas d'erreur
En cas d'erreur lors du traitement d'un message, la réponse contient la clé `error` contenant un message d'erreur.

Par exemple:
```
{
    "error": "Module identifier mid=12345 is unknown"
}
```

### Sous-protocole spécifique aux modules actuateurs/senseurs
Les sous-protocoles sont spécifiques à chaque module. Ils définissent le contenu des clés `state` et `config` définies dans les messages du [protocole de messages UART](#protocole-uart).

#### sensor.switch
##### State
Les valeurs d'état peuvent être:
* `true` (boolean): circuit fermé
* `false` (boolean): circuit ouvert

Exemple:
```
true
```

##### Config
* `debounce_time`: temps de détection de débounce (millisecondes)

Exemple:
```
{
    "debounce_time": 100
}
```

##### Event
Un message `event` est envoyé lorsqu'un flanc est détecté et maintenu pendant `debounce_time`. La clé `state` du message contient la valeur `true` pour un flanc montant et `false` pour un flanc descendant.

#### sensor.brightness
todo

#### actor.switch
todo

#### actor.dimmer
todo