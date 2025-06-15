# ARCHLINUX - Installation

---

Installation de base en UEFI de la distribution avec Achinstall.

## 1. Téléchargement de l'image Disque :

- Téléchagement du fichier **iso**  et du fichier **sig** depuis [Arch Linux - Downloads](https://archlinux.org/download/)

- Vérification de la signature depuis un système Archlinux installé :

```bash
pacman-key -v archlinux-version-x86_64.iso.sig
```

## 2. Créer un média bootable USB :

- Pour ma part j'utilise **VENTOY**, d'autre methodes existent que vous pouvez retrouver sur le quide officiel =>  [USB flash installation medium - ArchWiki](https://wiki.archlinux.org/title/USB_flash_installation_medium)

- Pour VENTOY, vous puvez le retrouver [ici.](https://www.ventoy.net/en/index.html), et copié l'image **iso de Archlinux** sur la clé Ventoy.

## 3. Démarrage de l'environement d'installation :

### 3.1 Cliquez sur l'entrée suivante :

![](assets/c9b210fa23807f0daf301abe4505e7736abc16aa.png)

### 3.2 Une fois le système démarré vous arrivez sur le tty :

![](assets/fcfc63ee24128c5293eeddf758413ef1c75805a8.png)

### 3.3 Disposition du clavier :

Par défault la disposition du clavier est en **US**, si besoin veuillez  saisir cette commande avec la langue souhaité :

Pour voir les dispositions disponibles => `localectl list-keymaps`

```bash
# Remplacer fr par la disposition souhaitée
loadkeys fr
```

Une fois la disposition du clavier, nous pouvons vérifier la connexion au réseau.

### 3.4 Connexion réseau :

Pour vérifier les connexions présentes :

```bash
ip a
```

Exemple de retour qui montre une connxion active sur **enp1s0** :

<img title="" src="assets/cb1351884b44f75661a7b65095ad33ed2cc2b820.png" alt="" width="891" data-align="inline">

Pour vérifier si la communciation est établie :

```bash
ping -c 3 archlinux.org
```

Si la commande répond `3 packets transmitted, 3 received, 0% packet loos...` , on peut passer à la suite.

> ### Facultatif :
> 
> Pour plus de confort, on peux se connecter en ssh depuis une autre machine pour traiter l'instaaltion avec plus de confort (copier / coller, terminal, etc...)
> 
> :warning: <u>Pour ceci il faut impérativement définir un mot de passe depuis l'hôte avec la commande :</u>`passwd`
> 
> Puis ensuite :
> 
> ```bash
> ssh root@192.168.0.142
> ```

### 3.5 Installation minimale avec Archinstall:

Nous allons utliser la commande archinstall qui facilite la configuration de l'installation :

```bash
archinstall
```

On arrive sur cette interface :

![](assets/7a4ce2c95cf87f45e8d157f16a6770325619f7e3.png)

#### 1. Configuration des locales, mirroirs et dépots :

Après avoir sélectionner la langue d'instaaltion et les locales selon vos préférences, on sélectionne les mirroirs des dépots puis nous pasons à la configuration du disque :

Exemple des locales :

![](assets/2e10a2b97caefc625bab5efbacb9a3b5e332102a.png)

Exemple des mirroirs et dépots additionnels :

![](assets/5a08b3ceb7c673444acd2ef5852ec44024d08151.png)

#### 2 . Configuration du disque :

Le partitionnement peux se faire de plusieurs manières,

<img title="" src="assets/ed8d4cf9cd91a02059c5226f0899f49ab74ac022.png" alt="" width="810">

##### A. Utiliser une disposition de partition optimale par défaut :

Le partitionnement par défaut vous offre une aprtion boot où sera chargée le bootloader ainsi qu'une parttition système unique qui contiendra toute la distribution.

Exemple de partitionnement par défaut en **ext4** :

![](assets/8fc2dafdb37f826148fee7409cc4e417483f86a4.png)

> :warning: Pas de partition **Home** séparée
> 
> Cela peut être un inconvénient si vous souhaiter sécurisé vos donnéès utlisateurs en cas de crash du système.

##### B. Partitionnement Manuel :

Le partitionnement manuel offre plus de choix mais require des connaissances.

Exemple de partitionnement en **ext4** avec une partition **home** séparée :

![](assets/93d29a4882ae1d22a98a8144e486d42c8f024285.png)

##### C. Le chiffrement :

Vous avez la possiblité d'activé le chiffrement sur le disque, ce qui permet de sécurisé les données. Idéal si vous utilisez votre système sur un laptop en nomad. (En cas de vol le système sera inutilisable)

![](assets/aebb5ec6cd3d79201b6f0f2384e9e0b2c918bb0e.png)

- Définissez un mot de passe de chiffrement

- Sélectionnez les partitions à chiffrer

- Gérez la hyérarchie du stockage

#### 3. Le swap :

Le swap sur zram est activée par défaut. Sur les machines modernes, la partition swap (fichier d'échange) n'est plus obligatoire.

Si vous voulez une partition swap il faut revenir sur le partitiionnement du disque et ajouter une partition de type swap puis désactiver zram.

![](assets/5cb8bae794712743ea5febbe4abf116fce2960b5.png)

#### 4. Chargeur de démarrage (bootloader) :

Par défaut, **Systemd-boot** est le bootloader mais il est possible de le remplacer. Mon chois est d'utiliser **Grub**.

<img title="" src="assets/1915401698fac62beec48763c257fdfab304b37c.png" alt="" width="816">

#### 5. Nom d'hôte :

Configuration du nom de la machine.

![](assets/c3fe94747a58fb717c64a98eff5ea8e3f9ceb3fe.png)

#### 6. Mot de passe root :

La définition d'un **mot de passe root**est nécéssaire à la sécurité du système. Pour plus de sécurité, il est préférable de définir un mot de passe différent de celui de l'utlisateur. Cela permettra de différencier les intéractions sur le sytème root et d'avoir une meilleure sécurité du sytème.

![](assets/9421316cb0dbe12a6118a6aafc2e5837f4ce6dcf.png)

#### 7. Compte utilisateur :

Ici vous pouvez définir des comptes utlsiateurs suplémentaires. Je vous conseille d'avoir à minima un compte utlsiateur avec les droits **sudo** pour pouvoir intéragir sur le système **root**.

![](assets/06879b6fab5cac05ebf9b2afa937c3a7c7b1bfaf.png)

#### 8. Profil et Audio :

Ici nous n'allons pas aborder les différents profils car nous allons seulement installer le minimum requis.

Donc nous sélectionnons **Minimal**.

![](assets/8eaaa0354a96468be2cd2957b9d8f820e9043958.png)

Si vous souhaitez aller plus loin et installer un environment **desktop**, voici la liste disponible (Cela installera les paquets requis minimum pour l'utilisation) :

<img title="" src="assets/af2e7dd75f58e89d3f8aa7f7667644733114b7a7.png" alt="" data-align="inline">

Pour l'audio, si vous avez sélectionner un environment de bureau, je vous conseille de sélectionner **Pipewire**.

#### 9. Noyaux

Le noyaux par défaut est **linux**, si vous souhaitez plus de stabilité vous pouvez choisir le noyaux **linux-lts** ou **linux-zen**.

Pour voir les différentes version de kernel => https://www.kernel.org/ & [Kernel - ArchWiki](https://wiki.archlinux.org/title/Kernel)

![](assets/b0c9e99714864629694fe68d7a3789fa735e538c.png)

Restons sur le choix par défaut.

#### 10. Choix du réseau :

Je vous conseille d'utiliser **NetworkManager** qui permettra de garder la connexion au redémarrage lors du redémarrage du système.

![](assets/a5d810a2e14a82befca360c8353a47b65adc733f.png)

#### 11. Paquets supplémentaires :

Ici vous pouvez ajouter des paquets supplémentaires avant le premier démarrage du système.

![](assets/96345561cae39ea627b189bd43925c499e57be7e.png)

Ici je fais le choix d'installer git et vim qui me servirons plus tard.

#### 12. Fuseau horaire et NTP :

Ici vous configurer le fuseau horaire selon votre zone géographique.

![](assets/578578e9864f673898d19180df57ffe1bd404ef0.png)

Et le NTP activé :

![](assets/f0483e48ad7277b6c81bed601b7b52e0c1f81c6d.png)

---

La configuration de l'installation est terminée, nous pouvons installer le système encliquant sur le bouton **Installer** et on clique sur **Oui** pour continuer.

![](assets/557dfa44769de493c757cced2150303559759b35.png)

Si l'installation est réussie, vous devriez avoir ceci :

<img title="" src="assets/e7611c57f89ef80154bc07b1485b0ea7fd919ac8.png" alt="" width="674">

On, reboot et près avoir passé le bootloader, on arrive sur le système fraichement installé.

![](assets/aaee2e06f7e888cf84ec078f0bed0826a6ec7ad7.png)
