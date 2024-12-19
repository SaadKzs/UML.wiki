# Diagrammes Uml 

## diagramme Animal


Les animaux sont soit des herbivores, soit des carnivores.
Chaque animal est composé d'une tête, d'un corps et de membres, et vit dans un habitat.

![Capture d'écran 2024-12-15 172604](https://github.com/user-attachments/assets/1a2c6666-0d18-4b02-b172-ba7e79efcb9d)

## diagramme classe

Une classe est définie par un professeur et un maximum de 30 élèves.

Chaque professeur et élève possède un dossier personnel.

![Capture d'écran 2024-12-15 191509](https://github.com/user-attachments/assets/f44cea8d-6cc8-4f24-aafb-f5f3f62fcffb)

## diagramme email

Un email contient un titre, un texte, un expéditeur, un destinataire, et peut inclure des fichiers joints.

![Capture d'écran 2024-12-15 173157](https://github.com/user-attachments/assets/db0954ca-67e9-464f-90dd-e3acd7fd4391)


## Diagrammes UML :

Des diagrammes UML ont été créés pour représenter chaque scénario, en intégrant les relations d’héritage, de composition et d’association avec les cardinalités et les conventions UML respectées.

## Implémentation Python :

Les diagrammes UML ont été traduits en Python à travers trois fichiers distincts :
animal.py : Implémente la structure des animaux avec des relations de composition (tête, corps, membres) et d’héritage (herbivore, carnivore).
classe.py : Modélise une classe avec son professeur, ses élèves et leurs dossiers respectifs.
email.py : Représente un email avec ses fichiers joints et ses fonctionnalités de gestion.

## Tests Réalisés :

Des tests ont été développés pour chaque fichier, validant les relations et comportements définis :
Création d’instances des classes principales.
Vérification des relations (composition, association, héritage).
Gestion de cas spécifiques, comme l’ajout ou le retrait d’éléments.

## Organisation des Fichiers :

Les fichiers Python sont organisés de manière cohérente, avec les classes principales (Animal, Classe, Email) clairement définies, suivies de leurs composants respectifs (Tête, Corps, FichierJoint, etc.).
Conclusion
Ce projet a permis de consolider la maîtrise des concepts de modélisation UML et leur mise en œuvre en Python. Les tests ont confirmé que les implémentations respectent fidèlement les diagrammes UML, assurant ainsi la robustesse et la cohérence du code.
