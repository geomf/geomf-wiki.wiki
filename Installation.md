# Prerequisites
1. Prepare your [TAP platform](http://trustedanalytics.github.io/) that will be used to deploy geOMF stack
2. Create two PostGIS databases (PostgreSQL 9.3.9 + postgis, fuzzystrmatch, postgis_tiger_geocoder, postgis_topology extensions) that can be accessed from your TAP environment. One database for world (background) data. And one for feeder data.
3. Import osm data to world (background) database
  - Download osm data http://wiki.openstreetmap.org/wiki/Planet.osm
  - Install osm2pgsql `apt-get install osm2pgsql`
  - Download style file: https://github.com/openstreetmap/osm2pgsql/blob/master/default.style
  - Run `osm2pgsql <osm_data_file_path> -d <world_database_name> -U <database_user_name> -P <database_port_number> -S <style_file_apth> --hstore -C 6000`
- Setup Cloud Foundry CLI on the machine that will be used for deployment:
  - Follow instructions from  [this](https://docs.cloudfoundry.org/devguide/cf-cli/install-go-cli.html) website to install Cloud Foundry CLI
  - Login to target Cloud Foundry API (TAP installation URI):

    `cf login -u <username> -p <password> -a api.<domain> -o <org_name> -s <space_name>`

- Create User Provided Service to expose access data for PostGIS database:

  `cf cups geomf-service -p '{"database": "<postgis_db_name>", "host": "<postgis_db_host>", "port": "<postgis_db_port>", "username": "<postgis_db_username>", "password": "<postgis_db_pass>", "uri": "postgresql://<postgis_db_name>:<postgis_db_pass>@<postgis_db_host>:<postgis_db_port>/postgis_db_name", "ros-host": "http://ros.<domain>"}`

# Custom python_builpack installation
See https://github.com/geomf/python-apt-buildpack#building

# mod_tile-containerized Installation
#### What is the purpose of this package?
Repository [https://github.com/geomf/mod_tile-containerized](https://github.com/geomf/mod_tile-containerized) allows to build docker image containing mod_tile server, together with world shape files and geomf-customized OSM styling. It also contains simple proxying application, to enable access to the container that can be accessed only from internal Cloud Foundry network while deployed on TAP. Overall - this application hosts and renders raster map tiles that are exposed as background in geOMF's iD editor.

#### Prerequisites
Import osm data to world (background) database
  - Download osm data http://wiki.openstreetmap.org/wiki/Planet.osm
  - Install osm2pgsql `apt-get install osm2pgsql`
  - Download style file: https://github.com/openstreetmap/osm2pgsql/blob/master/default.style
  - Run `osm2pgsql <osm_data_file_path> -d <world_database_name> -U <database_user_name> -P <database_port_number> -S <style_file_apth> --hstore -C 6000`

#### How to build the container:
Download repository from github: [https://github.com/geomf/mod_tile-containerized](https://github.com/geomf/mod_tile-containerized)

Run script that configures your future image content:

```
cd scripts
./update_style.sh -d <postgis_db_name> -h <postgis_db_host> -p <postgis_db_port> -u <postgis_db_user> -w <postgis_db_pass>
cd ..
```

Build the Docker container:

```
cd mod_tile-docker
sudo docker build .
```

Deploy this image to your TAP environment and update service that exposes its location

```
cf uups geomf-service -p '{"mod-tile-bg-host": "<docker_container_ip>", "mod-tile-bg-port": <docker_container_port>, "database": "<postgis_db_name>", "host": "<postgis_db_host>", "port": <postgis_db_port>, "username": "<postgis_db_username>", "password": <postgis_db_pass>, "uri": "postgresql://<postgis_db_name>:<postgis_db_pass>@<postgis_db_host>:<postgis_db_port>/postgis_db_name",  "mod-tile-bg-proxy": "http://mod-tile-bg.<domain>", "mod-tile-fg-host": "http://mod-tile-foreground.<domain>"}
```

#### How to build & deploy proxy application
Download dependencies using npm and deploy application:

```
cd ../mod_tile_proxy
npm install
cf push
```

# mod_tile-fork installation
#### What is the purpose of this package?
Repository [https://github.com/geomf/mod_tile-fork](https://github.com/geomf/mod_tile-fork) allows to build mod_tile server application that hosts and renders raster map tiles for foreground (power systems).

#### Building the application:
Download repository from github: [https://github.com/geomf/mod_tile-fork](https://github.com/geomf/mod_tile-fork)

Run commands:

```
cd mod_tile-fork/TAP_deploy
sudo ./install_dependencies.sh
# if above script returns errors, please run command:
# sudo apt-get install -f
# and re-run the install_dependencies script.
sudo ./prepare_all.sh
```

#### Running the application:

```
cf push
```

# ROS installation
### What is the purpose of this package?
Repository [https://github.com/geomf/ROS](https://github.com/geomf/ROS) allows to build Ruby on Rails server application that hosts and renders vector tiles for foreground (power systems).

#### Building the application:
Download repository from github: [https://github.com/geomf/ROS](https://github.com/geomf/ROS)

<<TODO>>Run commands:

```
cd ROS
./vendor_gems.sh
```

#### Running database migrations:

```
cf push -c 'rake db:create db:migrate && sleep infinity' -i 1 --no-route
```

#### Running the application:

```
cf push
```

# geOMF Installation
This instruction describes how to setup geOMF on TAP from Ubuntu machine.

#### Download repository
- Clone OMF repository from gihub: [https://github.com/geomf/omf-fork](https://github.com/geomf/omf-fork)
- Go to cloned repository directory

  `cd omf-fork`

- Download dependencies

   Get iD dependency:

  ```
  #git submodule add -b master https://github.com/geomf/iD-fork omf/static/id --name id
  git submodule foreach git pull origin master
  ```

   Get library dependencies:

  ```
  cd tap_scripts
  sudo ./vendor_all.sh
  ```

#### Before first run
1) Add required services:

```
cf cs redis28 free omf_redis_session_database
cf cs smtp shared omf_smtp_service
cf cs hdfs shared hdfs-instance
```

2) Go to cloned repository directory and populate database with admin and test user:

```
cd omf-fork
cf push -c 'python omf/manage.py populate_database && sleep infinity' -i 1 --no-route
```

3) [optional*] Change .cfignore to populate hdfs with default feeders:

```
mv .cfignore .cfignore.bak
cat .cfignore.bak | head -n -1 > .cfignore
```

4) [optional*] Run command:

```
cf push -c 'python omf/manage.py populate_database_with_feeders && sleep infinity' -i 1 --no-route
```
NOTE: after running command above please wait for about 3-5 minutes to import all feeders.

5) [optional*] Undo the changes in .cfignore:

```
mv .cfignore.bak .cfignore
```

_optional*_ - needed only if you want to use default set of power systems provided with the repository

#### Running geOMF
Simply run command:

```
cf push -c 'null'
```

#### Additional commands

Clearing feeder data (with all nodes, ways and relations) from database: 
```
cf push -c 'python omf/manage.py remove_feeders && sleep infinity' -i 1 --no-route
```
Clearing user data from database:
```
cf push -c 'python omf/manage.py remove_users && sleep infinity' -i 1 --no-route
```