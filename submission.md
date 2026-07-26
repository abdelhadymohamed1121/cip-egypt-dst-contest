# CIP Egypt Summer Time — Bug Fix Submission

### 1. Root Cause
The legacy system operates on an outdated `tzdata` version that lacks the 2023 restoration of Egypt's Daylight Saving Time rules, treating `Africa/Cairo` as a fixed UTC+2 timezone year-round. When users clock in, both the capture and parsing stages utilize this stale +2 offset. Although the local time string is generated one hour behind the true wall clock (e.g., 08:00 instead of 09:00), parsing it back to GMT using the same +2 timezone perfectly reverses the error, preserving the correct instantaneous UTC time in the database (GMT-at-rest). The bug is purely a display issue: when the server or JS calculates the display time from the correct GMT database value, it fails to add the +1 DST offset during summer.

### 2. Minimal Fix
Patched `isolated-bug.php` to intercept timezone resolution at the display boundaries (`cip_convert_gmt_string_to_current_timezone` and `ContestTimezone::getOffset()`). For stale timezones (e.g., `Africa/Cairo`, `Egypt`), the code dynamically checks if the timestamp falls within the post-2023 Egypt DST window. If it falls in the DST period and the active timezone object applied a stale UTC+2 offset, we manually modify the output by adding 1 hour, safely correcting the UI.

### 3. Naive Fix Avoided
**Hardcoding `Africa/Cairo` to `UTC+3` year-round or pointing it to a fixed `Etc/GMT-3`.** While this would make summer times look correct, it would cause all winter times to be incorrectly offset by +3 instead of +2. This would permanently break historical records and future winter times.

### 4. AI Log & Token Usage
- **Tools used:** `list_dir`, `view_file`, `run_command`, `multi_replace_file_content`, `replace_file_content`, `write_to_file`
- **Turns:** 5
- **Approximate Tokens Used:** ~41,000 input tokens, ~3,500 output tokens.
