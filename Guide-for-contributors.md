## Requirements

- **PHP 5.3+** All versions of PHP starting from 5.3 must be supported.That means you **should not** use features from PHP 5.4 or newer! (including traits, short array syntax, function array dereferencing, `$this` in closures, generators, `finally` and others...)
- Your code must be [appropriately documented](http://www.phpdoc.org/).

## Coding Conventions

We roughly follow the [Zend Framework's Coding Standards](http://framework.zend.com/wiki/display/ZFDEV2/Coding+Standards)
(ZF 2) and the coding standards used in Magento core.

If you want to contribute, please try to adhere to these conventions.

## Using the repository

We roughly follow [this branching model](http://nvie.com/posts/a-successful-git-branching-model/). 

The stable branch is called `master` and only contains one (merge) commit for each release, which is also tagged with the release version.

The `develop` branch is where the next version is being developed. If you want to contribute, your branch must originate from `develop`. After you accomplish your changes you should make a Pull Request to the same branch (`develop`). Your changes will be then reviewed and, in case of approvement, merged.

Once the new features and bugfixes get tested, `develop` gets merged into `master` and a new release is published.

### 3.x version

For FACT-Finder versions below 6.9 branch `3.x` should be used. There's no development branch for this version so all the changes should be done and then tested in the same branch. Please note, that we don't support 3.x version anymore with possible exception for a very major issue.