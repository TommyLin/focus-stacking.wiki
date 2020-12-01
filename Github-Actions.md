# Current github actions

## Current running github actions
1. [Quickstart for GitHub Actions](https://docs.github.com/en/free-pro-team@latest/actions/quickstart) using [github/super-linter](https://github.com/github/super-linter)

1. [cppcheck-action](https://github.com/marketplace/actions/cppcheck-action)

1. Ubuntu / Python test environment (Copy from [nsdhw_20au hw5.yml](https://github.com/yungyuc/nsdhw_20au/blob/master/.github/workflows/hw5.yml))

## How to setup "Ubuntu / Python test environment" on Github Actions
1. Copy following files from [nsdhw_20au](https://github.com/yungyuc/nsdhw_20au) to your github repository
 ```
   nsdhw_20au
   |-- contrib/install.sh
   \-- .github/workflows/hw5.yml
```
2. Edit following sections depand on your requirement:

   Edit _nsdhw_20au/.github/workflows/hw5.yml_. It is free to change file name(_hw5.yml_)

* Change branches to fit your repository branches
> ```
> on:
>   push:
>     branches:
>       - '**hw5**' ==> develop
>   pull_request:
>     branches:
>       - hw5 ==> mater
> ```

* Add new ubuntu packages to install in this section:
> ```
>     - name: dependency (ubuntu)
>       if: matrix.os != 'macos-latest'
>       run: |
>            ......
>            sudo apt-get -qy install package-name
> ```

* Add new python modules to install in this section:
> ```
>     - name: dependency (conda+pip+custom)
>       run: |
>            ......
>            pip install python-module
> ```

* Add your customized command here
> ```
>     - name: grade
>       run: |
>         ......
>         make test
> ```