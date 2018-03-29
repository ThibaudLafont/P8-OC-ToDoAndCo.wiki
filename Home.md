#### Summary
This project use Symfony and this wiki will treat about the app structure and operations.
I will also detail how you can maintain the project and how you can properly evolve it.

### Project
#### Technos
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

#### Usefull links
- [Symfony Best Practices](https://symfony.com/doc/3.4/best_practices/index.html)
- [How configure Web Server](https://symfony.com/doc/current/setup/web_server_configuration.html)
- [Security Component - S. docs](https://symfony.com/doc/3.4/components/security.html)
- [Authentication - S. docs](https://symfony.com/doc/3.4/components/security/authentication.html)
- [Authorization - S. docs](https://symfony.com/doc/3.4/components/security/authorization.html)
- [Firewall - S. docs](https://symfony.com/doc/3.4/components/security/firewall.html)
- [Voters - S. docs](https://symfony.com/doc/3.4/security/voters.html)
- [Entity Provider - S. docs](https://symfony.com/doc/3.4/security/entity_provider.html)
- [Login Form - S. docs](https://symfony.com/doc/3.4/security/form_login_setup.html)
 
