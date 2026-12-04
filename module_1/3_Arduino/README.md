# Semaine 3 - ÉLECTRONIQUE & INTERACTIVITÉ   

### Description de la séance

Nous avons changer de language de programmation pour le **_Circuit Playground Express avec Arduino_**. Avec MakeCode, nous écrivions en javascript, et pour les prochaines étapes dans arduino, il s'agot du language C++. Nous avons vu les bases du code, comme les **variables** (`int, float, bool`), les fonctions `loop()`, les bibliothèques, les commentaires et l’importance de respecter la syntaxe. Nous avons fait un retour sur comment utiliser les capteurs tactiles et les boutons pour détecter des actions, puis contrôler les lumières DEL et le son grâce à des conditions `if` et des boucles. L’objectif est de programmer un objet qui réagit à son environnement en transformant les données des capteurs en actions lumineuses ou sonores.

### Exercice

Pour ce projet, j'y suis aller plus simple. Je trouvais que les sons de la bibliothèque d'Adafruit étaient très rétro, ce qui m'a inspiré à faire une animation du même style qu'un jeu vintage; Pong d'Atari 1973. L'animation était très simpliste, mais le code était un peu plus complexe; Je devais faire une animation des pexels pour simuler la balle, et lorsqu'un bouton (A ou B) était pressé, il simulait le coup d'une raquette de ping pong, avec un effet sonore. 

<p align="center"> 
<img src="https://github.com/Jadoooooou/DSN230_Prototypage/blob/1996156eb925730bba25c6dc57b012bd966a2862/module_1/3_Arduino/01_image_pong.webp" width="60%">   
</p>

Pour y arriver, j'ai créer un tableau des positions que la balle devrait parcourir.

> int path [ ] = {7, 8, 9, 0, 1, 2};

Puis une fonction qui indiquait que lorsque le bon bouton était appuyé, la lecture du tableau s'inversait (et donc, la "balle" repartait vers l'autre "raquette"). Ce qui fût plus complexe fût d'élargir la fenêtre du pressement du bouton. La fonction toute seule autorisait un pressement en quelques millisecondes, à un moment très précis. J'ai donc créer un `bool` pour autorisé un peu plus de lousse.

> bool waitForButton(bool needLeft, int windowMs) {    
>   unsigned long start = millis();   
>   while (millis() - start < windowMs) {   
>     if (needLeft && CircuitPlayground.leftButton()) return true;   
>     if (!needLeft && CircuitPlayground.rightButton()) return true;   
>   }   
>   return false;   
> }

<p align="center"> 
<img src="https://github.com/Jadoooooou/DSN230_Prototypage/blob/977896e330453add0d175d11c6d39eb620aea4b2/module_1/3_Arduino/01_image_CPE.jpeg" width="60%">
</p>
