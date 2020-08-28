# Schéma réseaux
## Image
![Schéma réseaux](https://user-images.githubusercontent.com/50208294/91544347-e137a600-e91f-11ea-9074-ee0e605da41f.png)
## Explications
La première chose qu’il est important de mettre en place est un pare-feu afin de limiter les attaques sur les services de WoodyToys ainsi que sur le réseau interne. Ce pare-feu comprend l’utilisation de Fail2ban.
Deuxièmement, l’infrastructure est divisée en deux afin de limiter les échanges entre l’extérieur et l’intérieur.
Dans le cadre du réseau interne, nous avons une adresse IP privée en 172.16.0.0/16. Cela permet de nombreuses connexions tant pour les ordinateurs fixes que mobiles. Chaque service dispose de son propre sous-réseaux en /24 permettant la connexion simultanée de 254 appareils. Cela laisse de la marge pour que l’entreprise puisse encore se développer. On y trouve aussi l’Intranet.
Dans la zone dématérialisée, on retrouve tous les services auxquels les travailleurs peuvent faire appel ainsi que le site vitrine, le site revendeur, l’Intranet et la base de données.


# Schéma prototype
## Image
![Schéma prototype](https://user-images.githubusercontent.com/50208294/91544345-e0067900-e91f-11ea-86e1-a4e77f26f3fe.png)
## Explications
N’ayant qu’un seul VPS de disponible, celui-ci fera tourner deux conteneurs. 
Le premier conteneur se chargera de la DMZ ainsi que de tous les services compris dans cette zone, à savoir l’hébergement des différents sites internet, le service de téléphonie par internet et les SOA. 
Le second conteneur contiendra les différentes machines du réseau interne de l’entreprise ainsi que l’ERP.
Cette séparation permettra de bien gérer les accès aux différents services.

