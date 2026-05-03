🎒 Le problème du Sac à Dos - et si on testait TOUT ?

Tu pars en voyage. Ton sac supporte 10 kg.
Devant toi : 10 objets. 24 kg au total.
Tu ne peux pas tout prendre.

Objectif : trouver la combinaison de valeur maximale
sans dépasser 10 kg parmi 10 objets (24 kg au total).

🖥️ Ordinateur : 4 kg - valeur 10
📷 Appareil photo : 3 kg - valeur 8
💻 Tablette : 2 kg - valeur 6
🎧 Casque audio  : 2 kg - valeur 5
🚁 Drone : 5 kg - valeur 12
🧥 Veste : 3 kg - valeur 6
💧 Bouteille : 2 kg - valeur 3
📖 Livre : 1 kg - valeur 3
🔌 Chargeur : 1 kg - valeur 2
🧰 Trousse : 1 kg - valeur 2

Que mets-tu dans le sac ?
Moi j'ai laissé l'algorithme décider.

Stratégie : la force brute.
On teste TOUTES les combinaisons possibles.
Sans exception. Sans raccourci.

🔢 Combien de combinaisons ?
2^10 = 1 024 combinaisons testées.
Chacune évaluée : poids total, valeur totale, valide ou trop lourd.

🏆 La solution optimale trouvée :
Drone + Ordinateur + Tablette = 11 kg... trop lourd ?
Drone + Appareil photo + Tablette + Livre = 10 kg — valeur 29 ✅

⚙️ Ce que le programme fait concrètement :
✅ Représente chaque combinaison par un masque binaire
✅ Chaque bit = un objet inclus ou non
✅ Teste les 1 024 masques un par un
✅ Garde le meilleur poids ≤ capacité
✅ Dessine le sac avec les objets retenus

📊 La limite de la force brute :
10 objets : 1 024 combinaisons ✅
20 objets : 1 048 576 combinaisons 😐
30 objets : 1 milliard 😰
50 objets : 1 000 mrd de mrd 💀

Parfaite pour comprendre le problème.
Impossible à grande échelle.
C'est pour ça qu'on invente des algorithmes plus malins.

<img width="1908" height="882" alt="screenshot" src="https://github.com/user-attachments/assets/a6816d2c-73a3-4994-94c4-4a6b5c85df54" />

#EduCode #Algorithmique #Programmation #SacADos #Knapsack #NSI #Pédagogie #Éducation
