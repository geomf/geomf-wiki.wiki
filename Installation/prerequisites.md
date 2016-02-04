# Prerequisites
1. Prepare your [TAP platform](http://trustedanalytics.github.io/) that will be used to deploy geOMF stack
2. Create PostGIS database that can be accessed from your TAP environment
- Setup Cloud Foundry CLI on the machine that will be used for deployment:
  - Follow instructions from  [this](https://docs.cloudfoundry.org/devguide/cf-cli/install-go-cli.html) website to install Cloud Foundry CLI
  - Login to target Cloud Foundry API (TAP installation URI):

    `cf login -u <username> -p <password> -a api.<domain> -o <org_name> -s <space_name>`

- Create User Provided Service to expose access data for PostGIS database:

  `cf cups geomf-service -p '{"database": "<postgis_db_name>", "host": "<postgis_db_host>", "port": <postgis_db_port>, "username": "<postgis_db_username>", "password": <postgis_db_pass>, "uri": "postgresql://<postgis_db_name>:<postgis_db_pass>@<postgis_db_host>:<postgis_db_port>/postgis_db_name"}`
