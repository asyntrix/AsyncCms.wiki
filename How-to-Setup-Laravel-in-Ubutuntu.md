## How to install Laravel in Ubuntu

## I. Install PHP in Ubuntu

### 1. Install PHP

- `$ sudo apt-get install python-software-properties`
- `$ sudo add-apt-repository ppa:ondrej/php5`
- `$ sudo apt-get update`
- `$ sudo apt-get install -y php5 php5-mcrypt php5-gd`

### 2. Install Apache2

- `$ apt-get install apache2 libapache2-mod-php5`

### 3. Install MySql

- `$ apt-get install mysql-server php5-mysql`

### 4. Install Composer

- `$ curl -sS https://getcomposer.org/installer | php`
- `$ sudo mv composer.phar /usr/local/bin/composer`
- `$ sudo chmod +x /usr/local/bin/composer`

## II. Install Homestead in Ubuntu

- download vagrant from official web site.
- `vagrant box add laravel/homestead`
- Choose your prefer box

### Symbolic-Link

- `ln -s dir/second_dir/{name} /usr/bin/{name}`


