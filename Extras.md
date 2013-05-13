The following projects are still works in progress and require checking out the repository,
using ruby 1.9.3, and running `bundle install`.

### Zendesk API Test Server

Included in this repository is the code for the [Zendesk API Tester](https://zendesk-api.herokuapp.com/) website.

```sh
bin/zendesk server --help
```

Additional Dependencies:

* sinatra
* sinatra-contrib
* haml
* compass
* coderay
* coderay_bash
* redcarpet
* mongoid (and a working MongoDB instance)

### Zendesk Console

WIP

```sh
bin/zendesk console --help
```

Additional Dependencies:

* ripl
