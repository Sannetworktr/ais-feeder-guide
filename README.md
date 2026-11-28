
AIS Feeder Guide
Share vessel positions decoded by your own maritime AIS receiving station.

Set up your station
Use a maritime VHF receive antenna and an AIS decoder such as AIS-catcher. Check that vessel positions and MMSI identifiers are available locally. Normalize decoded updates to JSON with nine-digit MMSI strings and latitude and longitude in decimal degrees.
Sign in to SAN Network and open the member API Center. Create a key scoped to ais.
Send an initial batch of real observations using the endpoint below. Note the returned station ID and claim it in the member panel.
Check SAN Network coverage and stations. Refresh the page and select the matching feed.
Send data
Endpoint POST https://www.sannetwork.net/api/contribute/ais

Content type application/json

Supply the key through the X-Ingest-Key request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Payload structure
The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

{"now":0,"vessels":[{"mmsi":"271000001","lat":40.9,"lon":29.0}]}
Upload your own file after setting SAN_INGEST_KEY securely.

curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@ais.json' \
  'https://www.sannetwork.net/api/contribute/ais'
Verify and troubleshoot
Use the AIS key and submit vessel position reports. Verify that the receiver is decoding real traffic before checking the AIS station and reception layers. Reuse and redistribution terms can differ between local and third-party sources.

A successful response includes ok: true and stationId. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.





