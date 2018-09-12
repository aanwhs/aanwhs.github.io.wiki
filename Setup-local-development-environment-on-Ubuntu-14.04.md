# Step 1: Install Ruby

### Make sure your system is up-to-date.

sudo apt-get update

sudo apt-get upgrade

### Installing rbenv using a Installer

sudo apt-get install git-core curl zlib1g-dev build-essential

sudo apt-get install libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3

sudo apt-get install libxml2-dev libxslt1-dev libcurl4-openssl-dev

sudo apt-get install python-software-properties libffi-dev

cd

git clone git://github.com/sstephenson/rbenv.git .rbenv

echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc

echo 'eval "$(rbenv init -)"' >> ~/.bashrc

exec $SHELL

cd

git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc

exec $SHELL

### Install Ruby through rbenv:

rbenv install --verbose 2.2.2

rbenv global 2.2.2

### Install bundler

echo "gem: --no-ri --no-rdoc" > ~/.gemrc

gem install bundler

rbenv rehash

# Step 2: Install MySQL

sudo apt-get install mysql-server  mysql-client  libmysqlclient-dev

# Step 3: Install Redis

sudo apt-get install -y redis-server

# Step 4: Install RabbitMQ

echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list

wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc | sudo apt-key add -

sudo apt-get update

sudo apt-get install rabbitmq-server

sudo rabbitmq-plugins enable rabbitmq_management

sudo service rabbitmq-server restart

wget http://localhost:15672/cli/rabbitmqadmin

chmod +x rabbitmqadmin

sudo mv rabbitmqadmin /usr/local/sbin

# Step 5: Install Bitcoind

sudo add-apt-repository ppa:bitcoin/bitcoin

sudo apt-get update

sudo apt-get install bitcoind

### Configure

mkdir -p ~/.bitcoin

touch ~/.bitcoin/bitcoin.conf

vim ~/.bitcoin/bitcoin.conf

### Insert the following lines into the bitcoin.conf, and replce with your username and password.

rpcuser=rpcuserforbitcoin
rpcpassword=rpcpasswordforbitcoin
server=1
daemon=1
rpcport=8332

_Notify when receiving coins_
walletnotify=/usr/local/sbin/rabbitmqadmin publish routing_key=peatio.deposit.coin payload='{"txid":"%s", "channel_key":"satoshi"}'

### Start bitcoin

bitcoind

# Step 6: Install PhantomJS

### Peatio uses Capybara with PhantomJS to do the feature tests, so if you want to run the tests. Install the PhantomJS is neccessary.

sudo apt-get update

sudo apt-get install build-essential chrpath git-core libssl-dev libfontconfig1-dev

cd /usr/local/share

PHANTOMJS_VERISON=1.9.8

sudo wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-$PHANTOMJS_VERISON-linux-x86_64.tar.bz2

sudo tar xjf phantomjs-$PHANTOMJS_VERISON-linux-x86_64.tar.bz2

sudo ln -s /usr/local/share/phantomjs-$PHANTOMJS_VERISON-linux-x86_64/bin/phantomjs /usr/local/share/phantomjs

sudo ln -s /usr/local/share/phantomjs-$PHANTOMJS_VERISON-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs

sudo ln -s /usr/local/share/phantomjs-$PHANTOMJS_VERISON-linux-x86_64/bin/phantomjs /usr/bin/phantomjs

# Step 7: Installing Nginx & Passenger

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7

### Add HTTPS support to APT

sudo apt-get install -y apt-transport-https ca-certificates

sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger xenial main > /etc/apt/sources.list.d/passenger.list'

sudo apt-get update

### Installing nginx and passenger

sudo apt-get install -y nginx-extras passenger

sudo rm /etc/nginx/passenger.conf

touch /etc/nginx/passenger.conf

cat <<EOF > /etc/nginx/passenger.conf

passenger_root /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini;

passenger_ruby /home/deploy/.rbenv/shims/ruby;

EOF

sudo sed -i 's+# include /etc/nginx/passenger.conf;+include /etc/nginx/passenger.conf;+g' /etc/nginx/nginx.conf

# Step 8: Installing JavaScript Runtime
_A JavaScript Runtime is needed for Asset Pipeline to work. Any runtime will do but Node.js is recommended._

curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -

sudo apt-get install nodejs

# Step 9: Install ImageMagick

sudo apt-get install imagemagick

# Step 10: Configure Peatio

### Clone the project

git clone https://github.com/aanwhs/peatio

cd peatio

bundle install

### Prepare configure files

bin/init_config

## Setup Pusher
_Peatio depends on Pusher. A development key/secret pair for development/test is provided in config/application.yml (uncomment to use). PLEASE USE IT IN DEVELOPMENT/TEST ENVIRONMENT ONLY!_

### More details to visit pusher official website
_uncomment Pusher related settings_

vim config/application.yml

### Setup bitcoind rpc endpoint
_replace username:password and port with the one you set in_
_username and password should only contain letters and numbers, do not use email as username_
_bitcoin.conf in previous step_

vim config/currencies.yml

### Config database settings

vim config/database.yml

_Initialize the database and load the seed data_

bundle exec rake db:setup

### Run Daemons
_start all daemons_

bundle exec rake daemons:start

_or start daemon one by one_

bundle exec rake daemon:matching:start

_Daemon trade_executor can be run concurrently, e.g. below_
_line will start four trade executors, each with its own logfile._
_Default to 1._

TRADE_EXECUTOR=4 rake daemon:trade_executor:start

_You can do the same when you start all daemons:_

TRADE_EXECUTOR=4 rake daemon:start

_When daemons don't work, check log/#{daemon name}.rb.output or log/peatio:amqp:#{daemon name}.output for more information (suffix is '.output', not '.log')._

### Run solvency

rake solvency:liability_proof

### Run Peatio

_start server_

bundle exec rails server

### Visit http://localhost:3000

user: admin@peatio.dev
pass: Pass@word8





### Best regards,

### Aan Wasi

PayPal: [paypal.me/aanwhs](https://www.paypal.me/aanwhs)
Bitcoin: [1AanWHSKhWLcKDVp64jWuRmkKEtrecXaFa](https://www.blockchain.com/btc/address/1AanWHSKhWLcKDVp64jWuRmkKEtrecXaFa)
Ethereum: [0xb8d0fe65dadaec3b2d8b3d62594c502649e7826c](https://etherscan.io/address/0xb8d0fe65dadaec3b2d8b3d62594c502649e7826c)