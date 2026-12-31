# Changelog

## Unreleased

Parser fixes for NVR-forwarded posts and camera-direct LPR. Package
version stays 1.4.1. This is not a release.

### Added

- **NVR v2 intrusion fields.** `get_event_id()`, `get_target_id()`, and
  `get_target_type()` on NVR events. Intrusion posts such as
  `RegionIntrusion` carry `eventId` and `targetId` in `eventInfo`, and
  a target type word such as `person` or `car` in `targetListInfo`.
- **NVR v2 plate `targetId`.** `VehicleLPR.get_target_id()` reads
  `licensePlateListInfo/item/targetId`.
- **Camera-direct `channelId`.** `get_channel_id()` on IPC v1.x events.
- **Camera-direct plate color.** `LPR.get_plate_color()` returns the raw
  `plateColor` value. Current firmware stores a numeric code in the
  `count` attribute. The code-to-color mapping is not documented, so
  the raw value is kept.
- **Detected target type.** `get_target_type()` returns the type
  detected in the current event. `get_target_types()` still returns the
  camera capability list.

### Fixed

- **XML IP fallback.** `get_ip_address()` returns the address from the
  post when `deviceInfo/ip` (NVR v2) or an IPC IP element is present.
  `set_ip_address()` still overrides that value. Without either, the
  result remains `"Unknown"`.
- **VEHICE rule-only posts.** A `VEHICE` post that only contains
  `<vehiceRule>` (rule/zone config, no plate) is not parsed as an LPR
  event with an empty plate. `ViewtronEvent` returns `None`, and
  `on_unparsed` is called with reason `vehiceRule`.
- **Placeholder images.** Fixture text such as
  `BASE64_JPEG_OVERVIEW_IMAGE` does not count as an image when
  `source_image_exists()` or `target_image_exists()` is checked.

## 1.4.1 — 2026-10-08

Documentation only. No functional code changes.

- README link fixes, including the Home Assistant project URL.
- Example plates in the README, examples, and docstrings now use `IB36NL`.
- Product and documentation links added to the README.

## 1.4.0 — 2026-10-08

Prepares the camera client and event parser for API 2.1 cameras. Outgoing
requests still use config version 2.1.0.

### Added

- **Capability discovery.** `get_supported_apis()` reads
  `applicationInterfaces/item`, de-duplicates names, and returns a
  `frozenset`. It returns `None` on Invalid Request or HTTP 400 (the command
  list is unknown, which is typical of 1.x firmware) and caches the result
  on the client. `capabilities` adds `apiVersion` and `httpPostVersion`
  from `GetDeviceInfo`, with a `GetDeviceDetail` fallback, plus the response
  config version.
- **Plate groups by name.** `get_plate_groups()` returns `{id: name}` from
  `GetLicensePlateGroups`. Plate methods take `group=` (`whiteList`,
  `blackList`, `temporaryList`) and still accept `group_id=`.
  `get_all_plates()` pages with `resultOffset`, `maxResult`, and `total`,
  and reads every group when no group is given.
- **Typed errors.** `ViewtronAPIError(code, desc, http_status)` for camera
  and HTTP failures. `UnsupportedFeature` when this firmware has no
  LicensePlates API. An empty HTTP 400 body is
  `Invalid Request (HTTP 400, empty body)`.
- **`on_unparsed(xml, client_ip, reason)`** on `ViewtronServer`. Reasons are
  `unknown-smartType`, `no-messageType`, `parse-error`, and `alarmStatus`.
  `on_raw` is unchanged.
- **`config_version` and `format`** (`"v1"` or `"v2"`) on every parsed event.

### Changed

- **Plate group id `"1"` is no longer described as the allow list.** On
  current firmware (observed on a camera running 5.3.1, API 2.1.0) group 1
  is the temporary list and the allow list is `whiteList`, typically group
  2. The `"1"` default remains for this release and warns once per process
  when a call relies on it. A future major release will default to
  `whiteList`.
- **`get_plates()` raises** on any `errorCode` other than 0 and 20. Code 20
  (Resources Not Exist) is still an empty list.
- **`add_plate()` checks the top-level error before the per-item error.**
- **`_post()` checks the HTTP status** and raises `ViewtronAPIError`.
- **Version-2 posts with no `messageType`** are parsed with the IPC classes
  when `smartType` is in the IPC table. `smartType` is matched without case
  inside a table when that does not change the class. `VEHICLE` in a
  version-2 envelope reaches `VehicleLPR` only when `licensePlateListInfo`
  is present; otherwise the post is unparsed.
- **Chunked HTTP bodies** are read by the server. A chunked POST is never
  treated as a keepalive.
- **LPR event fields.** `direction` (`approach`, `away`, or None; `leave`
  in the post becomes `away`), `confidence` (0–100; `PlateConfidence
  count="9900"` is 99.0), `vehicle_color`, `vehicle_brand`,
  `vehicle_type`, `vehicle_model`, and `plate_list` (`whiteList`,
  `blackList`, `temporaryList`, `strangerList`, or None). Existing
  getters such as `get_plate_group()` are unchanged. The same attributes
  are set on NVR `VehicleLPR` events. NVR `vehicle_*` values come from
  `carAttribute`. A custom NVR group name stays on `get_plate_group()`
  and leaves `plate_list` as None unless the name is one of those four
  lists.
- **Visitor-pass plate arguments.** `add_plate()` still takes
  `plate_number`, `group_id`, and `group` in that order. Optional
  `owner`, `telephone`, `card_number`, `begin_time`, and `end_time`
  follow. `group` also accepts `allow`, `block`, and `temporary`.
  `modify_plate()` accepts `card_number`, `begin_time`, and `end_time`
  after the existing arguments. `get_expiring_plates(days=7)` returns
  plates from `get_all_plates()` whose end time falls in that window.
  Plate dicts include `card_number`.
- **Examples.** `examples/visitor_pass.py` and
  `examples/gate_direction_filter.py`.

### Fixed

- **IPC event timestamps.** `currentTime` is microseconds on current
  firmware (observed on a camera running 5.3.1, API 2.1.0), for example
  `1791408287427999`. Dividing by 1000 once made `fromtimestamp` fail, so
  `get_time_stamp_formatted()` returned the parse-time clock. The value
  is now seconds, milliseconds, or microseconds by magnitude, and the
  camera's event time is returned. The same helper is used for IPC, NVR,
  and traject posts.

`AddLicensePlates` documents `index`, `licensePlateNumber`, and `groupId`
only. The camera assigns begin and end times. Owner, telephone, card
number, and validity are sent with `ModifyLicensePlate` after a successful
add, and only when those arguments are set. Omitting `begin_time` and
`end_time` leaves the camera's assigned window in place. This release does
not send a far-future end date.

`ModifyLicensePlate`'s parameter table lists `carOwner` and `telephone`.
The command description says it updates validity dates, and the add notes
say to use `ModifyLicensePlate` for begin and end, but `beginTime`,
`endTime`, and `cardNumber` are not in that table. `cardNumber` is a
`GetLicensePlates` response field. Those three are sent with
`type="string"` when provided. `licensePlateType` is response-only and is
not sent. The API reference describes `PlateConfidence` as a detection
score and does not state that `count` is hundredths; `count / 100` follows
the scale used by these posts (`9900` is 99.00). Documented IPC direction
values are `approach` and `leave`. These posts also send `away`, which is
normalized to `away` along with `leave`.

The older `GetVehiclePlate` / `AddVehiclePlate` command family is not
implemented. Firmware that does not list `GetLicensePlates`, or whose
read-only `GetLicensePlates` probe returns Invalid Request, raises
`UnsupportedFeature`.

Tested with the [Viewtron LPR-IP4 license plate recognition camera](https://www.cctvcamerapros.com/LPR-Camera-p/lpr-ip4.htm). See the [Python SDK guide](https://videos.cctvcamerapros.com/developer/docs/getting-started/python-sdk/) for setup.

## 1.3.1 — unreleased

### Fixed

- **Crash on empty image elements.** A camera can send an image element with
  attributes but no data, such as `<sourceBase64Data type="string"><![CDATA[]]></sourceBase64Data>`.
  The parser got `None` and crashed with
  `AttributeError: 'NoneType' object has no attribute 'strip'`, and the event
  was dropped. All 11 places that read element text now go through one helper
  (`_xml_text`) that returns an empty string for a missing or empty element:
  - `CommonImagesLocation` (intrusion, zone entry/exit, loitering, illegal
    parking): source image and target image
  - `FaceDetectionImages` (IPC face detection): source image and face crop
  - `VideoMetadata` (IPC VSD): source image and target image
  - `LPR` (IPC plate recognition): overview image, plate number, plate crop,
    and the `sourceDataInfo` overview fallback
  - `APIpost`: alarm type (`smartType`)
- **No false image from an empty element.** An empty element with no
  attributes (`<sourceBase64Data/>`) used to become the literal string
  `"None"`, so `source_image_exists()` returned True and the "image" decoded
  to 3 junk bytes. It is now an empty string and reports no image.
- **`ViewtronServer` survives a bad event.** Parse errors in `do_POST` are now
  caught and logged. Before, one event that failed to parse also closed the
  camera's persistent connection, which could drop the next event.

Behavior change: a missing or empty image is now `""` (and
`source_image_exists()` / `target_image_exists()` return False) instead of a
crash or the string `"None"`. An empty plate number is now `""`.

Thanks to [@jwiemeyer](https://github.com/jwiemeyer) for the report, the
reproduction and the workaround (#1).

### Plate group API (first release that includes these changes)

These changes were merged after 1.3.0 but never published. 1.3.1 is the first
release on PyPI that includes them.

- **Added `get_plate_group()`** on `LPR` (IPC), `VehicleLPR` (NVR v2.0) and
  `APIpostV2`. It returns the raw group value from the camera or NVR, or `""`
  if the plate isn't in the database. IPC cameras use fixed values
  (`"whiteList"`, `"blackList"`, `"temporaryList"`), while NVR groups are
  user-defined names. The Viewtron Home Assistant bridge requires this method.
- **Added `get_car_owner()`** on `VehicleLPR` (NVR v2.0).
- **Removed `is_plate_authorized()`** (from `LPR`, `APIpostV2` and
  `VehicleLPR`). Use `get_plate_group()` and decide in your application what
  each group means, e.g. `event.get_plate_group() == "whiteList"`.
- **Removed `get_vehicle_list_type()`** (from `LPR`). Use `get_plate_group()`,
  which returns the same value, except `""` instead of `None` when the plate
  isn't listed.

## 1.3.0 — 2026-04-09

- `ViewtronServer`, `Traject` event class, image bytes helpers, lazy imports.
