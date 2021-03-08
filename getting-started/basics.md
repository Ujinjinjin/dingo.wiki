# Basics

## Main concept

The idea behind dingo toolset is to allow developers:

- loose connection between database migrations and back-end frameworks
- work with a team on a same database simultaneously
- keep history of changes made to database
- create and maintain migrations with ease

Dingo uses timestamp versioned migration files written in plane `sql`, that allows to apply them in the same order they were created, and migration file hash sums to define the necessity of applying migration.

## Project structure

It is up to you to decide how and where to store your database migrations, but ideally `dingo` would suggest to keep migration files separately in  `database` directory with following structure:

```shell
database
├── 1. migrations
│   ├── table_name_1
│   │   ├── 2020110415330_create_table.sql
│   │   └── ...
│   ├── table_name_2
│   │   ├── 20201104021800_create_table.sql
│   │   ├── 20201230021800_alter_table_add_column.sql
│   │   └── ...
├── 2. data_types
│   ├── sample_data_type.sql
│   └── ...
├── 3. procedures
│   ├── sample_procedure.sql
│   └── ...
└── 4. ...
```

With structure like that, changes to database schema will always be applied first and all dependent entities after them.

You may store `database` directory alongside with other project files and folders:

```shell
src
├── database
│   └── ...
├── ...
├── dingo.yml
├── project.sln
└── project_file.cpp
```

or you could separate it from application source files:

```shell
my_project
├── database
│   └── ...
└── src
    ├── dingo.yml
    ├── project.sln
    └── project_file.cpp
```

or you could even store your migrations in separate repository, whatever works better in your situation.

## Configuration file

`dingo` uses `YAML` or `Json` formatted configuration files, it's up to you to choose what is more suitable for you project. Examples of config files are given below:

*Json*:

```json
{
    "ConnectionString": "Server=;Database=;User Id=;Password=;",
    "LogLevel": 2,
    "ProviderName": "SqlServer.2017"
}
```

*Yaml*:

```yml
ConnectionString: Server=;Database=;User Id=;Password=;
LogLevel: 2
ProviderName: SqlServer.2017
```

## Creating migrations
