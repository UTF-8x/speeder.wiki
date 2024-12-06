The recommended way to run speeder is on a dedicated machine or a fast VM. Ideally, you would run speeder on a device with a wired connection to the
internet, with as few hops to your edge router as possible.

Currently, Speeder has only been tested on Rocky Linux 9 but there's no reason it wouldn't work on other distros or even OSs as well.

## Requirements

You will need at-least the following to run Speeder:

 - .NET Runtime 8.0 or newer
 - An [iPerf3 binary](https://iperf.fr/iperf-download.php)
 - An [Ookla Speedtest CLI binary](https://www.speedtest.net/apps/cli)

In addition, to use the automated install script on Linux, you will need:

 - .NET SDK 8.0 or newer
 - git
 - Systemd
 - rsync

## Automated Linux Install

1. Clone the repo
   ```shell
   git@github.com:UTF-8x/speeder.git
   ```

2. Run the install script
   ```shell
   bash Scripts/install-linux.sh
   ```

And that's it!

The binaries are installed in `/var/lib/speeder`, configuration is in `/etc/speeder`.

## Manual Install

This process should be identical for Linux, Windows, macOS and any other supported OSs.

1. [Download a binary release](https://github.com/UTF-8x/speeder/releases) for your arch
2. Create `appsettings.json` in the same directory as the binary, put the following contents in it and adjust it to your requirements.
   Make sure you adjust the Exe paths for your OS.
   ```json
   {
      "Logging": {
         "LogLevel": {
            "Default": "Information",
            "Microsoft.AspNetCore": "Warning",
            "Speeder": "Information"
         }
      },
      "AllowedHosts": "*",
      "Speeder": {
         "MeasurementIntervalSeconds": 900,
         "UseOokla": true,
         "UseIperf": true
      },
      "Iperf": {
         "Servers": [
            "iperf.worldstream.nl#5201",
            "ping.online.net#5200-5209"
         ],
         "ExePath": "/usr/bin/iperf3"
      },
      "Ookla": {
         "ExePath": "/usr/bin/speedtest",
         "ServerId": "15684"
      }
   }
   ```
   See [Configuration](Configuration) for more info.
3. Run the Speeder binary

**After Speeder launches, the metrics endpoint will be available at [http://localhost:5000/metrics](http://localhost:5000/metrics).**

See [Exported Metrics](Exported-Metrics) for more information.