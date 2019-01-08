The default configuration is setup to work with [[Zend Skeleton Application|Use-with-Zend-Skeleton-Application]]

### 1. _AssetsBundle_

 * _bool_ __`production`__: Define the application environment (development => false). Default `true`.
 * _mixed_ __`lastModifiedTime`__: (optionnal) Allows you to define an arbitrary asset's last modified time in production.  Default `null` : last modified time is calculated for each asset.
 * _string_ __`cachePath`__ : cache directory absolute path, you can use the `@zfRootPath` constant corresponding to current working directory. Default `@zfRootPath/public/cache`.
 * _string_ __`assetsPath`__ : (optionnal) assets directory absolute path, allows you to define relative path for assets config. You can use the constant `@zfRootPath` corresponding to current working directory. Default `@zfRootPath/public`.
 * _string_ __`tmpDirPath`__ : (optionnal) tmp directory absolute path, allows you to define relative path for assets config. You can use the constant `@zfRootPath` corresponding to current working directory. Default `sys_get_temp_dir()`.
 * _string_ __`processedDirPath`__ : (optionnal) processed files directory absolute path, allows you to define relative path for assets config. You can use the constant `@zfRootPath` corresponding to current working directory. Default `@zfRootPath/data/AssetsBundle/processed`.
 * _string_ __`baseUrl`__ : (optionnal) Base URL of the application. If `null`, the base url is guessed. Default `null`.
 * _string_ __`cacheUrl`__ : cache directory base url, you can use the constant `@zfBaseUrl` corresponding to application base url . Default `@zfBaseUrl/assets/cache/`.
 * _array_ __`mediaExt`__ : Put here all medias extensions to be cached. Default `array('jpeg', 'jpg', 'png', 'gif', 'cur', 'ttf', 'eot', 'svg', 'woff', 'otf', 'woff2',)`.
 * _bool_ __`recursiveSearch`__: If you define a folder as required asset, it will search for matching assets in that folder and its subfolders. Default `false`.
 * _int_ __`filesPermissions`__ : Permissions for created files. Default `0664`
 * _int_ __`directoriesPermissions`__ : Permissions for created directories `0775`
 * _array_ __`filters`__ : configure asset file [filter by extensions](#filters)

### 2. Assets

You can define assets for modules / controllers / action

Exemple :

 ```php
return [
    // ...
    'assets_bundle' => [
        // ...
        'assets' => [
            // Common assets included in every pages
            'css' => [], // Declare css files to include
            'js' => [], // Declare js files to include
            'less' => [], // Declare less files to include
            'scss' => [], // Declare scss files to include
            'media' => [], // Declare images to manage

            // Modules dedicated assets
            'Test' =>  => [ // "Test" is the name of the module

                'css' => [],
                'js' => [],
                'less' => [],
                'scss' => [],
                'media' => [],

                // Controller dedicated assets
                'Test\Controller\Name' => [
                    'css' => [],
                    'js' => [],
                    'less' => [],
                    'scss' => [],
                    'media' => [],

                    // Action specific assets
                    'ActionName'=> [
                        'css' => [],
                        'js' => [],
                        'less' => [],
                        'scss' => [],
                        'media' => [],
                    ],
                ],
            ],
        ],
    ],
];
```

- For each asset, you can declare files or directories. All these elements are related to the asset path by default,
but you can specify an absolute path or use the constants "@zfAssetsPath" and "@zfRootPath".

If you declare a directory, all files matching the asset type (css, less, js, media) will be included.

- You can use `.php` file as asset, it will be interpret.

- You can use url for asset file, it will be downloaded:

```php
return [
    // ...
    'assets_bundle' => [
        // ...
        'assets' => [
            'js' => [
                'https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/js/bootstrap.min.js',
            ],
            // ...
        ],
        // ...
    ],
    //...
];
```

This example includes `Boostrap` javascript from _Bootstrap CDN_

- You can define an inclusion order like this :

```php
return [
    // ...
    'assets_bundle' => [
        // ...
        'assets' => [
            'js' => [
                'js/firstFile.js',
                'js',
            ],
            // ...
        ],
    ],
    // ...
);
```

This example includes the file "firstFile.js" first, and all other javascript files in the folder "js"

### Filters

A filter is a service that parse an asset file content, each supported extensions (`css`, `js`, `less`, `scss`, `png`, `jpg`, `jpeg`, `gif`) has a default dedicated filter.

   * _scss_: ScssAssetFileFilter
   * _less_: LessphpAssetFileFilter
   * _css_: CssAssetFileFilter
   * _js_: JShrinkAssetFileFilter
   * _png_: PngAssetFileFilter
   * _jpg_: JpegAssetFileFilter
   * _jpeg_: JpegAssetFileFilter
   * _gif_: GifAssetFileFilter

#### Available filters

* __`ScssAssetFileFilter`__: SCSS compiler, it uses [leafo/scssphp](https://github.com/leafo/scssphp)
* __`LesscAssetFileFilter`__: Lessphp compiler, it uses [neilime/lessphp](https://github.com/neilime/lessphp) (compliant fork of [leafo/lessphp](https://github.com/leafo/lessphp))
* __`LessphpAssetFileFilter`__: Less parser, it uses [oyejorge/less.php](https://github.com/oyejorge/less.php) 
* __`CssAssetFileFilter`__: Css compressor, it uses [tubalmartin/cssmin](https://github.com/tubalmartin/cssmin) (PHP port of the YUI CSS compressor)
* __`JsMinAssetFileFilter`__: Javascript Minifier, it uses [mrclay/jsmin-php](https://github.com/mrclay/jsmin-php) (Port of Douglas Crockford's jsmin.c)
* __`JShrinkAssetFileFilter`__: Javascript Minifier, it uses [tedivm/jshrink](https://github.com/tedivm/jshrink)
* __`PngAssetFileFilter`__: Png optimizer, it uses [gd2](http://php.net/manual/en/book.image.php)
* __`JpegAssetFileFilter`__: Jpeg optimizer, it uses [gd2](http://php.net/manual/en/book.image.php)
* __`GifAssetFileFilter`__: Gif optimizer, it uses [gd2](http://php.net/manual/en/book.image.php)

### How to change a filter

In the assets_bundle configuration, you can define which filter you want to use. \
Example, change the Javascript minifier filter:

```php
'filters' => [
    \AssetsBundle\AssetFile\AssetFile::ASSET_JS => 'JsMinAssetFileFilter',
],
```

### How to disable a default filter

In the assets_bundle configuration, you can disable default filters. \
Example, disable filters for image:

```php
'filters' => [
    'png' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(),
    'jpg' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(), 
    'jpeg' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(),
    'gif' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(),
],
```



