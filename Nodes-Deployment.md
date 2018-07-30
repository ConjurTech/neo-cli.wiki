## Install .Net Core:
[https://www.microsoft.com/net/download/linux-package-manager/ubuntu16-04/runtime-2.0.8](https://www.microsoft.com/net/download/linux-package-manager/ubuntu16-04/runtime-2.0.8)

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

## Update neo monitor
[https://github.com/CityOfZion/neo-mon](https://github.com/CityOfZion/neo-mon)
