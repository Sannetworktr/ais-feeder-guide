# AIS Feeder Guide

## Connect in three steps

1. Open the [guided AIS setup](https://www.sannetwork.net/connect/ais?lang=en). Choose your existing receiver; a second container is not required. New Raspberry Pi users should first install a local decoder using the ADS-B / adsb.im guide.
2. Sign in, open **Stations → Add station**, give the receiver a name, select **AIS**, accept the Data Supply Declaration and create its sending connection. Copy the key once. Use a separate connection for each physical receiver and data type. Existing station keys and UUIDs remain valid; do not rotate or recreate them to use this guide.
3. Follow the generated setup, send real decoded data, then refresh **Stations**, claim the matching station and save its location and equipment. Check accepted uploads and last received time. A TCP connection alone is not evidence of accepted data. Claimed station locations appear on the member map; radio messages and VHF audio need not contain entity positions.

Keep your existing destinations and decoder configuration. Do not replace a global Ultrafeeder UUID. The setup does not enable redistribution of a third party's data.

### Use your existing AIS decoder

Download [san-feeder.py](https://www.sannetwork.net/san-feeder.py). Normalize your own decoder output to the `vessels` contract below, then point the uploader at your local JSON endpoint (replace this example URL). Raw NMEA is not accepted by this HTTPS endpoint.

```sh
python3 san-feeder.py --service ais --source-url http://127.0.0.1:8100/normalized-ais.json
```

The sending key is requested privately; it is not part of the command.

Share vessel positions decoded by your own maritime AIS receiving station.


## Send data

Endpoint `POST https://ingest.sannetwork.net/api/contribute/ais`

Content type `application/json`

Supply the key through the `X-Ingest-Key` request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

### Payload structure

The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

```json
{"now":0,"vessels":[{"mmsi":"271000001","lat":40.9,"lon":29.0}]}
```

Upload your own file after setting `SAN_INGEST_KEY` securely.

```bash
curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@ais.json' \
  'https://ingest.sannetwork.net/api/contribute/ais'
```

## Verify and troubleshoot

Use the AIS key and submit vessel position reports. Verify that the receiver is decoding real traffic before checking the AIS station and reception layers. Reuse and redistribution terms can differ between local and third-party sources.

A successful response includes `ok: true` and `stationId`. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.


Updated 5 December 2026. Setup UI changes preserve existing ingest endpoints, validation, consent, ownership and feed destinations. Examples are documentation only; never upload synthetic observations to the public network.
