# Plugin Marin Data - Infos marines

Horaires et hauteurs des marées (PM/BM), coefficients, tendance (montante, descendante, étales), météo marine (houle, vagues, état de la mer) et température de l'eau en option.

La tuile est découpée en plusieurs zones:
- Affichage en temps réel (actualisé toutes les minutes) de la tendance de la marée, avec le temps restant avant la prochaine marée
- Affichage de l'horaire des prochaines pleine mer et basse mer
- Possibilité de visualiser les horaires de marée de la journée et du lendemain
- Affichage de la température de surface, ainsi que d'autres informations marines

Mode Dark

<img width="280" height="320" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Template_dark.png" />  <img width="280" height="320" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Template_open_dark.png" />

Mode Light

<img width="280" height="320" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Template_light.png" />  <img width="280" height="320" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Template_light_open.png" />


## Structure

Plugin Jeedom V4 avec architecture PHP minimaliste et démon Node.js.
- `plugin_info/` : Métadonnées (`info.json`), configuration globale et installation.
- `core/` : Classe PHP principale (`marindata.class.php`), endpoint AJAX et callback HTTP (`jeemarindata.php`).
- `desktop/` : Interface utilisateur (pages PHP et scripts jQuery).
- `resources/` : Script d'installation des dépendances (`install.sh`) et démon Node.js (`marindatad/marindatad.js`).

## Configuration

Générer une clé sur le site https://api-maree.fr/. La renseigner ici:

<img width="966" height="300" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Configuration.png" />

Ne pas modifier le port interne du démon, sauf s'il est déjà utilisé par une autre application.

## Equipement

Créer ensuite un ou plusieurs équipements selon les ports qui vous intéressent:

<img width="966" height="340" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Equipement.png" />

Si les coordonnées GPS sont disponibles pour le port sélectionné, le plugin appelle Open-Meteo Marine pour récupérer la température de surface et d'autres informations marines lorsque l'option est activée sur l'équipement. 

Le plugin fournit une tuile (template) optionnelle.

<img width="966" height="340" alt="image" src="https://philippemperso.github.io/marindata-docs/images/Equipement_temperature.png" />
