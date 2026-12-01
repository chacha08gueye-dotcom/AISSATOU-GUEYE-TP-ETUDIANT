Réponses aux questions — TP JDBC IsepCash
Les messages d'erreur exacts peuvent varier selon la version de MySQL et la configuration de la machine.

Partie 1 — Maven
1. groupId identifie l'organisation ou le groupe du projet. artifactId est le nom du projet. version indique sa version. Ensemble, ils identifient l'artefact Maven.

2. Sous Linux, le fichier se trouve généralement dans ~/.m2/repository/com/mysql/mysql-connector-j/9.1.0/mysql-connector-j-9.1.0.jar.

3. dependency:tree peut montrer des dépendances transitives : ce sont les bibliothèques dont Connector/J a besoin et que Maven télécharge automatiquement.

4. target contient les fichiers générés par Maven : classes compilées et résultats de construction. On ne le pousse pas car il peut être régénéré. .gitignore contient target/.