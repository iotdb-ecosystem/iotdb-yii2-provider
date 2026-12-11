# Yii2 REST Database Provider

This package connects Yii2 applications to a REST SQL service. Select the Tree
or Table model explicitly; the connection routes each request to that model's
REST API.

## Configure a connection

```php
'components' => [
    'db' => [
        'class' => 'yii\\db\\iotdb\\Connection',
        'baseUrl' => getenv('IOTDB_REST_URL'),
        'model' => 'table',
        'database' => getenv('IOTDB_DATABASE'),
        'username' => getenv('IOTDB_USERNAME'),
        'password' => getenv('IOTDB_PASSWORD'),
        'timeout' => 30,
        'verifyTls' => true,
        'rowLimit' => 500,
    ],
],
```

Use `model => 'table'` for Table SQL, or `model => 'tree'` for hierarchical
paths. The default is `table`. The optional `endpointPrefix` overrides the
default endpoint prefix for a compatible proxy. Credentials are sent using
HTTP Basic authentication; use HTTPS with certificate verification in
production and load secrets from the application's secret provider.

## Table model

Table mode uses `/rest/table/v1/query` and `/rest/table/v1/nonQuery`. The
configured database is sent with requests, and `rowLimit` becomes the REST
query row limit. Yii's query builder and schema discovery support ordinary
Table SQL:

```php
use yii\db\Query;

$db = Yii::$app->db;
$db->createCommand()->createTable('sensor_reading', [
    'time' => 'timestamp TIME',
    'device_id' => 'string TAG',
    'site_name' => 'string ATTRIBUTE',
    'temperature' => 'float FIELD',
])->execute();

$rows = (new Query())
    ->select(['time', 'device_id', 'temperature'])
    ->from('sensor_reading')
    ->where(['device_id' => 'pump-17'])
    ->orderBy(['time' => SORT_DESC])
    ->limit(100)
    ->all($db);
```

An unclassified `time` column defaults to `TIMESTAMP TIME`; other unclassified
columns default to `FIELD`. Specify categories for tag and attribute columns.
The REST API does not provide server-side prepared statements, so Yii values
are safely rendered as SQL literals. Keep identifiers in trusted application
code.

## Tree model

Tree mode uses `/rest/v1/query` and `/rest/v1/nonQuery`. Its REST requests carry
SQL only; set a SQL `LIMIT` to bound query results. Use native SQL commands for
path-oriented operations:

```php
$db = Yii::$app->db;
$db->model = 'tree';
$db->createCommand('CREATE DATABASE root.factory')->execute();
$db->createCommand(
    'CREATE TIMESERIES root.factory.pump.temperature WITH DATATYPE=FLOAT, ENCODING=RLE'
)->execute();
$db->createCommand(
    'INSERT INTO root.factory.pump(timestamp, temperature) VALUES(:time, :value)',
    [':time' => 1735689600000, ':value' => 21.5]
)->execute();
$rows = $db->createCommand(
    'SELECT temperature FROM root.factory.pump WHERE time >= :start LIMIT 100',
    [':start' => 1735689000000]
)->queryAll();
```

Tree mode treats `database` and `rowLimit` as Table-only settings. Table DDL
helpers and table schema discovery are unavailable in this mode; use native
path SQL instead. Hierarchical identifiers passed through Yii's query builder
must be simple dot-separated names; use raw SQL for quoted or unusual paths.

## Limitations and tests

The REST connection does not expose PDO, transactions, server-side prepared
statements, or generated IDs. Writes may report zero affected rows when the
server omits that count. Large reads should be explicitly bounded. Run the
offline transport tests after installing Composer dependencies:

```sh
php tests/iotdb/ProviderTest.php
```

The test uses an injected local transport and does not contact a database. Set
`IOTDB_TEST_REST_URL` to run its optional isolated Table model round trip.

## Provenance

This project is the Apache IoTDB counterpart of [`bearlord/yii2-tdengine`](https://github.com/bearlord/yii2-tdengine), a TDengine ORM provider integration. Upstream is licensed under BSD-3-Clause; any upstream code adapted for IoTDB remains under that license. Attribution is recorded in [NOTICE](NOTICE).
