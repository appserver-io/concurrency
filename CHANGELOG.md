# Version 0.4.0

## Bugfixes

* None

## Features

* Compatibility with PHP 8 (requires at least 8.2)
* Pass argument lists without their keys, that PHP 8 takes for named arguments
* Handle \Throwable instead of \Exception only
* Declare all properties
* Switch unit tests to PHPUnit 10.5

# Version 0.3.0

## Bugfixes

* None

## Features

* Add @Direct annotation that allows method invocation without locking/blocking functionality

# Version 0.2.2

## Bugfixes

* Minor bugfixes regarding circular references when using entities

## Features

* None

# Version 0.2.1

## Bugfixes

* None

## Features

* Added ExecutorServiceTestCase abstract
* Added Entity NamingDirectory
* Added Test for NamingDirectory

# Version 0.2.0

## Bugfixes

* None

## Features

* Added tests
* Separated core functionality from entity executor wrapper

# Version 0.1.4

## Bugfixes

* Fixed exception for `null` given as executing cmd.

## Features

* None

# Version 0.1.3

## Bugfixes

* None

## Features

* Added autoloading functionality

# Version 0.1.2

## Bugfixes

* fixed ref return cased seqfaults
* fixed closure handling

## Features

* None

# Version 0.1.1

## Bugfixes

* Refactored directory structure for PSR-4 autoloading

## Features

* None

# Version 0.1.0

## Bugfixes

* None

## Features

* Introducing package
