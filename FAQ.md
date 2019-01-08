# Filters

## How to disable media optimization

[[Disable filters for image|Configuration#how-to-disable-a-default-filter]]

## How to change Javascript minifier

[[Change Javascript minifier filter|Configuration#how-to-change-a-filter]]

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