## Install .Net Core:
`sudo apt-get update`

`curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg`

`sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg`

`sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-xenial-prod xenial main" > /etc/apt/sources.list.d/dotnetdev.list'`

`sudo apt-get update`

`sudo apt-get install dotnet-sdk-2.1.4`

## Install the LevelDB and SQLite3 dev packages:
`sudo apt-get install libleveldb-dev sqlite3 libsqlite3-dev libunwind8-dev`

## Create /opt/Chain
`sudo mkdir /opt/Chain`

`sudo chown -R ubuntu:ubuntu /opt/Chain`

## Download neo-cli and unzip to /opt
`sudo wget https://github.com/neo-project/neo-cli/releases/download/v2.7.4/neo-cli-linux-x64.zip`

`sudo unzip neo-cli-ubuntu.16.04-x64.zip.1 -d /opt/`

## Configure `config.json` to use Chain

## Download supervisord
`apt-get install supervisor`

## Create and edit neo-cli.conf
`sudo touch /etc/supervisor/conf.d/neo-cli.conf`

## Start neo-cli
`sudo supervisorctl start neo-cli`

## Update [https://github.com/CityOfZion/neo-mon](https://github.com/CityOfZion/neo-mon)
