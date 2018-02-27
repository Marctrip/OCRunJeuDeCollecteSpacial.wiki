Avant de commencer, je vous propose de regarder la figure suivante pour voir à quoi ressemblera le jeu.


***

Les huit touches fléchées du pavé numérique permettront de diriger le vaisseau. Et vous verrez que ce n'est pas un luxe : la partie se joue très vite et le déplacement en diagonale est un vrai plus.

Pour vous faire réfléchir un peu plus, je vous demande d'ajouter une musique de fond au jeu. Celle-ci devra démarrer dès l'ouverture de la page et boucler sans fin. Vous pouvez utiliser n'importe quelle musique aux formats MP3 et OGG. Pour ma part, j'ai utilisé la musique BabyPleaseDontGo.mp3, téléchargée gratuitement sur le site publicdomain4u.com.

Vous devriez être capables d'écrire tout le code sans aucun conseil de ma part. Je vais cependant vous fournir les fichiers dont vous aurez besoin et, au passage, vous donner deux ou trois conseils qui vous aideront à partir d'un bon pied.

Voici les ressources utilisées dans ce jeu :

***


Le tableau suivant donne les codes ASCII des touches du pavé numérique. Il vous sera utile lorsque vous écrirez la procédure événementielle keydown() :

Touche

Code ASCII

Droite

39

Gauche

37

Bas

40

Haut

38

Diagonale haut et gauche

36

Diagonale haut et droite

33

Diagonale bas et gauche

35

Diagonale bas et droite

34


***

Dans le chapitre précédent, vous avez appris à jouer un son lorsqu'une collision se produit. Pour jouer une musique de fond, vous utiliserez le même principe, mais ici vous activerez la musique dès l'ouverture de la page en affectant la valeur autoplay à l'attribut autoplay de la balise <audio>. De même, vous affecterez la valeur loop à l'attribut loop de la balise <audio> pour que la musique boucle sur elle-même :


<audio preload="auto" id="musiqueFond" autoplay="autoplay" loop="loop">
  <source src="BabyPleaseDontGo.mp3" type="audio/mp3">
  <source src="BabyPleaseDontGo.mp3" type="audio/ogg">
</audio>


Et maintenant, la balle est dans votre camp. À vos claviers, et amusez-vous bien !