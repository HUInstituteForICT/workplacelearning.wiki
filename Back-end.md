## Back-end
The back-end of the WPL application is built upon Laravel. The current version can be seen in the `composer.json` file.

The application tries to adhere to nearly all Laravel practices, with several exceptions. These are listed below.


##### Facades
Even though Facades provide an easy way to use dependencies in classes, the prefered method of getting dependencies is through dependency injection (often in the constructor). Dependency injection makes testing easier and allows us to see quickly which dependencies are used in a class.

##### Single Action Controllers
Currently most of the application uses controllers like the Laravel documentation describes them. However, new controllers should be single action controllers. If a single resource requires multiple controller files they should be in grouped in a directory.
 Documentation on how to use them can be found [here](https://laravel.com/docs/6.x/controllers#single-action-controllers).


