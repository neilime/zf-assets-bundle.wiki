# Main Setup

## With composer

```shel
$ composer require neilime/zf-assets-bundle
```

## Post installation

1. Enabling it in your `application.config.php` file.

    ```php
    <?php
    return array(
        'modules' => array(
            // ...
            'AssetsBundle',
            // ...
        ),
        // ...
    );
    ```
You should note that as the ordering of modules matters, you should declare the 'AssetsBundle' module before your application modules to ensure the default settings don't take priority.

2. Insert css & js files into your layout page

    Into the `<head>` part :
    ```php
    echo $this->headScript();
    ```


    At the bottom of the `<body>` part :
    ```php
    echo $this->inlineScript();
    ```