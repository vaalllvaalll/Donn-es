

###### **BIG DATA**

**Volume :** Traiter des ensembles de données extrêmement volumineux, souvent en pétaoctets ou exaoctets.

**Vélocité :** Gérer la génération et le traitement rapides des données en quasi temps réel.

**Variété :** Gérer divers types de données structurées, semi-structurées et non structurées

**Véracité :** Assurer la fiabilité des données et de leurs sources.

**Valeur :** Extraire des insights significatifs et de la valeur commerciale des données.





donnée=13.5

information = 13.5euros pour ce paquet de nouille

connaissance=capacité à savoir si 13.5euros c'est cher pour un paquet de nouille



Les données sont **persistantes** lorsqu’elles “survivent” au programme qui les a créées

SGF : Système de Gestion de Fichiers = rend les données plus persistantes

SGBD : Systèmes de Gestion de Bases de Données = + complexe et + riche que SGF



Le modèle relationnel représente les données sous forme de tables (relations) avec des lignes et des colonnes

Les concepts clés incluent les domaines, les relations et les schémas de relation

L’intégrité des données couvre l’intégrité d’entité, de domaine, référentielle et définie par l’utilisateur

Les contraintes d’intégrité aident à maintenir la cohérence et la qualité des données

Le modèle relationnel vise à résoudre des problèmes spécifiques de structuration des données mais présente des limitations pour certains types de données



structuration inadéquate des données = source de redondance + bcp d'opérations nécessaires pour jouer avec une info + représentation incorrecte des infos



clé candidate = attribut ou un ensemble minimal d'attributs qui identifie de manière unique chaque tuple dans une relation

clé primaire= clé candidate choisie comme identifiant de la relation est appelée clé primaire. Une clé primaire est unique et doit être renseignée (elle ne peut pas prendre la valeur `NULL`).

clé étrangère = attribut ou un ensemble d'attributs dans une table qui fait référence à la clé primaire d'une autre table. La clé primaire qu'elle référence peut être composée d'un ou plusieurs attributs. Il est important que le(s) domaine(s) des attributs de la clé étrangère correspondent au(x) domaine(s) des attributs de la clé primaire correspondante dans la table référencée. Cette relation établit un lien entre les données de deux tables, assurant l'intégrité référentielle.





redondance => incohérence lors de la mise à jour



