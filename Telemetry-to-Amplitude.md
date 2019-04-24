## Background
- Current Telemetry Ping data process: Client App -> Mozilla Telemetry Backend -> Mozilla Data Pipeline -> Amplitude Backend
- For [Mozilla Data Pipeline], we need a script for data team to run a schedule job to export telemetry data to Amplitude backend via Amplitude web API.

## Setup
- fork https://github.com/mozilla/telemetry-streaming. it's location is [DATA-REPO-PATH]

## Steps:
- in project root
- run `[python ./tools/metrics/amplitude_csv2schema.py ./components/service/telemetry-compiler/app/build/amplitude.csv](https://github.com/mozilla-tw/FirefoxLite/blob/master/tools/metrics/amplitude_csv2schema.py) > [DATA-REPO-PATH]/configs/rocket_android_events_schemas.json` to write the new mapping to the json file.

- Create a new PR to the data team's repo [Sample PR](https://github.com/mozilla/telemetry-streaming/pull/230)
- Ask Frank from the data team to merge.