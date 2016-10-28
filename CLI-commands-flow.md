# Search

Searches for features by regexp mask and outputs a list of matched Feature names.

```
$ pazuzu search [regexp]
```
Mask is a valid regexp, i.e.:
```
$ pazuzu search "node-v4.6*|java8|mvn"
```
Mask `node-v4.6*|java8|mvn` will use following features:
- latest `node` version that match regexp **node-v4.6***
- latest `java8` release available in feature snippets provider(default java8)

![cli_search](https://cloud.githubusercontent.com/assets/1905821/19810307/44ecf3d2-9d2d-11e6-953f-26300bd3f181.png)

# Compose
Compose command takes a list of Feature names. Then checks if you can actually build a docker image of those features (validation against feature existence, circular dependency and so on) and spits out a Pazuzufile.
```
$ pazuzu compose <space-separated-feature-names> 
```

### Available options
- **--with-base NAME** - specify base image
- **-o/--out FILENAME** - specify name of the output features file. Default is Pazuzu file
### Examples:
`$ pazuzu compose node java8` - generate Pazuzufile from the list of features

`$ pazuzu compose node java8 --out node-und-java8.yml` - Save everything to **node-und-java8.yml** file

![cli_compose](https://cloud.githubusercontent.com/assets/1905821/19810597/6730d0de-9d2e-11e6-9391-4c19bc16694d.png)

# Build
This command processes a Pazuzufile into actual Dockerfile. Runs sanity checks and fetches all necessary dependencies.

`$ pazuzu build`  - Builds a **Dockerfile** from **Pazuzufile** located in the current directory.

`$ pazuzu build <node-with-babel.yml>` - Builds a **Dockerfile** from specified feature file.

![cli_build](https://cloud.githubusercontent.com/assets/1905821/19810540/2e759bf8-9d2e-11e6-8134-5caa02d29225.png)

# Update
Update command fetches fresh data from remote source to local cache. Works only for supported storages that implement `StorageUpdater` interface.

`$ pazuzu update`  - reads pazuzu config and does all the dirty job.