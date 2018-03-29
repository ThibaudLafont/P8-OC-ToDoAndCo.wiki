#### Summary
This project use Symfony and this wiki will treat about the app structure and operations.
I will also detail how you can maintain the project and how you can properly evolve it.

### Project
In any evolution you must follow the [Symfony Best Practices](https://symfony.com/doc/3.4/best_practices/index.html).

#### Technos
Project use following technologies : 
- Symfony 3.4 
    - Doctrine
    - Twig 
- PHPunit
- Composer
#### Structure
A first approach necessite to understand Symfony app structure. You can find main folders utility here, I will detail the content for some of them in related section, like `tests/Functionnal`.

    app/
      Resources/     # Twig templates
      config/        # YAML config files
    assets/          # Additional resources (UML, prework)
    bin/             # CLI scripts
    src/
      AppBundle/     # Source code 
    tests/           # App testing
      AppBundle/     # Unit tests
      Functionnal/   # Functionnal tests
    var/
    web/             # Web server root path
