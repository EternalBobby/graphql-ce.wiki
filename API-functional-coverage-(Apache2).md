**Pay attention:** 
- `xdebug` must be installed

1) Create some dir for reports (for example in `var` directory)
```
$ mkdir -p var/coverage/reports
```

2) Modify `/pub/index.php` (or `index.php` according to `apache` configuration) of a tested Magento instance
```php
<?php
/**
 * Public alias for the application entry point
 *
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */

use Magento\Framework\App\Bootstrap;
use Magento\Framework\App\Filesystem\DirectoryList;

try {
    require __DIR__ . '/app/bootstrap.php';
} catch (\Exception $e) {
    echo <<<HTML
<div style="font:12px/1.35em arial, helvetica, sans-serif;">
    <div style="margin:0 0 25px 0; border-bottom:1px solid #ccc;">
        <h3 style="margin:0;font-size:1.7em;font-weight:normal;text-transform:none;text-align:left;color:#2f2f2f;">
        Autoload error</h3>
    </div>
    <p>{$e->getMessage()}</p>
</div>
HTML;
    exit(1);
}

// Patch start
$coverage = new \SebastianBergmann\CodeCoverage\CodeCoverage;
$coverage->filter()->addDirectoryToWhitelist('../app/code/Magento/*GraphQl');
$id = md5(mt_rand());
$coverage->start($id);
// Patch end

$params = $_SERVER;
$params[Bootstrap::INIT_PARAM_FILESYSTEM_DIR_PATHS] = array_replace_recursive(
    $params[Bootstrap::INIT_PARAM_FILESYSTEM_DIR_PATHS] ?? [],
    [
        DirectoryList::PUB => [DirectoryList::URL_PATH => 'pub'],
        DirectoryList::MEDIA => [DirectoryList::URL_PATH => 'pub/media'],
        DirectoryList::STATIC_VIEW => [DirectoryList::URL_PATH => 'pub/static'],
        DirectoryList::UPLOAD => [DirectoryList::URL_PATH => 'pub/media/upload'],
    ]
);
$bootstrap = \Magento\Framework\App\Bootstrap::create(BP, $params);
/** @var \Magento\Framework\App\Http $app */
$app = $bootstrap->createApplication(\Magento\Framework\App\Http::class);
$bootstrap->run($app);

// Patch start
$coverage->stop();
$writer = new \SebastianBergmann\CodeCoverage\Report\PHP();
$writer->process($coverage, '../var/coverage/reports/' . $id . '.cov');
// Patch end
```

2) Run tests on a local machine.
Should be run only tests from `dev/tests/api-functional/testsuite/Magento/GraphQl/*`.(will run all GraphQL tests)
`/usr/bin/php /home/user/path/to/magento/vendor/phpunit/phpunit/phpunit --configuration /home/eternalbobby/sites/magento/graphql-ce/dev/tests/api-functional/phpunit_graphql.xml /home/user/path/to/magento/dev/tests/api-functional/testsuite/Magento/GraphQl/Cms`(will run only Cms module tests)
As result will be generated coverage reports in '../var/coverage/reports/*' for each request from tests.

3) Merge all of reports in one in HTML format.
```
$ cd var/coverage
$ mkdir html
$ wget https://phar.phpunit.de/phpcov.phar
$ php phpcov.phar merge ./reports --html=./html

4)Copy `file:///home/user/path/to/magento/var/coverage/html/index.html` and paste it in your browser to see code coverage 
```

