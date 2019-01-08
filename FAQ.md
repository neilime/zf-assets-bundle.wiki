# Filters

## How to disable media optimization

In the assets_bundle configuration, you can disabled filters for image :

```php
'filters' => [
    'png' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(),
    'jpg' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(), 'jpeg' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(),
    'gif' => new \Zend\Stdlib\ArrayUtils\MergeRemoveKey(),
],
```

## How to change Javascript minifier

In the assets_bundle configuration, you can define which js filter you want to use in configuration
```php
'filters' => [
    \AssetsBundle\AssetFile\AssetFile::ASSET_JS => 'JsMinAssetFileFilter',
],
```

# Common errors

## "/my/file/path.jpeg" has not been cached as file

Every media that are called into you stylesheets must be cached, you should define them the assets_bundle configuration :

```php
'assets' => [
    'media' => [
        '/my/file/path.jpeg',
    ],
],
```