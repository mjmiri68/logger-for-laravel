# Laravel Logstash Logging Example

This repository demonstrates how to send Laravel logs to a remote **Logstash** server and visualize them with **Elasticsearch** and **Grafana**.

---

## 1. Configure Laravel Logging

Edit your `config/logging.php` file and add the following channels:

```php
'channels' => [

    'logstash' => [
        'driver' => 'monolog',
        'handler' => \Monolog\Handler\SocketHandler::class,
        'with' => [
            'connectionString' => 'tcp://YOUR_SERVER_IP:5044',
        ],
        'formatter' => \Monolog\Formatter\JsonFormatter::class,
        'level' => 'info',
    ],

    'stack' => [
        'driver' => 'stack',
        'channels' => ['daily', 'logstash'],
        'ignore_exceptions' => false,
    ],

],
```

> Replace `YOUR_SERVER_IP` with the IP address of your Logstash server.

Also, make sure in your `.env` file:

```env
LOG_CHANNEL=stack
```

---

## 2. Sending Logs from Laravel

You can send logs in your controllers, services, or anywhere in your Laravel app:

```php
use Illuminate\Support\Facades\Log;

Log::info('test log', [
    'user_id' => auth()->id() ?? null,
    'request_id' => request()->header('X-Request-Id') ?? uniqid(),
    'ip' => request()->ip(),
    'action' => 'login_attempt',
]);
```

This will send structured JSON logs to your Logstash server via TCP.

---

## 3. Logstash Pipeline Example

Create a pipeline file `logstash/pipeline/laravel.conf`:

```conf
input {
  tcp {
    port => 5044
    codec => json_lines
  }
}

output {
  elasticsearch {
    hosts => ["http://ELASTICSEARCH_SERVER_IP:9200"]
    index => "laravel-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

> Replace `ELASTICSEARCH_SERVER_IP` with your Elasticsearch server IP.

---

## 4. Visualizing Logs in Grafana

1. Open Grafana: `http://YOUR_SERVER_IP:3030`
2. Add a **Data Source** → **Elasticsearch**

   * URL: `http://ELASTICSEARCH_SERVER_IP:9200`
   * Index name: `laravel-*`
   * Time field: `@timestamp`
3. Create a dashboard and panel:

   * Visualization: **Table** or **Logs**
   * Query: `message:*`
   * Optional: filter by `user_id`, `action`, or other fields

---

## 5. Notes

* Logs are sent via TCP (not HTTP), so `5044` must be accessible from your Laravel host.
* Use structured fields like `user_id`, `request_id`, `ip`, and `action` for better filtering and visualization.
* You can extend this setup to add alerts in Grafana or Kibana.

---

## 6. License

MIT License
