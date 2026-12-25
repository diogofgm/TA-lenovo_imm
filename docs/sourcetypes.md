---
layout: default
title: Sourcetypes
nav_order: 6
---

# Sourcetypes

The date and the time are on separate lines in an IMM alert. The add-on reads the date as the timestamp and adds the time at index time.

## lenovo:imm

```conf
TIME_PREFIX = Date\(m\/d\/y\)\:\s+
TIME_FORMAT = %m/%d/%Y
MAX_TIMESTAMP_LOOKAHEAD = 19
SHOULD_LINEMERGE = true
LINE_BREAKER = ([\r\n]+)\tServer
CHARSET = UTF-8
```

| Fields | Source |
| ------ | ------ |
| `server` | Extraction `lenovo_imm_server` |
| `alert_message` | Extraction `lenovo_imm_alert_text` |
| `alert_type` | Extraction `lenovo_imm_alert_type` |
| `vendor_severity` | Extraction `lenovo_imm_vendor_severity` |
| `time` | Extraction `lenovo_imm_time` |
| `contact` | Extraction `lenovo_imm_contact` |
| `location` | Extraction `lenovo_imm_location` |
| `imm_text_id` | Extraction `lenovo_imm_text_id` |
| `imm_serial_number` | Extraction `lenovo_imm_serial_number` |
| `imm_uuid` | Extraction `lenovo_imm_uuid` |
| `imm_event_id` | Extraction `lenovo_imm_event_id` |
| `serviceable_event_indicator` | Extraction `lenovo_imm_event_indicator` |
| `lenovo_imm_fru_list` | Extraction `lenovo_imm_fru_list` |
| `room_id` | Extraction `lenovo_imm_room_id` |
| `rack_id` | Extraction `lenovo_imm_rack_id` |
| `lowest_u_position` | Extraction `lenovo_imm_lowest_u_position` |
| `blade_bay` | Extraction `lenovo_imm_blade_bay` |
| `test_alert` | Extraction `lenovo_imm_test_alert` |
| `auxiliary_data` | Extraction `lenovo_imm_auxiliary_data` |
| `common_event_id` | Extraction `lenovo_imm_common_event_id` |
| `event_type` | Extraction `lenovo_imm_event_type` |
| `report_chain` | Extraction `lenovo_imm_report_chain` |
| `user` | Extraction `lenovo_imm_user` |
| `src_ip` | Extraction `lenovo_imm_src_ip` |
| `severity` | Lookup `lenovo_imm_vendor_severity_lookup` on `vendor_severity` |

## Event types and tags

| Event type | Search | Tags |
| ---------- | ------ | ---- |
| `lenovo_authentication` | `"Type of Alert: System - Remote Login"` | `authentication` |
| `lenovo_power_off` | `"System - Power Off"` | - |
| `lenovo_imm_network` | `"System - IMM Network event"` | - |
