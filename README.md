# Recharge V2G et usure des batteries : animation

Page statique (GitHub Pages) qui rejoue des journées de test d'EV2Gym 2.0 : deux agents PPO avec l'usure des
batteries dans la récompense (PPO v3, qui peut revendre, et PPO G2V, sans revente), comparés à la charge au plus
vite avec couche de sécurité.

Les données sont dans `donnees/`, un fichier par scénario, écrites par `animation_rl.py` (dépôt EV2Gym) :

    python animation_rl.py -o ../site_v2g/donnees/projet.js

Sans graines en argument, le script choisit trois des 100 journées de test (graines 1000 à 1099) d'après
`results/eval_rl.csv` : une ordinaire, celle où PPO v3 laisse le plus d'énergie non livrée, celle où il revend
le plus. On peut aussi les donner : `python animation_rl.py 1000 1005`.

Ajouter un scénario : changer la configuration (par exemple `discharge_price_factor: 1.2`), puis écrire un
autre fichier (`-o ../site_v2g/donnees/revente12.js --nom "Revente ×1,2"`) et ajouter sa ligne
`<script src="donnees/revente12.js"></script>` dans `index.html`. Les agents doivent avoir été entraînés et
évalués dans cette configuration. 
