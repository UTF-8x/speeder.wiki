Configuring speeder is quite simple. There is only one configuration file - `appsettings.json`.

If you used the Linux install script, the file is in `/etc/speeder`. If you installed manually, it's wherever you put it.

If you're running Speeder in Docker, see [Running Speeder in Docker](Running-Speeder-in-Docker) for how to configure.

Below is an example config file with comments explaining what each option does. Please note that JSON does not actually support comments and if you want to copy-paste the default config shown here, you will need to remove them.

```javascript
{
   // This section configures log levels for various speeder components
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning", // Set this to Debug to debug hosting issues
      "Speeder": "Information" // Set this to Debug to debug Speeder
    }
  },

  "AllowedHosts": "*", // Limit who can access the Speeder instance

  // Global Speeder Configuration
  "Speeder": {
    // How often, in seconds, to run the test. Default is 900 (15 minutes)
    "MeasurementIntervalSeconds": 900,

    // Use Ookla Speedtest CLI
    "UseOokla": true,

    // Use iPerf3
    "UseIperf": true
  },

  // iPerf3 Configuration
  "Iperf": {
    // List of servers to measure against
    "Servers": [
      "iperf.worldstream.nl#5201",
      "ping.online.net#5200-5209"
    ],

    // Path to the iPerf3 executable
    "ExePath": "/usr/bin/iperf"
  },

  // Ookla Speedtest CLI Configuration
  "Ookla": {
    // Path to the Speedtest CLI executable
    "ExePath": "/usr/bin/speedtest",

    // Optional Server ID. If this is set, the speed test will always run against
    // this server. If null or unset, the closest server will be chosen automatically.
    // Run `speedtest --servers` to get a list of available servers.
    "ServerId": "15684"
  }
}

```