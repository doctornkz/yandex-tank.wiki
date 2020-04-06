Welcome to the yandex-tank wiki!

06.04.2020 SignalFX supported! Config file:
```
phantom:
  instances: 200
  writelog: all
  address: example.com:443
  header_http: "1.1"
  headers:
   #- "[user-agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.130 Safari/537.36]"
   #- "[Content-Encoding: deflate, br]"
   - "[Host: example.com]"
  ssl: true
  uris:
   - /
  load_profile:
    load_type: rps # schedule load by defining requests per second
    schedule: const(1,200)
console:
  short_only: true
telegraf:
  enabled: false

signalfx:
  enabled: true
  api_url: https://ingest.eu0.signalfx.com/v2/datapoint # Use your API entrypoint from SFX docs
  token_file: sfx_token.txt # Your private API token, from SFX WebUI
  dashboard_url: https://<REALM>.signalfx.com/#/dashboard/<DASHBOARD_ID>
  custom_tags:
    sf_hires: '1' # High metrics resolution
  project: test
``` 
