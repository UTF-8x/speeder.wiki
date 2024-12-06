Speeder exports prometheus metrics with internet speed information. Here is a list of all exported metrics and their descriptions.

| Metric                     | Description                   | Type    | Labels        |
|----------------------------|-------------------------------|---------|---------------|
| `speeder_upload_latency`   | Upload latency in ms          | Gauge   | `source_name` |
| `speeder_download_latency` | Download latency in ms        | Gauge   | `source_name` |
| `speeder_upload_jitter`    | Upload latency jitter in ms   | Gauge   | `source_name` |
| `speeder_download_jitter`  | Download latency jitter in ms | Gauge   | `source_name` |
| `speeder_upload_speed`     | Internet upload speed         | Gauge   | `source_name` |
| `speeder_download_speed`   | Internet download speed       | Gauge   | `source_name` |
| `speeder_runs_counter`     | How many speed tests started  | Counter | `source_name` |
| `speeder_fails_counter`    | How many speed tests failed   | Counter | `source_name` |

**Meta-Metrics**

Meta-metrics are "fake" metrics designed to expose constant information about
the application itself.

| Metric                     | Description                   | Type    | Labels        |
|----------------------------|-------------------------------|---------|---------------|
| `speeder_interval_seconds` | How often do tests run        | Gauge   |               |
| `speeder_version`          | The application version       | Gauge   |               |
| `speeder_up`               | Is the application running    | Gauge   |               |