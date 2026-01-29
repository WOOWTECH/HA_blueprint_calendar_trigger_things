# Calendar Event Trigger Scenes/Scripts Blueprint

Home Assistant automation blueprint that triggers scenes and scripts based on calendar event start or end times.

## Features

- **Duration Offset Support**: Trigger N minutes before event start or after event end
- **Batch Execution**: Trigger multiple Scenes and Scripts at once
- **Condition Filtering**: Time range, weekday, and custom Global Conditions support
- **Notification Integration**: Auto-generated persistent notifications with optional push notifications

## Requirements

- Home Assistant 2023.12 or newer
- Configured calendar entity (Google Calendar, CalDAV, etc.)

## Input Parameters

### Calendar Settings

| Parameter | Description | Default |
|-----------|-------------|---------|
| `my_calendar_entity` | Calendar entity to monitor | (required) |
| `offset_time_event_start` | Event start offset (negative = before) | 0:00:00 |
| `offset_time_event_end` | Event end offset (positive = after) | 0:00:00 |

### Action Settings

| Parameter | Description | Default |
|-----------|-------------|---------|
| `target_entities_start` | Scenes/Scripts to run on event start | [] |
| `target_entities_end` | Scenes/Scripts to run on event end | [] |

### Condition Settings (Optional)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `after_this_time` | Start time | 00:00:00 |
| `before_this_time` | End time | 23:59:59 |
| `condition_weekday` | Active weekdays | All |
| `global_conditions` | Additional conditions | [] |

### Notification Settings

| Parameter | Description | Default |
|-----------|-------------|---------|
| `send_push_notify` | Send push notifications | Yes |
| `notify_title` | Notification title (empty = auto) | "" |
| `notify_message` | Notification body (supports Jinja) | "" |

## Usage Examples

### Example 1: Turn on lights 5 minutes before meeting

1. Select your meeting calendar
2. Set `offset_time_event_start` to `-5` minutes
3. Select your lighting Scene in "Event Start Actions"

### Example 2: Turn off office equipment after work

1. Select your work calendar
2. Set `offset_time_event_end` to `10` minutes (10 min after end)
3. Select your shutdown Script in "Event End Actions"
4. Set condition: Monday through Friday only

## Installation

1. Copy `calendar_trigger_things.yaml` to `/config/blueprints/automation/woowtech/`
2. Reload automations: Settings → Server Controls → Reload Automations
3. Create a new automation using this blueprint

## Notes

- Offset uses Duration format: negative values = before, positive values = after
- If no Scene/Script is selected, that trigger point won't execute actions (but notifications still appear)
- Empty Global Conditions means no additional restrictions

## License

WOOW TECH CO., LTD.
