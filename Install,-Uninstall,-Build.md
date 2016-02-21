
## Building for a different version of Elasticsearch
Just edit pom.xml properties replacing the version number with the one needed:
```        <elasticsearch.version>2.1.1</elasticsearch.version> ```

Please note that there might be some API changes between major releases of Elasticsearch, fix the source accordingly in that case.

## Installation
### Binary: install from URL
In modern version of Elasticsearch (e.g. 2.1.1), you should be able to install readonlyrest plugin directly like this:

```bash
$ cd $ES_HOME
$ sudo bin/plugin install https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin/raw/master/download/elasticsearch-readonlyrest-v1.5_es-v2.1.1.zip
```
If this fails for any reason, make sure the URL points to the package of the right Elasticsearch version!
If the version is correct and this still fails, you can just download the zip and install it from the file system as shown below.

### Binary: download and install
- Download the latest binary distribution of the plugin from the ```latest``` folder in this repository.

``` $ wget https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin/blob/master/download/elasticsearch-readonlyrest<CHECK_LATEST_VERSION>.zip?raw=true```

- Use the Elasticsearch plugin script to install it directly:

```$ bin/plugin install file:/tmp/elasticsearch-readonly*.zip ```

### Building From Source
Maven (mvn) and git commands are required.

```bash 
$ git clone https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin.git
```

```bash
$ cd elasticsearch-readonlyrest-plugin
```

```bash
$ ./build.sh
```

```bash
$cp target/elasticsearch-readonlyrest*zip /tmp
```

Now you can install the plugin from your Elasticsearch installation directory.
```bash 
$ bin/plugin install file:/tmp/elasticsearch-readonly*.zip
```

## Uninstall instructions

```bash
 $ $ES_HOME/bin/plugin remove readonlyrest
```
