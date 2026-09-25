# Protocol notes

The endpoints in `src/main/routes/` mirror `vendor/spatie/ray/src/Client.php`:

- `GET /_availability_check` returns **404** on purpose. The client sets
  `CURLOPT_FAILONERROR` and reads an HTTP error as "a Ray app is listening";
  answering 200 makes it drop every payload.
- `POST /` carries `{ uuid, payloads[], meta }`. Each payload becomes one row.
- `GET /locks/:name` always reports the lock released, so `ray()->pause()` does
  not block the PHP process.
- `GET /windows` and `GET /theme` return empty stubs.
