# Yii2 REST 数据库连接组件

本组件将 Yii2 数据库 API 连接到 REST SQL 服务。请明确选择树模型或表模型；连接会将请求路由到对应的 REST 接口。

## 连接配置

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

`model => 'table'` 使用表 SQL，`model => 'tree'` 使用层级路径；默认值为 `table`。兼容的代理可通过 `endpointPrefix` 覆盖默认接口前缀。组件通过 HTTP Basic 认证发送凭据；生产环境请使用 HTTPS 和证书校验，并从应用的密钥管理服务读取凭据。

## 表模型

表模型使用 `/rest/table/v1/query` 和 `/rest/table/v1/nonQuery`。请求会携带配置的数据库名称，`rowLimit` 会作为 REST 查询行数上限。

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

未分类的 `time` 列默认为 `TIMESTAMP TIME`，其他未分类列默认为 `FIELD`。标签和属性列请显式声明类别。REST API 不提供服务端预编译语句，因此 Yii 会将值安全地渲染为 SQL 字面量。标识符应来自可信的应用代码。

## 树模型

树模型使用 `/rest/v1/query` 和 `/rest/v1/nonQuery`。REST 请求只携带 SQL；请通过 SQL `LIMIT` 限制查询结果。层级路径操作使用原生 SQL 命令：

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

树模式不使用 `database` 和 `rowLimit` 这两个表模式设置。该模式不提供表结构发现和表 DDL 辅助方法；请使用原生路径 SQL。通过 Yii 查询构建器传入的层级标识符必须为简单的点分隔名称；带引号或特殊字符的路径请使用原生 SQL。

## 限制与测试

REST 连接不提供 PDO、事务、服务端预编译语句或自动生成 ID。若服务端未返回影响行数，写操作会返回 `0`。大查询应显式限制结果行数。安装 Composer 依赖后运行离线传输测试：

```sh
php tests/iotdb/ProviderTest.php
```

测试通过注入本地传输回调运行，不会连接数据库。设置 `IOTDB_TEST_REST_URL` 可启用可选的表模型真实服务往返测试。

## 上游来源

本项目是 [`bearlord/yii2-tdengine`](https://github.com/bearlord/yii2-tdengine) 的 Apache IoTDB 对应实现，该上游是面向 TDengine 的 ORM 集成。上游采用 BSD-3-Clause 协议，本项目改编自上游的部分沿用该协议，署名见 [NOTICE](NOTICE)。
