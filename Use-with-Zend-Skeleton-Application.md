**_This example shows how to convert [Zend Skeleton Application](https://github.com/zendframework/ZendSkeletonApplication) to manage assets via AssetsBundle._**

***

### 1. Install skeleton application 

https://docs.zendframework.com/tutorials/getting-started/skeleton-application/

### 2. Update dependencies

```shell
composer update
```

### 3. Install _AssetsBundle_

Follow the [[installation instructions|Installation]]

### 4. Install needed assets filters dependencies 

The skeleton application uses css and js files so we have install [tedivm/jshrink](https://github.com/tedivm/jshrink) & [tubalmartin/cssmin](https://github.com/tubalmartin/cssmin) :

```shell
composer require tedivm/jshrink tubalmartin/cssmin
```

### 5. Create mandatory directories

```shell
mkdir -p data/AssetsBundle/processed public/cache
```

### 6. Edit the application module configuration file `module/Application/config/module.config.php`

Adding the configuration fragment below:

```php
return [
    //...
    'assets_bundle' => [
        'assets' => [
            'css' => [
                'css',
            ],
            'js' => [
                'js/jquery-3.1.0.min.js',
                'js/bootstrap.min.js',
            ],
            'media' => [
                'img',
                'fonts',
            ],
        ]
    ],
    //...
];
```

### 7. Edit layout file `module/Application/view/layout/layout.phtml`, removing prepend function for assets:

```php
// Remove these lines

->prependStylesheet($this->basePath() . '/css/bootstrap-responsive.min.css')
->prependStylesheet($this->basePath() . '/css/style.css')
->prependStylesheet($this->basePath() . '/css/bootstrap.min.css')

 ->prependFile($this->basePath() . '/js/bootstrap.min.js')
 ->prependFile($this->basePath() . '/js/jquery.min.js')
```
### 8. Save & Refresh.