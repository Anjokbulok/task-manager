# Symfony Task Manager

A simple Task Manager Web App built with:

* Symfony
* Doctrine ORM
* Twig
* TailwindCSS
* MySQL

## Features

* Create Task
* Read Tasks
* Update Task
* Delete Task
* Status Badge
* Tailwind UI

## Requirements

* PHP 8+
* Composer
* XAMPP/MySQL
* Git

## Installation

Clone repository:

```bash id="t1x7pk"
git clone https://github.com/Anjokbulok/task-manager.git
```

Go to project folder:

```bash id="p6m2rv"
cd task-manager
```

Install dependencies:

```bash id="x8q4zn"
composer install
```

Setup database in `.env`

```env id="h4w9jc"
DATABASE_URL="mysql://root:@127.0.0.1:3306/task_manager?serverVersion=8.0"
```

Create database:

```bash id="d2v7mk"
php bin/console doctrine:database:create
```

Run migrations:

```bash id="z9p3xt"
php bin/console doctrine:migrations:migrate
```

Run local server:

```bash id="w7n1qb"
php -S 127.0.0.1:8000 -t public
```

Open browser:

```text id="m5k8pv"
http://127.0.0.1:8000/task
```

## Author

Adrian Pinili
