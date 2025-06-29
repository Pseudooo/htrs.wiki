# Command-Line Help for `htrs`

This document contains the help content for the `htrs` command-line program.

**Command Overview:**

* [`htrs`↴](#htrs)
* [`htrs service`↴](#htrs-service)
* [`htrs service add`↴](#htrs-service-add)
* [`htrs service remove`↴](#htrs-service-remove)
* [`htrs service list`↴](#htrs-service-list)
* [`htrs service config`↴](#htrs-service-config)
* [`htrs service config header`↴](#htrs-service-config-header)
* [`htrs service config header set`↴](#htrs-service-config-header-set)
* [`htrs service config header clear`↴](#htrs-service-config-header-clear)
* [`htrs service environment`↴](#htrs-service-environment)
* [`htrs service environment add`↴](#htrs-service-environment-add)
* [`htrs service environment list`↴](#htrs-service-environment-list)
* [`htrs service environment remove`↴](#htrs-service-environment-remove)
* [`htrs call`↴](#htrs-call)
* [`htrs config`↴](#htrs-config)
* [`htrs config header`↴](#htrs-config-header)
* [`htrs config header set`↴](#htrs-config-header-set)
* [`htrs config header clear`↴](#htrs-config-header-clear)

## `htrs`

**Usage:** `htrs <COMMAND>`

###### **Subcommands:**

* `service` — Service configuration commands
* `call` — Call a service
* `config` — Global configuration



## `htrs service`

Service configuration commands

**Usage:** `htrs service <COMMAND>`

###### **Subcommands:**

* `add` — Create a new service
* `remove` — Remove a service
* `list` — List all services
* `config` — Service configuration
* `environment` — Service environment configuration commands



## `htrs service add`

Create a new service

**Usage:** `htrs service add <name>`

###### **Arguments:**

* `<name>` — Unique name of service to create



## `htrs service remove`

Remove a service

**Usage:** `htrs service remove --name <name>`

**Command Alias:** `rm`

###### **Options:**

* `--name <name>` — Service name to remove



## `htrs service list`

List all services

**Usage:** `htrs service list`

**Command Alias:** `ls`



## `htrs service config`

Service configuration

**Usage:** `htrs service config <service name> <COMMAND>`

###### **Subcommands:**

* `header` — Configure headers

###### **Arguments:**

* `<service name>` — Service name to configure



## `htrs service config header`

Configure headers

**Usage:** `htrs service config header <COMMAND>`

###### **Subcommands:**

* `set` — Set a header value
* `clear` — Clear a header value



## `htrs service config header set`

Set a header value

**Usage:** `htrs service config header set <header> <header_value>`

###### **Arguments:**

* `<header>` — Header name
* `<header_value>` — Header value



## `htrs service config header clear`

Clear a header value

**Usage:** `htrs service config header clear <header>`

###### **Arguments:**

* `<header>` — Header name to clear



## `htrs service environment`

Service environment configuration commands

**Usage:** `htrs service environment <COMMAND>`

**Command Alias:** `env`

###### **Subcommands:**

* `add` — Add a new environment to a service
* `list` — List all environments for service
* `remove` — Remove an environment from the service



## `htrs service environment add`

Add a new environment to a service

**Usage:** `htrs service environment add [OPTIONS] <service name> <environment name> <host>`

###### **Arguments:**

* `<service name>` — Service to configure
* `<environment name>` — Unique environment name to create
* `<host>` — Hostname of the for service in new environment

###### **Options:**

* `-d`, `--default` — Is the default environment for service

  Default value: `false`



## `htrs service environment list`

List all environments for service

**Usage:** `htrs service environment list <SERVICE_NAME>`

**Command Alias:** `ls`

###### **Arguments:**

* `<SERVICE_NAME>`



## `htrs service environment remove`

Remove an environment from the service

**Usage:** `htrs service environment remove <SERVICE_NAME> <ENVIRONMENT_NAME>`

**Command Alias:** `rm`

###### **Arguments:**

* `<SERVICE_NAME>` — Service to remove environment from
* `<ENVIRONMENT_NAME>` — Environment to remove



## `htrs call`

Call a service

**Usage:** `htrs call [OPTIONS] <SERVICE>`

###### **Arguments:**

* `<SERVICE>`

###### **Options:**

* `-e`, `--environment <environment>` — Environment to call
* `-p`, `--path <path>` — Path to call for host
* `-q`, `--query <query>` — Query string key=value pair
* `--header <header>` — Header values as key=value pairs
* `--method <method>` — The HTTP Method to use when making call, i.e. GET or POST
* `--hide-url` — Hide the requested url
* `--hide-request-headers` — Hide the request headers
* `--hide-response-status` — Hide the response status code
* `--hide-response-headers` — Hide the response headers
* `--hide-response-body` — Hide the response body



## `htrs config`

Global configuration

**Usage:** `htrs config <COMMAND>`

###### **Subcommands:**

* `header` — Configure headers



## `htrs config header`

Configure headers

**Usage:** `htrs config header <COMMAND>`

###### **Subcommands:**

* `set` — Set a header value
* `clear` — Clear a header value



## `htrs config header set`

Set a header value

**Usage:** `htrs config header set <header> <header_value>`

###### **Arguments:**

* `<header>` — Header name
* `<header_value>` — Header value



## `htrs config header clear`

Clear a header value

**Usage:** `htrs config header clear <header>`

###### **Arguments:**

* `<header>` — Header name to clear



<hr/>

<small><i>
    This document was generated automatically by
    <a href="https://crates.io/crates/clap-markdown"><code>clap-markdown</code></a>.
</i></small>

