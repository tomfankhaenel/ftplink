# ftplink API

ftplink exposes an FTP upload endpoint. Uploaded files are optionally checked by
a detection provider and forwarded to Telegram.

## FTP upload

| Property | Value |
| --- | --- |
| Protocol | FTP |
| Host / port | `<host>:2121` (the example compose maps host port 21) |
| Login | `anonymous`, no password |
| Passive ports | `60000-60010` |
| Home directory | `/app/ftp` (configurable with `homedir`) |
| Permissions | read, write, create directories, delete |

Upload a file to any path below the home directory. Camera-style paths such as
`/1970/02/23/gartencam_00_19700223224240.jpg` are supported.

```sh
curl -T example.jpg ftp://ftp.example.org:2121/
```

## Processing

1. The FTP `STOR` completes and `on_file_received` runs.
2. If `detection_endpoint` is empty, the file is sent to Telegram immediately.
3. Otherwise ftplink sends the file to the detection provider and applies
   `allowed_objects` and `confidence_level`.
4. Allowed -> send to Telegram. Not allowed -> delete. Detection error -> fail
   open (send the file) and notify the Telegram chat about the error.
5. Images are sent with `sendPhoto`, `.mp4` files with `sendVideo`. If Telegram
   fails, the file is moved to `resenddir` and retried on startup.

Without `detection_endpoint`, ftplink has no dependency on yolo or any other
detection service.

## Detection provider contract

A detection provider is any HTTP service that implements this contract. The
`yolo_raspberry` `/detect` endpoint is the reference implementation and its
response format is the default.

### Request

`POST <detection_endpoint>` with `multipart/form-data`:

| Field | Type | Description |
| --- | --- | --- |
| `image` | file | The uploaded file bytes |

The request times out after 120 seconds.

ftplink sends every upload to the provider, including videos. A provider that
cannot process a file should return a non-200 status so that ftplink forwards
the file (fail open).

### Response

Status `200` with a JSON body. Two shapes are accepted.

Preferred (yolo_raspberry):

```json
{
  "positive": true,
  "detections": [
    {
      "objects": [
        { "name": "person", "confidence": 0.91 }
      ]
    }
  ]
}
```

Generic / legacy:

```json
[
  {
    "objects": [
      { "name": "person", "confidence": 0.91 }
    ]
  }
]
```

Only `detections` (or the top-level list), `objects`, `name` and `confidence` are
used. Other fields are ignored. `confidence` must be a number; when it is
missing, `0` is assumed.

### Decision

A file is forwarded when at least one object satisfies both conditions:

- `name` (case-insensitive) is in `allowed_objects`, or `allowed_objects` is
  empty (all objects)
- `confidence >= confidence_level`

A non-200 status, invalid JSON, an unexpected response shape, a timeout or a
network error is a detection failure. ftplink forwards the file (fail open) and
sends an error notification.

Set `confidence_level=0` to accept every confidence value.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `detection_endpoint` | empty | Detection provider URL. Empty disables detection and forwards every upload. |
| `allowed_objects` | `person` | Comma-separated object names. Empty means all objects. |
| `confidence_level` | `0.65` | Minimum confidence (0..1) for an object to be forwarded. |
| `bot_token` | `bot_token does not exist` | Telegram bot token. |
| `group_chat_id` | `group_chat_id does not exist` | Telegram chat or group id. |
| `homedir` | `/app/ftp` | FTP home directory. |
| `resenddir` | `/app/ftp/resend` | Directory for files that could not be sent. |

yolo_raspberry also filters with its own `THRESHOLD`. The effective threshold is
the higher of `confidence_level` and yolo's `THRESHOLD`.
