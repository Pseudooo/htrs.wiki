# Command-Line Help for `htrs`

This document contains the help content for the `htrs` command-line program.

**Command Overview:**

* [`htrs`↴](#htrs)
* [`htrs service`↴](#htrs-service)
* [`htrs service add`↴](#htrs-service-add)
* [`htrs service remove`↴](#htrs-service-remove)
* [`htrs service list`↴](#htrs-service-list)
* [`htrs service environment`↴](#htrs-service-environment)
* [`htrs service environment add`↴](#htrs-service-environment-add)
* [`htrs service environment list`↴](#htrs-service-environment-list)
* [`htrs service environment remove`↴](#htrs-service-environment-remove)
* [`htrs call`↴](#htrs-call)
* [`htrs generate-markdown`↴](#htrs-generate-markdown)

## `htrs`

**Usage:** `htrs <COMMAND>`

###### **Subcommands:**

* `service` — Service configuration commands
* `call` — Call a service
* `generate-markdown` — 



## `htrs service`

Service configuration commands

**Usage:** `htrs service <COMMAND>`

###### **Subcommands:**

* `add` — Create a new service
* `remove` — Remove a service
* `list` — List all services
* `environment` — Service environment configuration commands



## `htrs service add`

Create a new service

**Usage:** `htrs service add --name <name>`

###### **Options:**

* `--name <name>` — Unique name of service to create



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



## `htrs service environment`

Service environment configuration commands

**Usage:** `htrs service environment <COMMAND>`

**Command Alias:** `env`

###### **Subcommands:**

* `add` — Add a new environment to a service
* `list` — List all environments for service
* `remove` — Remove a given environment from the service



## `htrs service environment add`

Add a new environment to a service

**Usage:** `htrs service environment add [OPTIONS] --service-name <service name> --name <environment name> --host <host>`

###### **Options:**

* `--service-name <service name>` — Service name to configure
* `--name <environment name>` — Unique environment name to create
* `--host <host>` — Hostname of the given service for the environment
* `--default` — Determine if the created environment should be set as the default

  Default value: `false`



## `htrs service environment list`

List all environments for service

**Usage:** `htrs service environment list <SERVICE_NAME>`

**Command Alias:** `ls`

###### **Arguments:**

* `<SERVICE_NAME>`



## `htrs service environment remove`

Remove a given environment from the service

**Usage:** `htrs service environment remove --service-name <SERVICE_NAME> --environment-name <ENVIRONMENT_NAME>`

**Command Alias:** `rm`

###### **Options:**

* `--service-name <SERVICE_NAME>` — Service name to remove environment from
* `--environment-name <ENVIRONMENT_NAME>` — Environment name to remove



## `htrs call`

Call a service

**Usage:** `htrs call [OPTIONS] --service <service name>`

###### **Options:**

* `--service <service name>` — Service to call
* `-e`, `--environment <environment name>` — Environment to call



## `htrs generate-markdown`

**Usage:** `htrs generate-markdown`

**Command Alias:** `gen`



<hr/>

<small><i>
    This document was generated automatically by
    <a href="https://crates.io/crates/clap-markdown"><code>clap-markdown</code></a>.
</i></small>

