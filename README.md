<!--
SPDX-FileCopyrightText: 2026 Andrew Grimberg <tykeal@bardicgrove.org>
SPDX-License-Identifier: Apache-2.0
-->

# UIX Foundries

Reusable [UI eXtension (UIX)](https://github.com/Lint-Free-Technology/uix) foundries for Home Assistant vacation rental and hospitality dashboards. Requires **UIX >= 9.2.0** (for `mold: strategy` and the `entities` spark).

## Setup and Registration

1. Copy or mount the `uix_foundries/*.yaml` files into your Home Assistant configuration directory (for example, `/config/uix_foundries/`).
2. In Home Assistant, open **Settings → Devices & Services → UI eXtension → Configure → Manage foundry files**.
3. Register `guest_management.yaml`, `rental_dashboard.yaml`, `property_cards.yaml`, and `property_views.yaml`. Register `guest_management.yaml` alongside `rental_dashboard.yaml` because `rental_dashboard.yaml` builds on the macros, cards, and badges defined in `guest_management.yaml`. Register `property_cards.yaml` as well if `rental_overview_view` or `rental_property_dashboard` uses `aqi_entity`, `hvac_filter`, or `waste`, or if `outside` / `outside_view` sets `aqi_entity`. `property_views.yaml` is standalone unless `outside_view` sets `aqi_entity`, which requires registering `property_cards.yaml` for `aqi_gauge_card`.

## Requirements

### Integrations

- **Rental Control** — provides `check_in`, `event_0`, `event_1`, and `calendar` entities
- **Keymaster** — provides lock slot PIN (`text.*`) and sync status (`sensor.*_sync_status`) entities
- **Battery Notes** *(optional)* — enables the low battery card on the property overview
- **AirNow** *(optional, for `aqi_gauge_card`)* — provides an AQI sensor with a `description` attribute
- **Waste Collection Schedule** *(optional, for `waste_collection_card`)* — provides collection countdown sensors and calendar entities

### Custom Cards and Extensions

- `custom:mushroom-template-card`
- `custom:mushroom-template-badge`
- `custom:battery-state-card`
- `custom:horizon-card`
- `custom:clock-weather-card`
- `custom:atomic-calendar-revive` *(optional, used when `show_calendar` is `true`)*
- `custom:button-card` *(optional, used by `waste_collection_card`)*
- `custom:opensprinkler-card` *(optional, used when `outside_view` configures `opensprinkler_device`)*
- `browser_mod` *(used for the Keymaster PIN popup)*

## Foundries Overview

### `uix_foundries/guest_management.yaml`

| Foundry | Mold | Purpose |
| --- | --- | --- |
| `macro_manager` | — | Shared Jinja2 macros for Rental Control entity lookup, check-in state icons/badges/colors, and date formatting. |
| `guest_card` | `card` | Compact unit status card showing check-in state, current guest details, and navigation to the unit view. |
| `guest_badge` | `badge` | View header badge displaying translated check-in state, icon, color, and unit name. |
| `auto-guest_card` | `card` | Grid card using an `entities` spark to generate a `guest_card` for every matching `check_in` entity. |
| `current_guest` | `card` | Detailed reservation stack showing guest name, start/end times, PIN popup trigger, and lock code sync status. |

**Key billets:**

- `guest_card`:
  - `unit_paths` (default: `{}`): Map of `check_in` entity ID to target view path.
  - `dashboard_path` (default: `""`): Dashboard URL prefix used for navigation (falls back to `/lovelace`).
- `auto-guest_card`:
  - `status_title` (default: `Room Status`): Grid card title.
  - `unit_paths` (default: `{}`): Map of `check_in` entity ID to target view path.
  - `dashboard_path` (default: `""`): Dashboard URL prefix passed to each `guest_card`.
- `current_guest`:
  - `doors` (default: `[front_door]`): List of Keymaster lock prefixes or explicit `sync_status` sensor entity IDs.
  - `primary_door` (default: `{doors[0]}`): Primary lock prefix used to resolve the Keymaster PIN popup entity.
  - `pin_entity` (default: `""`): Explicit Keymaster `text.*` PIN entity ID.
  - `pin_entity_slot` (default: `""`): Slot number controlled by `pin_entity`.

### `uix_foundries/rental_dashboard.yaml`

| Foundry | Mold | Purpose |
| --- | --- | --- |
| `rental_macro_manager` | — | Shared macros (`build_unit_badges`, `build_unit_sections`, `build_overview_sections`) extending `macro_manager`. |
| `rental_unit_subview` | `strategy` | Sections subview (`type: sections`, `max_columns: 4`, `subview: true`) for a single rental unit. |
| `rental_overview_view` | `strategy` | Property overview sections view (`type: sections`, `max_columns: 4`) with low batteries, room status, locks, horizon, and weather. |
| `rental_property_dashboard` | `strategy` | Complete multi-view dashboard generating an overview view and unit subviews from a single configuration. |

> **Note:** When using `rental_unit_subview` as a standalone view strategy, Home Assistant reads `title`, `path`, `subview`, and `icon` (if used) from the outer view entry alongside `strategy:`. Set `title`, `path`, and `subview: true` (and `icon` if used) on the outer view configuration; without `title`, the dashboard editor shows "Unnamed view". `rental_property_dashboard` sets `title`, `path`, and `subview: true` for each unit view on its own.

**Key billets:**

- `rental_unit_subview`:
  - `title` (default: `Unit`): View title.
  - `path` (default: `""`): View URL path for dashboard generation (derived from `check_in_entity` or `title` when empty).
  - `icon` (default: `""`): View icon.
  - `check_in_entity` (default: `""`): Rental Control `check_in` sensor entity ID.
  - `event_0_entity`, `event_1_entity`, `calendar_entity` (default: `""`): Explicit entity overrides.
  - `doors` (default: `[front_door]`): List of lock prefixes or `sync_status` entity IDs.
  - `primary_door` (default: `""`): Primary lock prefix for the Keymaster PIN popup.
  - `pin_entity`, `pin_entity_slot`, `event_0_pin_entity`, `event_1_pin_entity` (default: `""`): Explicit Keymaster PIN entity and slot overrides.
  - `locks` (default: `[]`), `batteries` (default: `[]`): Entity ID lists for view header badges.
  - `extra_badges` (default: `[]`): Extra badge configs appended to unit view badges.
  - `show_calendar` (default: `false`): Display an `atomic-calendar-revive` section.
  - `calendar_days` (default: `45`): Number of days to display in the calendar card.
  - `calendar_title` (default: `""`): Calendar card title override.
  - `calendar_options` (default: `{}`): `atomic-calendar-revive` options merged over defaults.
  - `thermostat_entity` (default: `""`): Optional climate entity ID for a `thermostat` card.
- `rental_overview_view`:
  - `title` (default: `Property Overview`): View title.
  - `layout` (default: `""`): Overview section layout (`""` auto-detects `"house"` when `door_entities`, `waste`, `hvac_filter`, `aqi_entity`, or `thermostat_entity` has a value, and `"building"` otherwise; you can also specify `"house"` or `"building"` explicitly).
  - `check_in_pattern` (default: `sensor.*_check_in`): Entity ID glob or regex for `auto-guest_card`.
  - `status_title` (default: `Room Status`): Title for the guest status grid card.
  - `dashboard_path` (default: `""`), `unit_paths` (default: `{}`): Navigation settings passed to `auto-guest_card`.
  - `weather_entity` (default: `""`): Weather entity ID for `clock-weather-card`.
  - `aqi_entity` (default: `""`): AQI sensor entity ID for `clock-weather-card` and `aqi_gauge_card`.
  - `thermostat_entity` (default: `""`): Optional climate entity ID for a `thermostat` card.
  - `show_horizon` (default: `true`): Display `horizon-card`.
  - `show_batteries` (default: `true`): Display the low battery card.
  - `battery_threshold` (default: `50`): Low battery percentage threshold.
  - `battery_exclude` (default: `[]`): List of entity ID patterns to exclude from the low battery card.
  - `hvac_filter` (default: `{}`): `hvac_filter_card` billets; renders when `enabled` or `entity` has a value.
  - `waste` (default: `{}`): `waste_collection_card` billets; renders when `enabled` or `garbage_entity` has a value.
  - `door_entities` (default: `[]`): Explicit door and lock entity list; takes precedence over `lock_entities`.
  - `lock_entities` (default: `[]`): Explicit lock entity list; empty discovers all `lock` entities.
  - `lock_title` (default: `Lock States`): Title for the lock states card.
- `rental_property_dashboard`:
  - `overview` (default: `{}`): Dictionary overriding `rental_overview_view` billet defaults.
  - `common_doors` (default: `[]`): Shared door prefixes or entities prepended to each unit.
  - `primary_door` (default: `""`): Dashboard-level default primary door prefix for PIN navigation.
  - `show_calendar` (default: `false`): Dashboard-level default for unit calendar sections.
  - `calendar_days` (default: `45`): Dashboard-level default for unit calendar days.
  - `calendar_options` (default: `{}`): Dashboard-level default `atomic-calendar-revive` options for units.
  - `units` (default: `[]`): List of unit configuration dictionaries matching `rental_unit_subview` billets.
  - `entry` (default: `{}`): Optional `Entry` view configuration matching `entry_view` billets (plus `enabled`).
  - `outside` (default: `{}`): Optional `Outside` view configuration matching `outside_view` billets (plus `enabled`).
  - `garage` (default: `{}`): Optional `Garage` view configuration matching `garage_hvac_view` billets (plus `enabled`).

### `uix_foundries/property_cards.yaml`

| Foundry | Mold | Purpose |
| --- | --- | --- |
| `aqi_gauge_card` | `card` | EPA Air Quality Index gauge card with six color segments and dynamic status title. |
| `hvac_filter_card` | `card` | Conditional HVAC filter countdown card with tap-to-reset script confirmation. |
| `waste_collection_card` | `card` | Self-contained waste collection container card showing next pickup date and active waste streams. |

**Key billets:**

- `aqi_gauge_card`:
  - `entity` (default: `sensor.airnow_aqi`): Fallback AQI sensor entity ID when `config.entity` is unset.
  - `name_prefix` (default: `"Status - "`): Prefix before the attribute value in the gauge title.
  - `attribute` (default: `description`): Sensor attribute containing the air quality label.
  - `min` (default: `0`), `max` (default: `500`): Gauge range bounds.
  - `needle` (default: `true`): Show the gauge needle indicator.
- `hvac_filter_card`:
  - `entity` (default: `sensor.hvac_filter_days_left`): Fallback filter days-left sensor when `config.entity` is unset.
  - `threshold` (default: `15`): Display the card when the sensor drops below this value.
  - `reset_script` (default: `script.status_hvac_filter_changed`): Script action invoked on tap.
  - `confirm_text` (default: `"Really reset HVAC filter?"`): Confirmation prompt before running the reset script.
- `waste_collection_card`:
  - `title` (default: `Waste Collection`): Container header label.
  - `color` (default: `"#EDE7B0"`): Container header background color.
  - `garbage_entity` (default: `sensor.garbage_collection`): Garbage collection countdown sensor.
  - `recycling_entity` (default: `sensor.recycling_collection`): Recycling collection countdown sensor.
  - `yard_debris_entity` (default: `""`): Optional yard debris or compost countdown sensor.
  - `calendar_entity` (default: `calendar.waste_connections`): Calendar entity providing the next pickup `start_time`.
  - `days_threshold` (default: `8`): Display stream buttons when days left is below this value.

### `uix_foundries/property_views.yaml`

| Foundry | Mold | Purpose |
| --- | --- | --- |
| `property_views_macro_manager` | — | Shared Jinja2 macros (`build_garage_sections`, `build_outside_sections`, `build_entry_sections`). |
| `garage_hvac_view` | `strategy` | Sections view (`type: sections`, `max_columns: 4`) for HVAC entities, filter reset, and optional garage bays. |
| `outside_view` | `strategy` | Sections view (`type: sections`, `max_columns: 4`) for weather, AQI gauge, OpenSprinkler, and exterior lights. |
| `entry_view` | `strategy` | Sections view (`type: sections`, `max_columns: 4`) for entryway entities and an optional thermostat card. |

> **Note:** When using any of these view strategies as a standalone view entry, Home Assistant reads `title`, `path`, and `icon` from the outer view entry alongside `strategy:`. Set them on the outer view configuration as well; without `title`, the dashboard editor shows "Unnamed view".

**Key billets:**

- `garage_hvac_view`:
  - `title` (default: `Garage`), `icon` (default: `mdi:garage-variant`), `path` (default: `garage`): View metadata.
  - `hvac_pattern` (default: `/HVAC/`): Entity name regex or glob for the HVAC `entities` spark.
  - `show_hvac_reset` (default: `true`): Include the HVAC air filter reset button.
  - `hvac_reset_script` (default: `script.status_hvac_filter_changed`): Script action invoked on button tap.
  - `hvac_reset_name` (default: `Reset HVAC Air Filter`): Reset button label.
  - `show_garage_doors` (default: `false`): Include a Garage Door `entities` spark section.
  - `bay_pattern` (default: `/Bay/`): Entity name regex or glob for the Garage Door spark.
  - `extra_entities` (default: `[]`): Optional entity list rendered in an extra `entities` card.
  - `extra_cards` (default: `[]`): Optional card configs appended as an extra section.
- `outside_view`:
  - `title` (default: `Outside`), `icon` (default: `mdi:flower`), `path` (default: `outside`): View metadata.
  - `weather_entity` (default: `""`): Weather entity ID for `clock-weather-card`.
  - `aqi_entity` (default: `""`): AQI sensor entity ID for `clock-weather-card` and `aqi_gauge_card`.
  - `opensprinkler_device` (default: `""`): OpenSprinkler device ID for `custom:opensprinkler-card`.
  - `lights` (default: `[]`): Exterior light or switch entity list rendered with `state_color: true`.
  - `extra_cards` (default: `[]`): Optional card configs appended as an extra section.
- `entry_view`:
  - `title` (default: `Entry`), `icon` (default: `mdi:chandelier`), `path` (default: `entry`): View metadata.
  - `card_title` (default: `""`): Entities card title override (defaults to `title`).
  - `entities` (default: `[]`): Entryway entity IDs or entity row configs rendered with `state_color: true`.
  - `thermostat_entity` (default: `""`): Optional climate entity ID for a `thermostat` card with `climate-hvac-modes`.
  - `extra_cards` (default: `[]`): Optional card configs appended as an extra section.

## Usage Examples

### 1. Card Examples (`auto-guest_card` and `current_guest`)

Render a grid of all Rental Control units matching `sensor.*_check_in`:

```yaml
type: custom:uix-forge
foundry: auto-guest_card
entity: sensor.*_check_in
forge:
  billets:
    status_title: Room Status
    dashboard_path: /lovelace
```

Render reservation and lock sync details for a single event sensor:

```yaml
type: custom:uix-forge
foundry: current_guest
entity: sensor.rental_control_unit_a_event_0
forge:
  billets:
    doors:
      - unit_a_front_door
      - common_entry_door
    primary_door: unit_a_front_door
```

### 2. Standalone View Strategy (`rental_unit_subview`)

Place `title`, `path`, `subview: true`, and `icon` (if used) on the outer view entry alongside `strategy:`:

```yaml
views:
  - title: Unit A
    path: unit-a
    icon: mdi:home
    subview: true
    strategy:
      type: custom:uix-forge
      foundry: rental_unit_subview
      forge:
        mold: strategy
        billets:
          title: Unit A
          icon: mdi:home
          check_in_entity: sensor.unit_a_check_in
          doors:
            - unit_a_front_door
          locks:
            - lock.unit_a_front_door
          batteries:
            - sensor.unit_a_front_door_battery
          show_calendar: true
          calendar_days: 30
```

### 3. Full Multi-Unit Dashboard Strategy (`rental_property_dashboard`)

Configure an entire Lovelace dashboard with an overview view and per-unit subviews:

```yaml
strategy:
  type: custom:uix-forge
  foundry: rental_property_dashboard
  forge:
    mold: strategy
    billets:
      overview:
        title: Property Overview
        weather_entity: weather.forecast_home
        dashboard_path: /rental-dashboard
      common_doors:
        - main_gate
      show_calendar: true
      calendar_days: 45
      units:
        - title: Suite 101
          icon: mdi:bed
          check_in_entity: sensor.suite_101_check_in
          doors:
            - suite_101_door
          locks:
            - lock.suite_101_door
        - title: Suite 102
          icon: mdi:bed
          check_in_entity: sensor.suite_102_check_in
          doors:
            - suite_102_door
          locks:
            - lock.suite_102_door
views: []
```

### 4. Property Utility Cards (`property_cards.yaml`)

Render an EPA AQI gauge card, a conditional HVAC filter reminder, and a waste collection container card:

```yaml
- type: custom:uix-forge
  foundry: aqi_gauge_card
  entity: sensor.airnow_aqi

- type: custom:uix-forge
  foundry: hvac_filter_card
  forge:
    billets:
      threshold: 15

- type: custom:uix-forge
  foundry: waste_collection_card
  forge:
    billets:
      title: 7925 Waste Collection
      garbage_entity: sensor.7925_garbage_collection
      recycling_entity: sensor.7925_recycling_collection
      yard_debris_entity: sensor.7925_yard_debris_collection
      calendar_entity: calendar.7925_waste_collection
      days_threshold: 7
```

### 5. Property Area Views (`property_views.yaml`)

Add `garage_hvac_view`, `outside_view`, and `entry_view` entries to a Lovelace dashboard:

```yaml
views:
  - path: garage
    title: Garage
    icon: mdi:garage-variant
    strategy:
      type: custom:uix-forge
      foundry: garage_hvac_view
      forge:
        mold: strategy
        billets:
          show_garage_doors: true

  - path: outside
    title: Outside
    icon: mdi:flower
    strategy:
      type: custom:uix-forge
      foundry: outside_view
      forge:
        mold: strategy
        billets:
          weather_entity: weather.openweathermap
          aqi_entity: sensor.airnow_aqi
          opensprinkler_device: 868140ff035bbbba89669b4f84864210
          lights:
            - light.front_lights

  - path: entry
    title: Entry
    icon: mdi:chandelier
    strategy:
      type: custom:uix-forge
      foundry: entry_view
      forge:
        mold: strategy
        billets:
          entities:
            - binary_sensor.front_door_sensor_contact
            - light.entryway_lights
            - lock.front_door
          thermostat_entity: climate.thermostat
```

### 6. Single-House / Home-Share Dashboard (`rental_property_dashboard`)

Configure a single-house or home-share dashboard with overview utility cards, custom calendar options, extra badges, and optional area views:

```yaml
strategy:
  type: custom:uix-forge
  foundry: rental_property_dashboard
  forge:
    mold: strategy
    billets:
      overview:
        title: Home Overview
        weather_entity: weather.openweathermap
        aqi_entity: sensor.airnow_aqi
        thermostat_entity: climate.thermostat
        hvac_filter:
          entity: sensor.hvac_filter_days_left
          threshold: 15
        waste:
          garbage_entity: sensor.garbage_collection
          recycling_entity: sensor.recycling_collection
          calendar_entity: calendar.waste_collection
        door_entities:
          - lock.front_door
          - binary_sensor.front_door_contact
      show_calendar: true
      calendar_options:
        firstDayOfWeek: 0
      units:
        - title: Guest Suite
          check_in_entity: sensor.guest_suite_check_in
          doors:
            - front_door
          extra_badges:
            - type: entity
              entity: sensor.guest_suite_temperature
      entry:
        entities:
          - lock.front_door
          - light.entryway
      outside:
        weather_entity: weather.openweathermap
        aqi_entity: sensor.airnow_aqi
        lights:
          - light.porch_lights
      garage:
        show_garage_doors: true
views: []
```

## License

Licensed under the Apache-2.0 License. See [LICENSE](LICENSE) and [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt) for details.
