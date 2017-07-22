Coding Standards are an important factor for achieving a high code quality. A common visual style, naming conventions and other technical settings allow us to produce a homogenous code which is easy to read and maintain.

When contributing code to Manapay, you must follow our coding standards. To make a long story short, here is a golden rule: Imitate the existing code.

Remember that the main advantage of standards is that every piece of code looks and feels familiar.

We follow the standards defined in the [PSR-0](http://www.php-fig.org/psr/psr-0/), [PSR-1](http://www.php-fig.org/psr/psr-1/), [PSR-2](http://www.php-fig.org/psr/psr-2/) and [PSR-4](http://www.php-fig.org/psr/psr-4/) documents.
## Development Environment

###  Installing PhpStrom
* Installing PHP Cli:    
1. Press Ctrl + shift + a
2. Find "interpreter"
3. Edit "Cli Interpreter" to add new interpreter
4. Choose From Docker, Vagrant, Vm, Remote ...
5. Choose Vagrant in Remote Section
6. ScreenShot => https://mega.nz/#!IMtFVQQR!jPpDyvpNc4vxrs_Rk8LDl6BA7fxFc8iZVXY1OHWMbtk
***
* Copy Composer path in PhpStorm:
1. You should copy the result of this commands => "vagrant ssh , which composer" to PHP Interpreter

### Installing Tools

* Install Plugins: Open Setting in => File->setting Then, find Plugins and install the list in below:
1. ".env files support" => https://github.com/adelf/idea-php-dotenv-plugin/
2. "laravel plugin"     => https://github.com/Haehnchen/idea-php-laravel-plugin
3. "laravel insight"    => https://github.com/rentalhost/laravel-insight/releases
4. ".git ignore"        => https://github.com/hsz/idea-gitignore
5. "laravel strom"

## Coding Standards

### Structure
* Add a single space after each comma delimiter;

### Naming Conventions
* Use namespaces for all classes;

### Documentation
* The @package and @subpackage annotations are not used.
* Group annotations together so that annotations of the same type immediately follow each other, and annotations of a different type are separated by a single blank line;





