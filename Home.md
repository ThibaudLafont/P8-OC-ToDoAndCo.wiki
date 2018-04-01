Bienvenue sur le wiki de ToDo And Co. Nous aborderons plusieurs points : l'installation du projet, les tests unitaires et fonctionnels ainsi que le système d'authentification.

### Général
Le projet utilise le Symfony dans sa version 3.4.     
Si vous débutez sur ce Framework je vous laisse un ensemble de liens intéressants vers la documentation officielle : 
- [Documentation Symfony 3.4](https://symfony.com/doc/3.4/index.html)
- [Symfony Best Practices](https://symfony.com/doc/3.4/best_practices/index.html)
- [Symfony et Fondamentaux HTTP](https://symfony.com/doc/3.4/introduction/http_fundamentals.html)

### Structure générale du dépôt
Nous reviendrons plus en détail sur la composition certains des dossiers, mais vous pouvez trouver ici l'utilité des différents dossiers de ce dépôt.

    app/
      Resources/     # Twig templates
      config/        # YAML config files
    assets/          # Additional resources 
      UML/           # UML diagrams
    bin/             # CLI scripts
    src/
      AppBundle/     # Source code 
    tests/           # App testing
      AppBundle/     # Unit tests
      Functionnal/   # Functionnal tests
    var/             # Cache & Session
    vendor/          # Dependencies
    web/             # Web server root path

### Diagrammes
Les diagrammes UML seront présentés tout au long de se wiki. Vous pouvez tous les retrouver dans le dossier `assets/UML/`.      
Voici le diagramme de classe de l'application : 
![Diagramme de classe ToDo and Co](https://raw.githubusercontent.com/ThibaudLafont/P8-OC-ToDoAndCo/master/assets/UML/src_class_diagram.jpg)