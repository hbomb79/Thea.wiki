Thea is a relatively complicated piece of software, and due to it's infancy, it's needs some manual configuration before it will run correctly. This page aims to cover all the configs that _can_ be set, as well as clearly define which of them you _must_ set.

In essence, Thea can be configured to customize:
* Where to look for ingestable media
* Your OMDB API key ([generate one here](https://www.omdbapi.com/apikey.aspx))
* What format we want to output media to (this may be going away soon)
* Where the ffmpeg & ffprobe commands are, and how often to poll for
* What Docker services to spawn and manage, if any
* The DB settings (more on that below)
* Logging level

Thea accepts configuration in two ways: A YAML file located in `$HOME/.config/thea/config.yaml`, and environment variables. For this wiki, a reference .YAML file is used to document the config options, including which are optional, and their corresponding environment variable.

However, it's worth noting that Thea does **not require a YAML configuration file at all**, however you're free to use one for convenience.

## How to Configure Your Installation
Thea has reasonable defaults for most of the configuration specified above. If you're sticking to the standard installation, including allowing Thea to self-manage it's Postgres instance via the Docker Engine, you'll only need to specify a handful of the values:
 - `OMDB_API_KEY`: [Generate one here](https://www.omdbapi.com/apikey.aspx)
 - `FORMAT_IMPORT_PATH`: Absolute path to where Thea should look for your files
 - `FORMAT_DEFAULT_OUTPUT_DIR`: The default output directory for your transcoded media
 - `DB_USERNAME`: The username Thea will use when _creating your database_, and for subsequent connections. The value isn't important, but you must provide one.
 - `DB_PASSWORD`: The password Thea will use when _creating your database_, and for subsequent connections. The value isn't important, but you must provide one.

The above list is for the environment variables, but if you prefer, this YAML file can be filled out and saved to `$HOME/.config/thea/config.yaml` instead:

```yaml
omdb_api_key: "mykey"

formatter:
  import_path: "dir_to_ingest_from"
  default_output_dir: "dir_to_output_to"

database:
  username: "foo"
  password: "bar"
```

### Providing Your Own PostgreSQL
If you want to use your own PostgreSQL instance - which is not recommended - then doing so is easy and the configuration instructions are essentially the same _except_:
- Set the `SERVICES_ENABLE_POSTGRES` environment variable to `false`
- Create a user for Thea to use in your DB, and set the `DB_USERNAME` and `DB_PASSWORD` environment variables accordingly
- Provide override values for `DB_NAME`, `DB_HOST` and `DB_PORT` as requires

If you've done the above correctly, Thea will successfully connect and authenticate with your database and promptly create/migrate the DB schema.

> Much like the above, this section has opted to specify the environment variable names, but you can set all this using the associated keys in your YAML config.

### Setting a custom logging level
If you need to debug a problem in Thea - or the stdout output is a bit too noisy - changing the logging level used by Thea is often a good idea. You can provide the THEA_LOG_LEVEL environment variable (one of `verbose|debug|info|important|warning|error`, default `info`).

> **Note:** Unlike all other environment variables documented on this page, `THEA_LOG_LEVEL` **cannot be set in the YAML config file!**

***

### Next Steps
For most installations, configuring as per the above is enough. If you're still setting up Thea, then you can likely move on to another page.
 - Learn about [[building and running Thea|Building-and-Running]]
 - Get to know [[Thea's pipeline|Thea-Pipeline]]
 - Discover how Thea [[reports problems to it's users|Trouble-Management]]

If you need to configure some of the more advanced aspects of Thea, then read on.

***

# Reference YAML File
ALL config options are documented below, along with the corresponding environment variable for each.
You can change the config from it's default by either providing an alternative value in your YAML config file, or by setting the corresponding environment (which override any values in the YAML file).

For each configuration marked `# Optional`, the value provided is the **default** that Thea will use if a value is not expressly provided.

For each configuration marked `# REQUIRED`, a value MUST be provided - else Thea will refuse to start.

Required configuration values can be provided using the YAML file, or the corresponding environment variable, it does not matter which, as long as they are provided somehow.

```yaml
# OMDB_API_KEY
omdb_api_key: "mykey" # REQUIRED, see note above for generation.

# CONFIG_DIR
config_dir: "$HOME/.config/thea/" # Optional

# CACHE_DIR
cache_dir: "$HOME/.cache/thea/" # Optional


formatter:
  # FORMAT_IMPORT_PATH
  import_path: "dir_to_ingest_from" # REQUIRED
  # FORMAT_DEFAULT_OUTPUT_DIR
  default_output_dir: "dir_to_output_to" # REQUIRED

  # FORMAT_TARGET_FORMAT
  target_format: "mp4" # Optional
  # FORMAT_FFMPEG_BINARY_PATH
  ffmpeg_binary: "/usr/bin/ffmpeg" # Optional
  # FORMAT_FFPROBE_BINARY_PATH
  ffprobe_binary: "/usr/bin/ffprobe" # Optional
  # FORMAT_IMPORT_POLLING_DELAY
  import_polling_delay: 3600 # Optional


concurrency:
  # CONCURRENCY_TITLE_THREADS
  title_threads: 1 # Optional
  # CONCURRENCY_OMDB_THREADS
  omdb_threads: 1 # Optional
  # CONCURRENCY_FFMPEG_THREADS
  ffmpeg_threads: 8 # Optional


database:
  # DB_USERNAME
  username: "foo" # REQUIRED
  # DB_PASSWORD
  password: "bar" # REQUIRED

  # DB_NAME
  name: "THEA_DB" # Optional
  # DB_HOST
  host: "0.0.0.0" # Optional
  # DB_PORT
  port: "5432" # Optional

docker_services:
  # SERVICE_ENABLE_POSTGRES
  enable_postgres: true # Optional
  # SERVICE_ENABLE_PG_ADMIN
  enable_pg_admin: false # Optional
  # SERVICE_ENABLE_UI
  enable_frontend: false # Optional
```

***

## Config Value Index
Below is a brief documentation of each of the environment variables. You can of course set these via the YAML file by matching the environment variable name to the comment above the associated YAML field.

### Basic Configuration

| ENV VAR NAME | Default? | Description |
|--------------|----------|-------------|
|CONFIG_DIR|`$HOME/.config/thea/`|This path is relative to the users $HOME directory and is used by Thea to store any relevant configuration (mainly created profiles and targets). Files will be created in this directory and it's intended to be persistent storage.|
|CACHE_DIR|`$HOME/.cache/thea/`|This path is relative to the users $HOME directory and is used by Thea to store cache information. This is not intended to be permanent and the program will gracefully handle data loss in this directory.|
|OMDB_API_KEY|**NO**|The OMDB API key to use when querying OMDB for information about a file being imported.|
|HOST_ADDR|`0.0.0.0`|The address to host the data server on; this is used by clients (web front end, CLI, scripts) to access data from Thea via the provided HTTP endpoints and websocket commands.|
|HOST_PORT|`8080`|The port to host the data server on; similar to "Host Address" above.|


### Format Config

| ENV VAR NAME | Default? | Description |
|--------------|----------|-------------|
|FORMAT_IMPORT_PATH|**NO**|The path to scrape for new files to import. This path is checked frequently (based on "Import Polling Frequency") for new files.|
|FORMAT_DEFAULT_OUTPUT_DIR|**NO**|This path is used by Thea if the [[profile\|Transcoding-Profiles]] used to transcode a file has no output set, OR it's invalid. Additionally, targets can use this path to compose their own output paths - this value is considered to be the desired output directory and targets may (and should) use this path as the base of their composed output paths.|
|FORMAT_TARGET_FORMAT|`mp4`|The default format to use when transcoding files via FFmpeg if the [[profile|Transcoding-Profiles]] does not specify|
|FORMAT_FFMPEG_BINARY_PATH|`/usr/bin/ffmpeg`|The location to look for the FFmpeg executable binary.|
|FORMAT_FFPROBE_BINARY_PATH|`/usr/bin/ffprobe`|The location to look for the FFprobe executable binary.|
|FORMAT_IMPORT_POLLING_DELAY|`3600`|The amount of time (in seconds) between each poll of the import directory.|


### Concurreny Configuration
| ENV VAR NAME | Default? | Description |
|--------------|----------|-------------|
|CONCURRENCY_TITLE_THREADS|`1`|The amount of go-threads assigned to processing the title information of newly found files. This is stage 2 of the pipeline.|
|CONCURRENCY_OMDB_THREADS|`1`|The amount of workers assigned to querying OMDB for information. This is stage 3 of the pipeline.|
|CONCURRENCY_FFMPEG_THREADS|`8`|The maximum amount of _system_ threads that can be used by FFmpeg execution. This thread count will be observed by Thea, and will not be exceeded when starting `ffmpeg` commands. This is managed automatically via the `-threads` flag to ffmpeg. When this limit is reached no more FFmpeg instances will be spawned until the running instances finish their work.|


### Docker Service Configuration
Setting _any of these to true_ requires that Docker Engine is installed and setup on the host system!

| ENV VAR NAME | Default? | Description |
|--------------|----------|-------------|
|SERVICE_ENABLE_POSTGRES|`true`|Whether to use Thea's [[Docker integration\|Docker-Integration]] to pull, create and manage a Docker container running Postgres for Thea's persistent data storage. If you wish to provide your _own Postgres database_, refer to the [above section](#How-to-Configure-Your-Installation).|
|SERVICE_ENABLE_PG_ADMIN|`false`|Whether to use Thea's [[Docker integration\|Docker-Integration]] to pull, create and manage a Docker container running PgAdmin to allow for inspection, debugging and manual data management. Most useful when using the Thea-managed Postgres instance.|
|SERVICE_ENABLE_UI|`false`|Currently a NO-OP.|

### Database Configuration
**Note:** The following configuration is used when connecting to the database, but it's _also_ used when Thea creates a database when using the Thea-managed embedded database (which is the default behavior).
Therefore, the HOST, PORT and NAME for the DB can be left to their defaults unless you're [providing your own Postgres instance](#providing-your-own-postgresql).

| ENV VAR NAME | Default? | Description |
|--------------|----------|-------------|
|DB_USERNAME|**NO**|The username Thea will use to create (if using [[Docker integration to run DB\|Docker-Integration]]), or connect to, the PostgreSQL instance|
|DB_PASSWORD|**NO**|The password Thea will use to create (if using [[Docker integration to run DB\|Docker-Integration]]), or connect to, the PostgreSQL instance|
|DB_HOST|`0.0.0.0`|The host address Thea will use when serving (if using [[Docker integration to run DB\|Docker-Integration]]), or connecting to, the PostgreSQL instance|
|DB_PORT|`5432`|The port Thea will use when serving (if using [[Docker integration to run DB\|Docker-Integration]]), or connecting to, the PostgreSQL instance|
|DB_NAME|`THEA_DB`|The DB name Thea will use when creating (if using [[Docker integration to run DB\|Docker-Integration]]), or connecting to, the PostgreSQL instance|


***

### Next Steps
 - Learn about [[building and running Thea|Building-and-Running]]
 - Get to know [[Thea's pipeline|Thea-Pipeline]]
 - Discover how Thea [[reports problems to it's users|Trouble-Management]]
