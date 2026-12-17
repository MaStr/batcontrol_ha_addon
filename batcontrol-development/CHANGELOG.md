# Release 0.11.1 - in Development

## What's Changed

### Breaking Changes

- **Peak shaving: `price_limit: -1` no longer disables the price rule** (#522): `-1` was
  documented as the off-value, but the logic treated it as a normal threshold that only happened
  to never match in EUR. In SEK or NOK prices below -1 do occur. Every value is now a real
  threshold. To switch the price rule off, set `price_active: false` or clear `price_limit`.
  **Saved options are kept on update:** if you stored `-1` to disable the price rule, change it
  now. New MQTT switch `peak_shaving/price_active` (HA `switch` entity) to turn the price rule on
  and off at runtime. An unset limit is published as `None` (HA shows *unknown*) instead of
  `-1`, and the HA number for `price_limit` is a text box with limits of +-1000 instead of -1..1.

### Behaviour Changes

- **`max_forecast_hours` defaults to 24 hours** (#527): before, the whole price and solar
  forecast was used (`0` = no limit). A long horizon holds the battery for expensive slots one
  or two days ahead, mostly in winter, and costs standby power the logic does not account for;
  a year simulation upstream finds 16-24 h close to the best value. The add-on now pre-fills
  `24`. **Existing installations keep their stored value** (the old add-on default was `0`):
  set `max_forecast_hours` to `24` to follow the new default, or keep `0` for the unlimited
  horizon.

- **Unreachable MQTT broker: retry, then stop with an error** (#505): if the broker could not be
  reached at startup (e.g. the add-on starts before Mosquitto), batcontrol crashed with a
  traceback on the first attempt - `retry_attempts` and `retry_delay` were never applied. Now the
  connection is retried `retry_attempts` times (at least once) with `retry_delay` seconds in
  between. If the broker stays unreachable or refuses the connection (wrong credentials, TLS),
  batcontrol restores the inverter settings and exits with a clear error message, so Home
  Assistant can restart the add-on. The evcc connection behaves the same with a fixed 5 attempts
  10 s apart. `port`, `retry_attempts` and `retry_delay` must be whole numbers; invalid values
  are rejected with an error naming the key.

- **TLS: no client certificate by default, missing files are named** (#512): the add-on used to
  pre-fill `certfile: /ssl/certs/client.crt` and `keyfile: /ssl/certs/client.key` for `mqtt` and
  `evcc`. Whoever only switched on `tls: true` got mutual TLS with files that do not exist. These
  defaults are gone; `cafile` stays. With `tls: true` batcontrol now checks the configured files
  at startup and stops with an error naming key and path, e.g.
  `mqtt: certfile not found or not a file: /ssl/certs/client.crt` (before: a bare
  `FileNotFoundError`). **Existing installations keep the old values:** if you use `tls: true`
  without a client certificate, clear `certfile` and `keyfile` in the add-on configuration
  (`mqtt` and `evcc`). New optional `ciphers` (OpenSSL cipher string, e.g. `ECDHE+AESGCM`) for
  both sections; the default stays the ssl defaults of Python. The DOCS no longer list
  `tls_version`, which batcontrol never supported.

- **Configuration check for `battery_control` and `battery_control_expert`** (#515): values are
  checked at startup, before anything is written to the inverter. Values outside the expected
  limits are logged as `[Config]` warnings and batcontrol keeps running - e.g. a SoC limit of
  `90` instead of `0.9`, a negative price difference, `round_price_digits` below 0 or
  `production_offset_percent` above 2. Numbers stored as text (`"0.05"`) are accepted and
  converted. `always_allow_discharge_limit` of `0` or below stops the startup, because it
  disables the control logic; the MQTT/HA setter rejects `0` as well. The mode is set by the
  environment variable `BATCONTROL_CONFIG_VALIDATION` (`warn` by default, `strict`); the add-on
  does not offer it as an option and runs in `warn` mode.
  **Add-on schema:** `always_allow_discharge_limit` now accepts 0.01 to 1.00 (was 0 to 1),
  `round_price_digits` 0 or more, `soften_price_difference_on_charging_factor` 1 or more. A
  stored `always_allow_discharge_limit` of `0` is rejected by the Supervisor after the update -
  set it to a real limit, e.g. `0.9`. The other two only exclude values that never worked.

- **Unusable configuration stops before the inverter is touched** (#530, #531): some settings were
  only checked after batcontrol had connected to the inverter. With Fronius Gen24, a typo such as
  `min_grid_charge_soc: 55` instead of `0.55` stopped batcontrol with a traceback and left the
  inverter settings changed. The configuration check is now the first step at startup and also
  covers `time_resolution_minutes`, `timezone`, `peak_shaving`, `inverter` and, if enabled, `mqtt`
  and `evcc` (including the TLS files). All findings are reported at once with the prefix
  `[Config]`; values batcontrol cannot start with are logged as `CRITICAL` with the key name. The
  solar and consumption forecast providers are also set up before the inverter, so a wrong
  provider name or an unreachable Home Assistant no longer leaves the inverter changed.
  Configurations that worked before keep working. Numbers stored as text are now also accepted in
  `peak_shaving` and for the numeric inverter settings (e.g. charge rates, `capacity`, SoC
  limits), and `market_price_refresh_time: "7:05"` is used as `07:05`.

- **Fronius Modbus: charge rates are converted against `WChaMax`** (#519, #496): the inverter's
  charge rate registers are percentages of its own maximum (`WChaMax`), but batcontrol converted
  against `max_grid_charge_rate`. With `max_grid_charge_rate: 5000` and a `WChaMax` of 17920 W, a
  3000 W request became about 10.7 kW. `max_grid_charge_rate` is now only the upper limit of the
  requested rate. **Who is affected:** `fronius-modbus` users whose `max_grid_charge_rate` is
  below the hardware limit - grid charging now uses the intended rate, which is lower than
  before. A warning is logged when `max_grid_charge_rate` is higher than `WChaMax`.

- **Failed inverter restore is logged as error** (#513): if restoring the inverter settings at
  shutdown failed, this was only logged at debug level, and the inverter stayed on batcontrol's
  settings without a hint. It is now an ERROR naming the inverter. Fronius Gen24 attempts every
  restore step (battery config, time-of-use, logout) even if one fails.

- **Fronius Modbus: `revert_seconds` limited to 0..28800** (#556, #541): the inverter accepts its
  revert timer (`InOutWRte_RvrtTms`) only from 0 to 28800 seconds (8 hours) and refused larger
  values with Modbus exception 3. batcontrol accepted them, started fine and then failed every
  force-charge, avoid-discharge and charge-limit command. The value is now checked at startup and
  batcontrol does not start with a value outside 0..28800 or that is no whole number. The add-on
  schema now accepts 0 to 28800. **Saved options are kept on update:** a stored value above 28800
  is rejected by the Supervisor - set it to 28800 or less. The DOCS explain the timer: the
  inverter restarts it with every Modbus message, so it only takes effect when batcontrol stops or
  loses the connection; use `0` (off) or `900` and more.

- **Fronius Modbus: register addresses from the SunSpec model chain** (#539, #538): the addresses
  of the battery-control model 124 were fixed for the SunSpec model type "int + SF". With "float"
  every address moved by 10 registers: batcontrol read a nonsense SoC, and its writes could have
  changed other inverter settings. batcontrol now reads the list of SunSpec models at startup, so
  both model types work without a setting. If the inverter does not offer model 124 with the
  expected length, batcontrol **stops at startup** and lists the models it found; there is no
  fallback address. If the model type is switched while batcontrol runs, nothing is written and the
  log asks for a restart.

- **Fronius Modbus: refused requests no longer end batcontrol** (#558, #542): a Modbus exception of
  the inverter (e.g. "Allow Control" switched off) was handled like a lost connection and
  terminated batcontrol after `outage_tolerance_minutes`, with only `Modbus exception: N` in the
  log. Exception codes 1-4 now skip the cycle without counting as an outage, and the log names the
  code, the register and the likely cause ("Allow Control", or a value the inverter does not
  accept). Busy and gateway codes still count as an outage.

- **Fronius Modbus: grid charging setting is restored** (#562, #543, #547): force charge sets
  `ChaGriSet` to 1, but allow-discharge and shutdown never set it back, so the inverter kept grid
  charging enabled. batcontrol now remembers the value it reads at startup and writes it back with
  the next allow-discharge and at shutdown. If it could not be read before the first force charge,
  it is left alone and a warning is logged once. New: after every mode command batcontrol reads the
  registers back and logs a warning if the inverter did not apply them, e.g. because another tool
  writes the same registers. Log only, control is unchanged.

### New Features

- **Estimated savings and battery price in the dashboard** (#568, #569): two new **experimental**
  lines in the price panel. `EST. SAVINGS 24h` estimates what batcontrol saves over the schedule
  compared with a battery without batcontrol, both by charging from the grid in cheap hours and by
  holding the battery for expensive ones; energy charged or held earlier counts when the plan uses
  it. `BATTERY PRICE` is the mean price per kWh of the energy stored above MIN_SOC, split into
  grid and PV (PV counts as free). Both are rough estimates without conversion losses, feed-in
  tariff or peak shaving benefit, and can be negative. Hover or tap the lines for the notes; an
  amber `*` means that more than 3 % of the last 24 hours are missing, which is normal for the
  first day. Also available as `estimated_savings` in `GET /api/v1/schedule`, `content` in
  `GET /api/v1/battery` and in the matching MCP tools; not published on MQTT. Reporting only, the
  control decisions never use these values. The data is kept in `/data/data/accounting/`.

- **New logic type `default_max_charge`: fill the battery on cheap prices** (#566, closes #112):
  select it with `battery_control.type: default_max_charge`. It works like `default`, except for
  grid charging: as soon as a later hour (sliding window of four 15-minute slots) is on average
  more expensive than the current price by at least the minimum price difference, the battery is
  filled up to `max_charging_from_grid_limit`. Only the prices decide - the consumption and solar
  forecast are not used, so a cheap night before a sunny day also fills the battery from the grid.
  The energy is spread over the cheapest slots before the expensive hour, each at most at
  `max_grid_charge_rate`. If less than `min_recharge_amount` is missing, the battery is held
  instead of being discharged and recharged; above `always_allow_discharge_limit` discharging
  stays allowed. The Decision sensor shows the new reasons
  `GRID_RECHARGE_FILL_UP` and `FILL_UP_LIMIT_HOLD`. `default` stays unchanged and is still the
  recommended type.

- **Schedule preview for the next 24 hours** (#528): the dashboard in the sidebar has a new tile
  **SCHEDULE 24H** - one box per hour (current hour plus 24) with the mode batcontrol is
  expected to choose and the simulated state of charge as a line above. Colours: amber = grid
  charge, red = discharge blocked, turquoise = PV charge limited (e.g. peak shaving), green =
  discharge allowed. Tap or hover an hour for its four quarters. Every 15 minutes batcontrol runs
  its real logic once per upcoming slot, starting from the current SoC, with an ideal battery
  (no losses, within MIN/MAX SoC). The plan ends with the forecast - before the day-ahead prices
  are out usually at midnight; hours with less than 4 h of forecast left are dimmed. Active
  interventions (mode set via API, evcc discharge block, grid charge lock) are ignored and named
  in a note. The preview never changes what batcontrol does and does not talk to the inverter.
  Also available as REST `GET /api/v1/schedule` and MCP tool `batcontrol_get_schedule`; not
  published on MQTT.

- **Currency for all prices** (#523): new option `utility.currency` (ISO 4217, default `EUR`),
  e.g. `SEK` or `NOK` for Tibber users. It is a label only, prices are never converted. The
  dashboard, the API (`unit` = `<currency>/kWh`, `currency` in `/config` and `/current`) and the
  HA entities `Peak Shaving Price Limit`, `Min Price Difference` and `Min Dynamic Price
  Difference` use it. These three HA entities no longer have `device_class: monetary`, because
  Home Assistant does not accept a unit like `EUR/kWh` for it. The add-on schema accepts three
  letters; batcontrol upper-cases the value.

- **MQTT inverter: HA sensor for the charge limit** (#507): new diagnostic sensor "MQTT Inverter
  N Command Limit Battery Charge Rate" for `command/limit_battery_charge_rate`. The MQTT
  inverter docs now describe the `limit_battery_charge` mode (mode 8, used by peak shaving) and
  its rate topic. **If you run your own MQTT inverter bridge:** handle `limit_battery_charge`,
  otherwise the bridge stays in the previous mode and peak shaving has no effect.

### Bug Fixes

- **Fronius Gen24: no more assumed 99 % SoC** (#570): if the inverter kept refusing the SoC
  request, batcontrol carried on with a made-up value of 99 % and made its decisions on it. The
  cycle is now skipped, like with a lost connection.

- **MQTT inverter: SoC updates resume after a broker reconnect** (#503): after a broker restart
  or network drop the status topics were not subscribed again, so the inverter never received
  SoC or capacity updates until batcontrol was restarted.

- **MQTT inverter: a missing SoC no longer blocks every cycle for 3 minutes** (#506): batcontrol
  now waits for the first SoC only during the first 180 s after start. Later a missing or stale
  SoC skips the cycle at once; after `outage_tolerance_minutes` the outage handling applies. Set
  `cache_ttl` above the publish interval of your bridge.

- **Fronius: settings backups per inverter in the data directory** (#504): the original
  time-of-use schedule and battery settings were backed up to shared files in `config/`. With
  two Fronius inverters only the first one was backed up, and the second one kept batcontrol's
  rules after shutdown. The backups are now stored per inverter in `/data/data/fronius/`. The old
  `config/timeofuse_config.json` and `config/battery_config.json` are no longer read and can be
  deleted. Two Fronius entries with the same address and an entry without address are rejected
  at startup.

- **MQTT: `peak_shaving/charge_limit` is published when peak shaving is off** (#508): the topic
  was only updated while peak shaving was enabled, so after switching it off the HA entity kept
  the last limit. It now sends `-1`, like the REST API.

- **Fallback load profile works again** (#509): without a `load_profile` (or with an empty one)
  the consumption forecast looked for a file that did not exist and batcontrol stopped with an
  error. The fallback profile now ships inside the package. An empty `load_profile` is treated
  like a missing one.

- **External commands no longer race the control cycle** (#514): MQTT `/set` commands, evcc
  callbacks and the control cycle now run one after another under a lock. Before, an evcc
  discharge block arriving during a cycle could be overwritten, and the battery discharged
  despite the block for up to 3 minutes. MQTT `/set` commands are now applied a moment after
  they arrive.

- **15-minute resolution: PV forecast keeps its energy** (#520): with
  `time_resolution_minutes: 15` and an hourly (or 30-minute) solar provider, the hourly values
  were split into quarters that summed up too high and shifted the PV curve by about half an
  hour. Each hour is now split so its energy stays exactly the same.

- **Invalid forecast values are no longer used** (#529): a NaN or infinite value in the price, solar
  or consumption forecast went into the logic unnoticed, and expensive hours could be missed. It
  is now handled like a missing forecast: batcontrol keeps the current mode at first and then
  falls back to allowing discharge. The log names the forecast and the affected slots.

- **Peak shaving: PV charge limit before the cheap window was too low** (#529): the price rule
  counted the current slot in full, even if only a few minutes of it were left, so the allowed
  energy was not used up. The current slot now counts with its remaining time. Example with
  60-minute slots, 2000 Wh allowed and the cheap window starting after the next slot: at 12:45
  the limit is 1600 W instead of 1000 W.

- **evcc: discharge block ends when evcc stops confirming it** (#535, #534): a block set by
  `charging: true` was only lifted by `charging: false` or by evcc going `offline`. If evcc
  disappeared without an `offline` (e.g. the broker went down at the same time) or batcontrol
  had missed the `online`, the battery stayed blocked until a restart. evcc repeats `charging`
  and `connected` on every loadpoint update (every 30 s per loadpoint with the default evcc
  `interval`); a `true` that is not repeated for **10 minutes** is now ignored, so the block ends
  10 to 13 minutes after the last update and the original limits are restored. An outdated
  `connected` no longer suspends peak shaving forever, and `offline` lifts the block even without
  a previous `online`. The next `true` sets the block again. **Note:** evcc `interval` x number of
  active loadpoints (heat pumps included) has to stay well below 10 minutes. An error while
  handling an evcc message no longer stops the evcc connection, and the `bufferSoc` limit is set
  even if setting the block fails.

- **Inverter settings are restored on any startup failure** (#532, #533): only a failed MQTT or
  evcc broker connection restored the inverter. Any other error after the inverter was set up,
  e.g. a connection lost while reading the capacity, left grid charging enabled. batcontrol now
  restores the inverter settings whenever the startup fails, also when the add-on is stopped
  while it waits for the broker. Fronius Gen24: if enabling grid charging was applied but the
  reply was lost, the settings are restored as well, and the reason is logged. A stop during
  startup is logged as info, not as an error.

- **REST API and MCP: every error uses the documented envelope** (#521): errors under
  `/api/v1/` and on `/mcp` now always answer as `{"ok": false, "timestamp", "error", "detail"}`,
  with the codes `unauthorized` (401), `not_found` (404), `method_not_allowed` (405) and
  `invalid_query` (422). Before, a wrong token, an unknown path or an invalid parameter returned
  a bare `{"detail": ...}`. **Relevant if you query the API from a script** and parse error
  bodies. The sidebar dashboard now tells a proxy/ingress error apart from "no data yet", where
  it used to show an empty page.

- **Fronius Modbus: "not available" values and scale factors** (#559, #544, #545, #546): registers
  the inverter marks as "not available" were used as numbers, e.g. a SoC of 655.35 %. A missing SoC
  now skips the cycle (no outage), other values are reported as unknown. A model 124 whose
  `WChaMax` is "not supported" (e.g. inverters without battery) is rejected at startup with a
  clear message. `MinRsvPct` is scaled with its own scale factor, and charge rates are written with
  the scale factor the inverter reports instead of a fixed -2 (a warning is logged if it differs).

- **Fronius Modbus: grid status in 60 Hz grids and after a layout change** (#560, #549, #551):
  `backup_mode_safety_enabled` only knew 50 Hz grids. It now detects 50 Hz and 60 Hz without a
  setting; the first on-grid reading of the meter fixes the nominal frequency. After a switch of
  the SunSpec model type the grid status is read from the new register layout before batcontrol
  decides between the restrictive mode and allow-discharge.

### Documentation

- **Own `batcontrol_config.yaml`** (add-on docs): the add-on can run with a complete
  configuration file in `/addon_configs/HEXCODE_batcontrol/batcontrol_config.yaml`. If that
  file exists, **all settings in the add-on UI are ignored**. This behaviour existed before, but
  was undocumented. The DOCS now describe it, including what to keep for the sidebar panel and
  how to return to the UI options.

- **Fronius Modbus setup** (#561): the advice to disable Modbus before starting batcontrol only
  applies to `fronius_gen24`. With `fronius-modbus`, keep Modbus TCP ("TCP Server" and "Allow
  Control") enabled and stop other tools that write the battery-control registers. The add-on DOCS
  describe this and the revert timer.

### Technical Updates

- Dashboard footer has a link to voluntarily support the project (#572).
- Dashboard dependencies and build tooling updated (fonts, vite, eslint, jsdom) (#563, #564).
- Dashboard build tooling updated (vite, eslint, swagger-ui and others) (#502).
- Add-on: removed the unused copy of `default_load_profile.csv` from the Dockerfile.
- MQTT: paho-mqtt callback API v2, dependency `paho-mqtt>=2.2,<3` (#511). If the broker refuses
  the connection, the reason is now logged.
- Logging: with `log_everything: false` the chatty loggers `mcp` (one line per MCP request) and
  `sse_starlette.sse` are now also limited to warnings (#528).
- Dashboard dependencies updated (vue, build tooling, security fixes for cross-spawn, glob and
  minimatch) (#517, #518, #524, #525, #526).
- Dashboard dependencies updated (vue, vite, @vitejs/plugin-vue, eslint-plugin-vue) (#536, #537).
- Dashboard build tooling: security fix for minimatch (development only) (#553).
- The control loop parses `battery_control`, `battery_control_expert` and `peak_shaving` with the
  same code as the new evcc optimizer; no change in behaviour (#557).
- Upstream ships an experimental evcc optimizer API as a separate program and container image
  (#540). It is **not** part of this add-on and is not started by it.

# Release 0.11.0 - Released on 17.11.2026

## What's Changed

### Behaviour Changes

- **SoC limits are real states of charge** (#493): `always_allow_discharge_limit`,
  `max_charging_from_grid_limit` and `min_grid_charge_soc` used to be ratios of the capacity
  reduced by the inverter's `max_soc`. They now refer to the capacity at 100 % SoC.
  **Who is affected:** everyone with `max_soc` below 100 %. Nothing changes at `max_soc` 100 %.
  **What you see:** with `max_soc` 95 % and a grid charge limit of 0.80 the battery used to stop
  at 76 % SoC, now it stops at 80 %. **To keep the old stop points**, multiply your old values by
  `max_soc` (0.80 x 0.95 = 0.76). A grid charge limit above `max_soc` ends at `max_soc`.

- **`max_grid_charge_rate` is required** (#495, #498): the value depends on your inverter, so the
  option must be set. The add-on still pre-fills 5000 W as a suggestion - check that it matches
  your inverter. A missing key used to crash at startup with `KeyError: 'max_charge_rate'`; now
  batcontrol stops with an error that names the inverter (index and type), also with several
  inverters. `0`, a negative value or a non-finite value (`.nan`, `.inf`) is rejected. The
  add-on schema marks the option as required and accepts only values of at least 1 W.
  Installations that already have a value stored are not affected. The old key
  `max_charge_rate` is still accepted in a hand-written `batcontrol_config.yaml`.

### New Features

- **`max_forecast_hours` limits the forecast horizon** (#494): providers such as
  energyforecast.de predict prices for up to 96 hours, but prices beyond the day-ahead auction
  are only a prediction and the solar forecast gets weaker every day, while the logic reserves
  energy and charges from the grid for demand that is days away. `battery_control_expert.
  max_forecast_hours` cuts the horizon so that logic, MQTT, REST API and dashboard end at the
  same slot. Default `0` = unlimited; the limit is reported in `/api/v1/config`.

### Bug Fixes

- **Fronius: http -> https redirect no longer breaks the connection**: some Fronius firmware
  occasionally redirects http requests to https. The redirect was followed and failed on the
  inverter's self-signed certificate, so the request was retried three times with a 60 s pause
  each and never succeeded. On a redirect to https batcontrol now switches to https for all
  following requests and resends the same request without certificate verification. Other
  redirects are not followed. No configuration change needed.

- **Price rule: negative free capacity counts as a full battery**: if the inverter reports a SoC
  above `max_soc`, the free capacity becomes negative. Inside the cheap-price window the price
  rule then returned a negative limit that was dropped as "no limit", so PV charging stayed
  unrestricted although the battery was full. The free capacity is now floored at 0 and PV
  charging is blocked (0 W), like the time rule does.

- **Price rule: PV charge limit no longer too low inside the cheap window**: the free capacity
  was divided by all cheap slots. It is now spread over the cheap slots that actually have a PV
  surplus, the current slot counting with its remaining time.

- **Grid recharge never exceeds the free capacity**: the minimum recharge amount
  (`min_recharge_amount`) is now added before the cap to the free capacity, so the amount can no
  longer exceed it by up to `min_recharge_amount`.

- **Price based peak shaving compares prices again**: with prices given as a dict the rule
  compared slot indices instead of prices.

- **Peak shaving MQTT setters validate**: `enabled` and `allow_full_battery_after` now replace the
  config object, so the validation runs.

- **Control loop survives forecast gaps and logic errors**: a missing slot in the price,
  production or consumption forecast is handled like a failed fetch instead of ending the
  process. An exception in the logic is logged with its traceback and the cycle falls back to
  allow discharging. Error messages for `time_resolution_minutes` and a missing/invalid timezone
  are now readable.

### Enhancements

- **Grid charging is deferred only to slots that can deliver it**: on a price plateau (e.g.
  static tariff zones) the whole demand used to be deferred to the last cheap slot; with
  15-minute slots that slot was capped at `max_grid_charge_rate` and the expensive block started
  with too little energy. Batcontrol now charges the part of the demand that the following
  cheaper or equally cheap slots cannot deliver at that rate (decision reason
  `GRID_RECHARGE_CHEAPER_SLOTS_INSUFFICIENT`).

- **Discharge reserve for demand behind a too short cheaper slot** (#483): a single cheap
  15-minute slot recharges only about 1.1 kWh at 5 kW, yet discharging was allowed although the
  expensive block behind it could not be covered. The reserve now also contains the demand that
  the cheaper slots cannot recharge, limited to the room left in the battery. The grid recharge
  rule uses the same limit, so it no longer charges at the current price when later cheaper
  slots would fill the battery anyway.

- **PV charging below 500 W is blocked instead of raised to 500 W** (peak shaving, time and
  price rule): with a small free capacity the 500 W minimum defeated the ramp (e.g. 2000 Wh free,
  8 h to target: 55 W computed, battery full after 4 h). Such a limit is now applied as 0 W and
  released once the computed value reaches 500 W. The `solar_cap` rule still raises to 500 W.

- **Grid charge window tolerates a marginally more expensive slot** (#490): with
  `spread_grid_charge_over_charge_window` the charging window used to end at the first slot that
  was more expensive than the current one, even by only 0.1 ct. On nearly flat price curves the
  recalculated charge rate then jumped to `max_grid_charge_rate` for the rest of the block. The
  window now also contains following slots that are at most the soften margin
  (`min_price_difference / soften_price_difference_on_charging_factor`) more expensive than the
  current slot. No new option; it only applies with `soften_price_difference_on_charging`
  enabled, as before.

- **Production window ends below 50 W**: the price and `solar_cap` rule ended the window only at
  exactly 0 Wh, so tiny nightly values from a forecast provider extended it into the next day
  and a cheap slot of tomorrow blocked PV charging today.

- **`battery_control_expert` values are validated at startup**: an invalid value such as
  `soften_price_difference_on_charging_factor: 0` now stops the start with an error naming key
  and value instead of a `ZeroDivisionError` later. Boolean strings like `"false"` are parsed
  correctly.

- **Clearer explanation when the battery room limits the grid recharge**: the decision reason
  `GRID_RECHARGE_CHEAPER_SLOTS_INSUFFICIENT` now also names the room left in the battery behind
  the cheaper slots (`battery_room_behind_cheaper_slots`) when that room limits the amount, so the
  numbers in the Decision sensor add up. The charge decisions themselves are unchanged.

- **Peak shaving time rule plans with the PV forecast**: the counter-linear ramp towards
  `allow_full_battery_after` spread the free capacity over the slots by time alone. With PV
  already declining before the target hour the last slot delivered less than its share and the
  battery was not full in time. A slot is now planned with no more than its forecast surplus;
  the rest is moved to the other slots. With enough surplus in every slot the ramp is unchanged.

- **One timestamp per control cycle**: core, logic and the providers read the clock separately,
  so around a slot boundary slot 0 could mean different intervals for prices, forecasts and the
  scaling of the elapsed time. Each cycle now uses a single timestamp. A naive datetime as
  evaluation time is rejected.

- **Grid charge limit stays as requested**: lowering `always_allow_discharge_limit` for a while
  (MQTT) overwrote `max_charging_from_grid_limit` and left it lowered until restart. The
  requested value is now kept and the limit in effect is derived from it; MQTT and REST publish
  the limit in effect. A value above the discharge limit is accepted instead of dropped.

### Configuration Changes

- **New optional option `battery_control_expert.max_forecast_hours`** (default `0` = no limit),
  see above.
- **`inverter.max_grid_charge_rate` is now required** and must be at least 1 W (#495, #498), see
  above.
- **Default `max_charging_from_grid_limit` is now `0.80`** (was `0.89` in the add-on defaults),
  matching the upstream default and documentation. Existing installations keep their stored
  value; only new installations and the documentation change.

### Documentation

- Upstream docs corrected after a logic review (default `max_charging_from_grid_limit`, slot
  sizes, peak shaving, price difference calculation, `min_recharge_amount`, MQTT keys).

### Technical Updates

- **Python 3.15**: the Docker image of upstream batcontrol moves to `python:3.15-alpine`;
  supported range is now Python 3.11 - 3.15.
- Dashboard build tooling and runtime dependency bumps (vue, vite, vitest, jsdom, eslint,
  swagger-ui-dist).

# Release 0.10.1 - Released on 29.10.2026

## What's Changed

### Bug Fixes

- **HomeAssistant consumption forecast: no more fallback to "Allow Discharging"** (#476): the
  consumption forecast from HomeAssistant covers at most 48 hours, while the price and solar
  forecasts can reach further (about 52 hours in the logs). If the consumption forecast was more
  than three slots short, batcontrol aborted the evaluation with `Not enough consumption forecast
  data available, requested 210, got 191` and set the inverter to the default mode (Allow
  Discharging) until the horizons matched again. A consumption forecast that is shorter than
  requested now simply shortens the forecast horizon - exactly as it already did for prices and
  solar. Only a completely empty consumption forecast is still an error.

# Release 0.10.0 - Released on 28.10.2026

## What's Changed

### Breaking Changes

- **One name per thing: `api_token` and `url`** (#451): batcontrol used three spellings for a
  credential (`apikey`, `apitoken`, `api`) and two for an endpoint (`url`, `base_url`),
  depending on the section. A user who put a long-lived access token into `apikey` of a
  HomeAssistant solar installation got no error - just `expected str at 'access_token'. Got None`
  at startup, because the right value sat in the wrong key. From now on the credential is always
  `api_token` and the endpoint is always `url`.

  **What you have to do:** rename these options in your add-on configuration before updating,
  or right after the update - the add-on does not start while an option it no longer knows is
  stored:

  | old option | new option | section |
  |---|---|---|
  | `apikey` | `api_token` | `utility`, `pvinstallations` |
  | `apitoken` | `api_token` | `consumption_forecast` |
  | `base_url` | `url` | `pvinstallations`, `consumption_forecast` |

  batcontrol itself (Docker, pip, own `batcontrol_config.yaml`) still reads the old spellings and
  logs a deprecation warning instead, so a hand-written configuration keeps working.
  All `api_token` fields are now masked in the UI.

- **`peak_shaving.mode` removed** (#443, completes #418): the deprecated `peak_shaving.mode`
  parameter is no longer accepted - a configuration that still contains it is **rejected at
  startup** with a migration hint, instead of being mapped onto the rule switches with a
  deprecation warning as in 0.9.x. The option has been removed from the add-on's `options:` and
  `schema:`, so it can no longer be set from the HA UI. Migration, if you still had it set:
  `time` -> `time_active: true` + `price_active: false`, `price` -> `price_active: true` +
  `time_active: false`, `combined` -> both `true`. The `peak_shaving/mode` MQTT topic and its
  Home Assistant select entity are gone as well; the retained discovery config is cleared, so the
  stale entity disappears from HA on its own. Runtime control via MQTT keeps `enabled`,
  `allow_full_battery_after` and `price_limit`.

### New Features

- **A dashboard in the sidebar, and a read-only API behind it** (#457): the add-on now has a
  **Batcontrol** entry in the Home Assistant sidebar showing what batcontrol is doing and why -
  the current decision with its full trace, a hundred-cell state-of-charge grid in the style of
  the old defragmenter, and the price forecast with the cheapest and most expensive hours. It is
  served through ingress, so Home Assistant authenticates it and nothing has to be published.

  Behind it sits a read-only HTTP API (`/api/v1`) with its own OpenAPI documentation, and
  optionally an MCP server (`/mcp`) that lets an AI assistant answer questions like *"why is the
  battery not discharging right now?"*. Both are **read-only by design**: there is no way to set
  a mode, a charge rate or a parameter through them - overrides stay on MQTT, where Home
  Assistant can gate them behind its own automations.

  Configured under the new `api:` option block. It is **enabled by default** in this add-on,
  because the sidebar panel needs it; set `enabled: false` to turn the whole thing off. Leave
  `host` at `0.0.0.0` - ingress connects from the supervisor, and `127.0.0.1` makes the panel
  unreachable. To reach the API from outside Home Assistant, map port 8080 in the add-on's
  network settings and set `auth_token` first: a mapped port bypasses Home Assistant's
  authentication.

  See https://mastr.github.io/batcontrol-dev/features/dashboard/ and
  https://mastr.github.io/batcontrol-dev/integrations/rest-api/.

- **Every MQTT value is also available via REST and MCP** (#464): some values - the effective
  minimum grid charge SoC, the solar surplus, the peak shaving state and more - were only
  computed when MQTT was enabled. They are now computed once per cycle and read alike by MQTT,
  the REST API and the MCP server, so the API delivers the full picture with MQTT turned off.
  New endpoints `/price/status` (24 h price statistics), `/solar`, `/peak-shaving`, `/inverters`
  and `/inverter/{id}`, each with a matching MCP tool; `/battery` additionally reports the gross
  capacity, the effective reservation and the always-allow-discharge limit in Wh, and `/config`
  lists parameters changed at runtime (via MQTT, evcc or the grid charge lock) next to their
  configured value. **Two new MQTT topics** with Home Assistant auto-discovery:
  `gross_energy_capacity` and `reserved_energy_capacity_effective` - they show up as new
  sensors on their own. The inverter SoC is now read once per cycle instead of up to four times.
  See https://mastr.github.io/batcontrol-dev/integrations/rest-api/.

- **New logo, also on the home screen** (#466): the add-on icon and logo are replaced by the
  batcontrol bat battery - an upright battery with bat wings, neon green on black - the same
  logo the dashboard uses. Adding the dashboard to a phone's home screen now shows that icon
  instead of a plain "B" (apple-touch-icon and a web app manifest, both working under ingress).
  The stable add-on gets the new icon and logo as well.

- **Forecasts and prices survive a restart** (#423): all solar forecast providers
  and the API tariff providers (awattar, tibber, energyforecast, evcc) now save their latest raw
  response to a shared data directory. After a restart, or an add-on update, batcontrol loads
  that response and uses it as a fallback when the first refresh fails - for example because the
  internet is not up yet or the provider rate-limits you. The original fetch time is kept, so
  the normal 12-hour lifetime (`cache_ttl_hours` for the HomeAssistant solar provider) is never
  extended by a restart. In the add-on the directory is `/data/data` inside Home Assistant's
  persistent volume, passed to batcontrol via the new `--data-dir` option by the add-on
  entrypoint. **No configuration change is needed** - `options:` and `schema:` are unaffected.
  The cache contains raw provider responses, which may include installation or household data;
  files are written with owner-only permissions. If you change a site's geometry, a forecast
  sensor or your tariff account and the old response no longer fits, clear the cache: stop the
  add-on and delete the `cache` folder inside the add-on's persistent data volume (the add-on
  UI has no startup arguments, so batcontrol's `--clear-cache` flag is not reachable from it).
  Forecast.Solar already used a restart cache next to the configuration file in an earlier
  development build; it now uses the shared directory too. Local CSV load profiles and the
  dynamic network fee fetcher are not cached. See
  https://mastr.github.io/batcontrol-dev/getting-started/installation/#application-data-and-provider-caches.

- **New Home Assistant "Decision" sensor - why did batcontrol do this?**: batcontrol now records
  a structured *decision trace* for every control cycle - the ordered list of rules it evaluated,
  each with a stable reason code, the numbers behind it, and which one was decisive - and
  publishes it over MQTT as a new auto-discovered `Decision` sensor. The sensor state is the
  resulting mode with its plain-language reason; the full trace is attached as sensor attributes,
  so the HA UI or an automation can show *why* the battery is charging instead of only *that* it
  is. The last 200 traces are kept in memory, and a new event is published on every mode change
  or when the mode's value moves by 25% or more. Nothing to configure - the sensor appears
  automatically when `mqtt` is enabled. See
  https://mastr.github.io/batcontrol-dev/features/decision-sensor/ for how to read it.

### Enhancements

- **Solar forecast: the matching `pvinstallations` entry is used** (#451): batcontrol read the
  connection details of the HomeAssistant Solar Forecast ML provider only from the *first*
  `pvinstallations` entry, so a correctly filled second entry was silently ignored. It now picks
  the entry with a matching `type`, or the one carrying `entity_id`. A missing `api_token` or
  `entity_id` is reported as a configuration error naming the key, before any connection to
  HomeAssistant is attempted.
- **`cache_ttl_hours` works for the solar forecast** (#451): the option was documented for
  `homeassistant-solar-forecast-ml` since it was introduced, but nothing ever read it - the cache
  always ran with its default of 12 hours. It is now applied. The default is unchanged, so
  existing setups behave exactly as before; the add-on comment and docs said 24.0 and were wrong.

- **Peak shaving now works with every logic type** (#445): peak shaving and the solar-cap rule
  moved from the `next` logic into the default logic, so there is a single code path.
  `battery_control.type: next` keeps working unchanged - it is now a silent alias for `default`.
  **Behavior change, please read if you use peak shaving:** up to 0.10.0 the peak shaving options
  only took effect with `type: next` and were documented as having no effect otherwise. The add-on
  UI exposes the `peak_shaving` options independently of the logic type, so an add-on
  installation may well carry `peak_shaving.enabled: true` from a time when it did nothing - and
  that setting now becomes active. batcontrol logs a one-time `Peak shaving is ENABLED ...` line
  at startup so the activation is announced rather than silent; check the add-on log after
  updating and set `peak_shaving.enabled: false` if you do not want it. Details:
  https://mastr.github.io/batcontrol-dev/features/peak-shaving/

### Bug Fixes

- **Inverter outages are bounded, Modbus connections recover**: the outage window of the
  resilient inverter wrapper (`outage_tolerance_minutes`) is now measured with a monotonic clock,
  so clock synchronization or a manual change of the system time can no longer stretch or shorten
  it. It is only cleared when every failed operation succeeds again - previously an unrelated
  successful call (for example a local capacity lookup) could hide a persistent failed SoC read or
  a failing write command, and the outage was never escalated. An accepted mode command supersedes
  earlier failed mode commands, so a newly calculated decision recovers from a failed force-charge
  without replaying the old command. A failure exactly at the limit is still tolerated; beyond it
  batcontrol exits with an error. For `fronius-modbus`, an operation now makes at most one
  reconnect and one retry after a socket timeout (5 s), connection error or remote close; if that
  fails, the connection is closed and the next control cycle opens a new one. Modbus exception
  responses are not retried. Relevant if you use the resilient wrapper (enabled by default) -
  especially with a Fronius Modbus inverter. No configuration changes. See
  https://mastr.github.io/batcontrol-dev/configuration/inverter-configuration/.

- **Credentials no longer end up in the log** (#453, two code scanning findings of severity
  "high"): the Fronius inverter's digest `Authorization` header - derived from the inverter
  password and replayable for as long as the server nonce is valid - was written to the log in
  clear text by the auth debug logger, and again through the `RuntimeError` raised for a failed
  request. forecast.solar takes the API key as the first path segment of the request URL, so the
  rate-limit and error branches logged response bodies and header dumps that echoed the key back.
  Credential header values are now shortened to their first and last three characters (six
  characters or less are masked completely), and the API key is replaced by that masked form in
  everything logged from a forecast.solar response, which keeps the provider's own message
  readable. The nonce, cnonce and nc values needed to debug digest auth are still logged in full.
  Relevant for everyone who attaches `/data/batcontrol.log` to an issue; no configuration changes.

- **Decision sensor: current numbers and clearer texts** (#450): the `Decision` sensor kept the
  trace of the last *mode change*, so the numbers in its text (e.g. the usable energy behind
  `Discharge Allowed`) could be hours old, and a new reason for the same mode never appeared at
  all. The sensor is now also updated when the decisive reason changes, and otherwise refreshed
  every 15 minutes, so its text is at most 15 minutes old. A refresh does not count as a status
  change. The texts were reworked as well: `Avoid Discharge` now explains both why the battery is
  held (usable energy vs. reserve) and why it is not topped up from the grid; a charge rate capped
  by `max_grid_charge_rate` / `max_pv_charge_rate` / `min_pv_charge_rate` is appended in brackets
  instead of replacing the actual reason; and the explanations for the always-allow level, peak
  shaving (now naming the active rule), the solar feed-in limit, the safe-mode fallbacks, the
  external unblock and the grid charge lock were reworded.
  See https://mastr.github.io/batcontrol-dev/features/decision-sensor/

- **15-minute resolution: four times too many HomeAssistant history requests** (#447, fixes #446):
  with `time_resolution_minutes: 15` the consumption forecast horizon was handed to the providers
  as hours although it was counted in slots, so the horizon was 4x too long and the
  `homeassistant-api` consumption provider issued roughly four times the needed
  `recorder/statistics_during_period` requests on a cold cache. The forecast values themselves were
  correct - the only symptoms were avoidable load on HomeAssistant and a slower startup. The
  request is now resolution-neutral, the slots already elapsed in the current hour are included so
  the full horizon is really delivered, and the horizon is capped at 48 hours in all code paths.
  Only relevant for `consumption_forecast.type: homeassistant-api`; CSV profiles are unaffected.

- **Telegraf/InfluxDB: full decision text instead of a single word** (#449): for users who pipe the
  batcontrol MQTT topics into InfluxDB with the upstream `config/telegraf.sample.conf`, the new
  `/decision` topic was picked up by the catch-all `house/batcontrol/+` input, whose `value` parser
  keeps only the last whitespace-separated token - `"Charge from Grid 1250 W - usable energy is
  below the reserve"` arrived as `decision="reserve"`. The sample config now excludes the topic
  from the catch-all and adds a dedicated consumer that stores the whole sentence as measurement
  `batcontrol-decision`, plus a commented-out consumer for `/decision/attributes`. The MQTT payload
  itself was always correct, so the HA sensor and other consumers were never affected.

### Technical Updates

- **Load profile generator in the documentation**: upstream added a browser-based tool that
  turns a detailed Fronius Solar.web XLSX export into a `load_profile.csv` locally (optional
  wallbox removal and smoothing, gap handling, plausibility checks, suggested
  `annual_consumption`). Documentation only, no add-on change - the resulting file goes to
  `/addon_configs/HEXCODE_batcontrol/load_profile.csv` as before. See the consumption forecast
  page of the documentation.

- **Python 3.14, minimum raised to 3.11** (#444): the add-on base image moves from
  `base-python:3.13-alpine3.23` to `base-python:3.14-alpine3.23` (Python 3.14.7), matching
  upstream batcontrol, whose Docker image now ships Python 3.14. Upstream also raised its
  supported range to Python 3.11 - 3.14: Python 3.9 has been end of life since 2025-10-31 and
  3.10 reaches it on 2026-10-31. No configuration changes - `options:` and `schema:` are
  unaffected.

- **Add-on image build restructured for the dashboard**: the Dockerfile now fetches the upstream
  source once in a separate `alpine:3.24` stage and builds the dashboard in a dedicated
  `node:26-alpine` stage. Both run natively on the build host instead of once per architecture
  under emulation, which keeps the multi-arch build fast. The build fails if the wheel comes out
  without the dashboard, rather than shipping an image that shows a hint page in the sidebar.
  The image exposes port 8080 (unmapped by default) and ships the licenses of the fonts bundled
  with the dashboard. Dependabot now tracks the pinned base images of the development add-on.

- **Upstream reference config slimmed down** (#448): upstream trimmed the comments in
  `config/batcontrol_config_dummy.yaml` (359 -> 242 lines) and moved the explanations into the
  documentation. No parameter was added, removed or changed its value, so the add-on's `options:`
  and `schema:` are untouched - the add-on takes its configuration from the HA UI, not from that
  file. Listed only so the upstream change is traceable here.

- **ASCII art startup banner** (#442): batcontrol logs an eyecatcher once at startup -
  `BATCONTROL` in block letters, the catch phrase "riding your power prices" and the running
  package version. Handy when scrolling the add-on log: it marks exactly where a restart happened
  and which version came up.

# Release 0.9.1 - Released on 06.10.2026

## What's Changed

### Enhancements

- **evcc: Support `minpv` and `smart` PV-Surplus Charging Modes** (#430): Peak shaving is now
  correctly bypassed when an evcc loadpoint reports mode `minpv` or `smart`, not just `pv`.
  Previously only the `pv` mode was recognized as "EV absorbing PV surplus", so peak shaving
  could still cap solar production while the EV charger was already soaking up the surplus in
  `minpv`/`smart` mode.

- **Spread Grid Charging Over the Charging Window** (#431): New expert option
  `battery_control_expert.spread_grid_charge_over_charge_window` (default `true`). With
  `soften_price_difference_on_charging` enabled, the recharge energy is now spread over all
  directly following slots that have a price lower than or equal to the current price, instead
  of being crammed into the current slot only. **Behavior change:** with 15-minute price slots
  this previously requested a very high charge rate and filled the battery long before the
  cheap block ended; with the new default, charging is spread out and the battery reaches full
  charge only at the end of the cheap block. Set the option to `false` to restore the previous,
  single-slot charging behaviour.

- **SIGHUP: Provider Refresh Now Happens at the Next Evaluation Interval** (#434): Sending
  `SIGHUP` to a running batcontrol process still re-reads the consumption forecast load profile
  CSV and recalculates the scaling factor, without a restart. **Behavior change:** previously
  the signal woke the running sleep immediately and refreshed all providers (solar forecast,
  dynamic tariff, consumption forecast) right away; now the handler only logs the request and
  sets a flag, and the refresh happens at the start of the next control loop interval (every 3
  minutes) instead, so the running evaluation loop is never interrupted. This can delay the
  refresh by up to 3 minutes compared to before.

- **Several Inverters as One Aggregated Battery** (#436): upstream batcontrol can now drive
  several inverters/batteries as one large battery — capacities and energies are summed, the SoC
  is the capacity-weighted average, and a charge rate is split over the inverters proportional to
  their free capacity (capped by each `max_grid_charge_rate`, with a per-inverter
  `min_charge_rate` floor of 500 W so a small rate feeds few inverters properly instead of all of
  them uselessly). **Not available in this add-on:** it is configured as a *list* under
  `inverter:`, which the Home Assistant add-on options/schema UI cannot express, so the add-on
  keeps exactly one inverter. Use a YAML config (Docker/Compose/local Python) if you need it, see
  https://mastr.github.io/batcontrol-dev/configuration/multiple-inverters/. For single-inverter
  setups — which is every add-on installation — behaviour is unchanged.

- **New option `mqtt.client_id`** (#438): the MQTT client identifier can now be set explicitly
  (optional, default `batcontrol`). Only needed when several batcontrol instances share one
  broker — two instances with the same client ID make the broker disconnect each other in a
  loop. The option is commented out in the configuration; leave it that way unless you run more
  than one instance. It must not be left empty, an empty value aborts the start with a clear
  error.

### Bug Fixes

- **MQTT Inverter: `cache_ttl` Was Silently Ignored** (#427): The inverter factory built the
  MQTT inverter's config dict key by key but never forwarded `cache_ttl`, so `MqttInverter`
  always fell back to its 120s default regardless of what was configured. Users whose MQTT
  bridge publishes SoC less often than every 120s were hitting a stale-cache timeout the option
  exists to prevent. An explicit `cache_ttl: null` still falls back to the 120s default, same as
  an absent key.

- **`battery_control_expert.charge_rate_multiplier` Now Actually Takes Effect** (#426, closes
  #424): The documented `battery_control_expert.charge_rate_multiplier` key was set on the logic
  instance but never read back — the charge rate calculation silently used the undocumented
  `battery_control.charge_rate_multiplier` instead. If you already set
  `battery_control_expert.charge_rate_multiplier` in your config expecting it to change the
  charge rate, it will now actually do so (default `1.1`, a 10% increase over the previous
  hard-coded behaviour). The old `battery_control.charge_rate_multiplier` location still works
  as a deprecated fallback with a one-time startup warning; `battery_control_expert` wins if
  both are set. Invalid or non-finite values now raise a clear error at startup instead of
  crashing later during charge-rate calculation.

- **MQTT Status Stuck on `offline` After a Restart** (#438, closes #437): stopping or restarting
  the add-on left the retained `<topic>/status` topic in a wrong state — dashboards and Node-RED
  flows showed batcontrol as permanently offline while it was running normally. Three causes,
  all fixed: `SIGTERM` (the signal Home Assistant/Docker sends when stopping an add-on) is now
  handled like `Ctrl+C`, so the shutdown path runs at all; the shutdown now publishes `offline`
  to `<topic>/status` (retained) and disconnects cleanly from the broker instead of letting the
  connection time out; and the MQTT client now uses the fixed client ID `batcontrol` instead of a
  random one per start, so the broker drops the old session immediately and a stale Last-Will can
  no longer overwrite the fresh `online` of the restarted instance about 100 s later.

### Internal Changes

- Value-parsing helpers (`parse_optional_ratio`, `parse_positive_number`, `parse_bool_flag`)
  moved out of `core.py` into a new `value_utils` module; no behaviour change. (#428)
- CI: `actions/checkout`, `actions/upload-artifact`, and `actions/download-artifact` GitHub
  Actions workflows bumped to their latest major versions.
- Pylint cleanups across the code base; no behaviour change. (#435)

# Release 0.9.0 - Released on 17.08.2026

## What's Changed

### New Features

- **Fronius GEN24: Optional Fixed Battery Capacity**: The `fronius_gen24` inverter type now
  accepts an optional `capacity` key (in Wh). When set, batcontrol uses this fixed value instead
  of querying `DesignedCapacity` from the inverter's Solar API at startup. Useful for setups where
  the API reports an incorrect capacity. Non-finite or non-numeric values are rejected at startup.

- **Energyforecast Total Price Provider** (#371): New `energyforecast_total_price` provider type
  uses the API-computed `total_ct_kwh` field directly, which already includes dynamic network fees,
  VAT, and markup as calculated by energyforecast.de. The `vat`, `fees`, and `markup` config fields
  are not required and `dynamic_network_fees` must not be enabled alongside this type (the API
  already includes network fees in its total).

- **Solcast Rooftop API as Solar Forecast Provider**: Solcast (https://solcast.com) is now
  supported as a solar forecast provider with native 30-minute resolution. The free hobbyist
  account grants 10 API calls per day; batcontrol scales the refresh interval automatically
  with the number of configured installations so the quota is never exceeded. Rate-limit
  responses (HTTP 429) are handled via the `Retry-After` header. Configuration requires only
  `resource_id` and `apikey` per site — the panel geometry (tilt, azimuth, capacity) is
  managed in the Solcast web toolkit. Optional `percentile` selection (10/50/90, default 50)
  allows choosing between optimistic, median, and conservative forecasts.

- **Forecast Grid Charge Target Strategy**: A new `battery_control.grid_charge_target_strategy`
  option controls how `min_grid_charge_soc` is applied during expensive price slots. Set to
  `forecast` to let batcontrol compute the effective target SoC dynamically based on the
  expected overnight battery reserve (using the solar forecast), rather than always charging
  to the fixed configured value. The effective target is published to MQTT as
  `effective_min_grid_charge_soc`. The default value `fixed` retains the existing behaviour.
  Thanks to @filiplajszczak

- **Peak Shaving: Solar Feed-In Limit / Solarspitzengesetz Clip Absorption** (#405): New
  per-rule switches `time_active`, `price_active`, and `solar_cap_active` replace the single
  `peak_shaving.mode` setting (still accepted but **deprecated** — a startup warning is logged
  and it is mapped onto the switches: `time` -> `time_active` only, `price` -> `price_active`
  only, `combined` -> both). The new `solar_cap_active` rule absorbs PV power above a
  configurable `feed_in_limit_w` (the German 60% feed-in cap for uncontrolled plants, e.g.
  `0.6 * kWp * 1000`) into the battery instead of losing it to inverter curtailment.
  `feed_in_limit_headroom` (default `1.0`, must be `>= 1.0`) adds a safety margin to the
  forecast surplus for sites where clear-day production is underestimated. The solar floor
  takes priority over all other caps — including past `allow_full_battery_after` and at high
  SoC — because clipped energy is otherwise lost outright. Do not use
  `battery_control_expert.production_offset_percent` as a substitute for the headroom setting.

- **External Grid-Charge Lock Signal / Section 14a EnWG** (#416, closes #216): New optional
  `mqtt.grid_charge_lock_topic` config key (an absolute topic, not nested below the base MQTT
  `topic` — mirrors evcc's "External Limit" convention) lets an external HEMS or grid-operator
  system, such as a German section 14a EnWG controllable-consumption-device signal, tell
  batcontrol to stop charging the battery from the grid. A payload of `1`/`true`
  (case-insensitive) immediately blocks grid charging: the current
  `max_charging_from_grid_limit` is remembered, forced to 0, and any active forced grid charge
  is cancelled. `0`/`false` (the default) restores the remembered limit, clamped to
  `always_allow_discharge_limit` so a limit lowered while locked cannot get stuck at 0.
  batcontrol publishes the lock state as a new retained `house/batcontrol/grid_charge_locked`
  MQTT topic, with a matching Home Assistant MQTT auto-discovery `binary_sensor` entity
  ("Grid Charge Locked"). The key is commented out by default in the reference config and is
  fully backward compatible.

### Bug Fixes

- **MQTT and evcc TLS/SSL Support Fixed** (#397): TLS connections for both the MQTT API and the
  evcc plugin were completely non-functional since their introduction. The code checked
  `config['tls'] is True` but then tried to index the same boolean as a dictionary, causing a
  `TypeError` at connection time. The fix reads `cafile`, `certfile`, and `keyfile` from the
  flat config keys where they actually live. TLS config is now validated at startup: if
  `tls: true` is set without a `cafile`, or if `certfile`/`keyfile` are only partially
  provided, batcontrol raises a clear `ValueError` instead of failing silently at connect time.
  The defunct `tls_version` and `cert_reqs` config keys have been removed from the example config.

- **evcc: Missing 15-Minute Slots on Mixed-Granularity Price Entries** (#406): evcc sometimes
  returns hourly-width rate entries further out in the forecast horizon while near-term prices
  are 15-minute slots. batcontrol only filled the entry's start slot, leaving the remaining
  15-minute slots of an hourly entry missing from the price data — this crashed batcontrol with
  an uncaught `KeyError` when it hit the gap. Every 15-minute slot actually covered by a rate
  entry is now filled.

- **MQTT Forecast Topics 4x Too Low at 15-Minute Resolution** (#407): `FCST/production`,
  `FCST/consumption`, and `FCST/net_consumption` were documented as Watts but published the raw
  Wh-per-interval value, which only matches average power at 60-minute resolution — at
  15-minute resolution the published number was 4x too low. `value` now stays Wh-per-interval
  (unchanged regardless of resolution) and a new `power_w` field carries the average power in
  Watts.

### Removed

- **SolarPrognose provider removed** (#391): SolarPrognose (solarprognose.de) has been
  discontinued. The provider module, factory entry, and all documentation references have been
  removed. Users who relied on SolarPrognose should migrate to an alternative forecast provider
  such as FCSolar, Forecast.Solar, or the newly added Solcast.

### Configuration Changes

- **Energyforecast migrated to API v2** (#371, closes #365): The energyforecast provider now uses
  the `/api/v2/forecast` endpoint. Data is always quarter-hourly (15-min native resolution),
  multi-day forecasts are returned natively, and a minimum 4-hour refresh interval is enforced.
  A new optional `market_zone` config key (default: `DE`) selects the price zone; `DE` and `LU`
  are both normalized to `DE-LU` for the API (supported zones: DE, LU, AT, FR, NL, BE, PL, DK1,
  DK2). The `energyforecast_96` provider type has been **removed** from the add-on — migrate to
  `energyforecast`, which now provides equivalent multi-day coverage via API v2.

- **Resilient Inverter Wrapper enabled by default** (#399): The `enable_resilient_wrapper`
  option now defaults to `true`. The resilient wrapper retries failed inverter commands and
  suppresses transient communication errors so batcontrol keeps running through short inverter
  outages. Existing configs that explicitly set `enable_resilient_wrapper: false` are unaffected.

### Internal Changes

- UTC-aware clock handling in the Solcast provider ensures correct hour-alignment independent
  of the host timezone.
- Network-level exceptions (timeouts, DNS failures) in the Solcast provider are wrapped as
  `ProviderError` so the refresh scheduler falls back to cached data instead of crashing.
- Documentation deployment workflow now triggers on tag pushes in addition to branch pushes.
- CLAUDE.md expanded with CLI reference (`--one-shot` flag), release skill documentation, and
  HA add-on sync notes.
- Fronius GEN24 inverter integration documented: required access level (customer/technician),
  Solar.API activation on each startup, and battery/time-of-use config backup/restore behaviour
  on clean shutdown. (#400, closes #74)

# Release 0.8.1 - Released on 2026-07-21

## What's Changed

### New Features

- **Dynamic Network Fees - Section 14a EnWG** (#364): Adds time-variable network fee surcharges
  to energy prices for providers that calculate fees locally (Awattar, Energyforecast). Fees are
  sourced from `dyn-net.batcontrol.software`, cached for 12 hours, and applied net before VAT.
  Activate via the new top-level `dynamic_network_fees` config block (see config example).
  Providers that already include fees (Tibber, evcc, tariff_zones) are unaffected.

- **PV Start Battery & Forecast Min Battery** (#372, updated): Two MQTT sensors replace the
  former `night_surplus_wh` metric (legacy discovery entry is cleaned up automatically):
  - `pv_start_battery_wh`: battery level in Wh above MIN_SOC at the next net-charging
    crossover (when PV first exceeds household consumption). 0 means the battery hits MIN_SOC
    before solar restarts.
  - `forecast_min_battery_wh`: minimum battery level in Wh above MIN_SOC over the entire
    forecast horizon (slot-by-slot simulation). 0 means a shortage is expected at some point.
  Both sensors support Home Assistant MQTT auto-discovery. Useful for driving flexible loads
  (heat pump, EV, evcc) based on expected overnight battery availability.

- **Solar Surplus and Solar Active MQTT Sensors** (#370): Two new MQTT sensors published after
  each control cycle:
  - `solar_surplus_wh`: expected usable solar surplus in Wh for the current/next production window
  - `solar_active`: binary sensor (`true`/`false`) indicating whether solar production is currently active
  Both are available via Home Assistant MQTT auto-discovery.

### Enhancements

- **Solar Forecast Padded to Midnight** (#373): Solar forecast providers (e.g. FCSolar,
  SolarPrognose) often stop returning data at the last production interval (e.g. 21:00), leaving
  the rest of the day uncovered. batcontrol now pads the forecast with zero-production entries
  up to midnight, extending the effective planning horizon by up to 3 hours. DST transitions
  are handled correctly.

- **Configurable Daily Market Price Hard Refresh** (#367): EPEX Spot next-day prices are
  typically published around 12:00-13:00 UTC. The normal hourly polling could miss these for
  an extended time. A dedicated daily hard refresh now bypasses the cache and fetches fresh
  price data at a configurable UTC time. Configure via `battery_control_expert.market_price_refresh_time`
  (default: `"12:30"`). Applies to all dynamic tariff providers.

- **Solar API Rate Limit Protection** (#369): The solar forecast refresh interval is now set
  independently from the general API call interval. Providers such as FCSolar and SolarPrognose
  allow only 20 API calls per day. The new dedicated interval of ~80 minutes (18 calls/day)
  prevents quota exhaustion while leaving 2 requests in reserve for restarts or transient errors.

- **Inverter Resilient Wrapper Simplified** (#381): The fail-fast/retry logic in the inverter
  resilient wrapper has been restructured into a cleaner two-tier model: transient
  communication errors vs. full outage errors. Reduces noise in logs and improves recovery
  behaviour after short connection interruptions.

- **Docker Image Address Updated** (#375): The Docker image has moved from `muexx/batcontrol`
  to `mastr950/batcontrol`. Update your `docker run` or `docker-compose.yml` accordingly.

- **Documentation migrated to MkDocs** (#377): The GitHub Wiki has been replaced by a
  versioned MkDocs documentation site. All configuration references and integration guides
  are now maintained at https://mastr.github.io/batcontrol/.

### Documentation

- **Documentation inaccuracies corrected** (#378): Several wrong defaults and missing topics in
  the docs have been fixed based on a systematic code review. Key corrections:
  - `enable_resilient_wrapper` default is `false`, not `true`
  - `max_charging_from_grid_limit` default is `80%`, not `89%`
  - `history_weights` uses semicolons (`"1;1;1"`), not commas — a comma-separated value would
    crash parsing
  - MQTT/evcc TLS support is marked as non-functional (contradictory code paths) rather than
    merely untested
  - A number of MQTT topics that existed in the code but were absent from the docs are now
    documented: `min_grid_charge_soc`, `limit_battery_charge_rate`, `production_offset`,
    `api_override_active`, `control_source`, `solar_surplus_wh`, `solar_active`,
    `night_surplus_wh`, `peak_shaving/*`, and their `/set` counterparts

- **README rewritten and installation guide added** (#386): The README is now a concise project
  overview. Detailed installation steps, a pre-flight checklist, and next-steps guidance live in
  the new `docs/getting-started/installation.md` page on the docs site.

- **LLM-friendly docs** (#387): The docs site now generates `/llms.txt` and `/llms-full.txt`
  at build time, making the full documentation accessible to AI assistants and LLM tools.

# 🚀 Release 0.8.0 - Released on 11.05.2026

## What's Changed

### 🌟 Major New Features

- **Peak Shaving** (#315): New logic type `next` with peak shaving support in three modes: `time` (counter-linear ramp), `price` (cheap-slot reservation), `combined` (both, stricter wins)
  - Configurable target hour (`allow_full_battery_after`) and price threshold (`price_limit`)
  - MQTT runtime control for enable/disable and target hour
  - Home Assistant auto-discovery (switch, number, sensor)
  - Requires logic type `next` in `battery_control.type`

- **Single-Zone Static Price Mode** (#324): The `tariff_zones` provider now supports 1, 2, or 3 zones. A single `tariff_zone_1` acts as a static flat-price mode for the whole day.

- **Minimum Grid Charge SoC** (#356): New "charge to min. SoC%" feature — pushes batcontrol to fill the battery up to a defined SoC% during a recharge event. Thanks to @filiplajszczak

- **Fronius Modbus Support** (#337, #350, #351, #352): New `fronius-modbus` inverter backend with backup safety and charge limit support. Thanks to @filiplajszczak

### ✨ Enhancements

- **New Logic Type `next`**: Selectable via `battery_control.type: next`. Front-runs upcoming changes and includes peak shaving support. The `default` logic remains unchanged.
- **Scheduler Isolation** (#326): Scheduler state is isolated from the schedule library's global singleton, improving testability and reliability.
- **Peak Shaving Config Validation** (#336): Added explicit `PeakShavingConfig` validation and improved fallback behavior for `combined` mode.
- **MQTT Improvements** (#338, #340, #342, #343, #344, #345, #347, #353, #354):
  - Exposes `limit-battery-charge` mode and charge-rate limit in Home Assistant auto-discovery
  - Publishes API override state and control source state to MQTT
  - Refreshes and publishes control state updates immediately (including price difference and charge-limit changes)
  - Refactors shared MQTT control topic helpers for consistency
  - Polishes published state values
- **Recharge Decision Logging** (#355): Logic now logs a recharge decision summary for better observability.

### 🔧 Technical Updates

- **Build**: switched from pip to uv for Docker image builds and test setup
- **Tests**: improved coverage for inverter factory, core dispatch, and pytest configuration (#319, #320, #321, #322, #330, #333, #334, #358, #359, #360)
- **Removed Legacy HomeAssistant Sensor Formats** (#327): Legacy `hours_list` and `hour_N` sensor formats have been removed. Only the evcc-compatible format remains.
- **Dropped armv6, armv7 and armhf** (#348): Removed support for deprecated Docker image architectures.

### ⚠️ Breaking Changes

- HA Solar ML Forecast only supports the evcc-typed forecast sensor format. Other variants were removed.
- Dropped armv6, armv7 and armhf Support on Docker images.

### 🙌 New Contributors

- @filiplajszczak made their first contribution

**Full Changelog**: https://github.com/MaStr/batcontrol/compare/0.7.2...0.8.0

### 📌 Full Release Notes

👉 [GitHub Release v0.8.0](https://github.com/MaStr/batcontrol/releases/tag/0.8.0)

### 📚 Docs

👉 [Documentation](https://mastr.github.io/batcontrol/)


# 🚀 Release 0.7.2 - Released on 07.04.2026

## What's Changed

- Support for the homeassistant evcc-sensor fomr ML solar forecastprediction

**Full Changelog**: https://github.com/MaStr/batcontrol/compare/0.7.1...0.7.2

### 📌 Full Release Notes

👉 [GitHub Release v0.7.2](https://github.com/MaStr/batcontrol/releases/tag/0.7.2) 

### 📚 Docs

👉 [Documentation](https://mastr.github.io/batcontrol/) 


# 🚀 Release 0.7.1 - Released on 17.03.2026

## What's Changed

- Fix type conversion error in interval_minutes


**Full Changelog**: https://github.com/MaStr/batcontrol/compare/0.7.0...0.7.1

### 📌 Full Release Notes

👉 [GitHub Release v0.7.1](https://github.com/MaStr/batcontrol/releases/tag/0.7.1) 

### 📚 Docs

👉 [Documentation](https://mastr.github.io/batcontrol/) 

