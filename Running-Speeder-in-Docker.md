## Running in Docker

Running Speeder in docker is very simple. Speeder does not need any persistent storage.

**Ookla EULA Warning:** The Speeder image contains the Ookla Speedtest CLI. Unfortunately the CLI requires the user to manually, interactively confirm the [EULA](https://www.speedtest.net/about/eula). There is a workaround for this included in the image and you will need to explicitly agree to the EULA by setting the `SPEEDER_OOKLA_EULA` environment variable to `ACCEPT`.

**Docker warning:** The networking overhead of Docker might cause the measurements to be inaccurate.

```shell
docker run \
  --name speeder \
  -e SPEEDER_OOKLA_EULA="ACCEPT" \
  -p 8080:8080 \
  ghcr.io/utf-8x/speeder:latest
```

## Advanced Docker

You can modify all available settings through environment variables. Here is a list of available variables and their function.

| Variable                              | Description                                | Default Value        |
|---------------------------------------|--------------------------------------------|----------------------|
| `Iperf__ExePath`                      | Path to the iPerf3 executable              | `/usr/bin/iperf3`    |
| `Iperf__Servers__{n}`                 | List of iPerf3 servers. See below.         | See below            |
| `Ookla__ExePath`                      | Path to the Speedtest CLI executable       | `/usr/bin/speedtest` |
| `Ookla_ServerId`                      | (Optional) Speedtest server ID\*           | `null`               |
| `Speeder__MeasurementIntervalSeconds` | How often (in seconds) should the test run | `900` (15m)          |
| `Speeder__UseOokla`                   | Use the Ookla Speedtest CLI                | `true`               |
| `Speeder__UseIperf`                   | Use iPerf3                                 | `true`               |

**iPerf3 Servers:**

You can specify multiple servers to run against. The servers will be used round-robin style. Unavailable servers will be skipped and
retried later. The syntax for this option is `Iperf__Servers__{n}` where `{n}` is the array index. You can specify as many servers
as you need. The syntax for the server hostname and port is `hostname#port`. The port can either be a single number (e.g. `5200`),
or a range (e.g. `5200-5209`).

e.g.

```
Iperf__Servers__0='localhost#5200'
Iperf__Servers__1='10.0.0.2#5200-5209'
```

**Speedtest Sever ID**

This optional setting configures the Speedtest CLI to always run against one specific server. You can find the IDs of a few servers
nearest to you by running `speedtest --servers`.

When this option is set to null, the Speedtest CLI will automatically choose the "closest" server.