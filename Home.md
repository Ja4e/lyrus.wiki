 Lyrus Configuration Wiki

This document describes **all configuration options** available in **Lyrus**.

The configuration file is loaded from:

```
~/.config/lyrus/config.json
```

Fallbacks (in order):

```
config1.json
config2.json
```

You may maintain a commented **JSONC** version and pre-process it into plain JSON before use.

---

## Global Settings

```json
"global": {
  "logs_dir": "~/.cache/lyrus",
  "log_file": "application.log",
  "log_level": "FATAL",
  "lyrics_timeout_log": "lyrics_timeouts.log",
  "debug_log": "debug.log",
  "log_retention_days": 10,
  "max_debug_count": 100,
  "max_log_count": 100,
  "enable_debug": {"env": "DEBUG", "default": "0"}
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `logs_dir` | string | `~/.cache/lyrus` | Directory where log files are stored. |
| `log_file` | string | `application.log` | Main application log file name. |
| `log_level` | string | `FATAL` | Minimum log level shown. Options: `FATAL`, `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`. |
| `lyrics_timeout_log` | string | `lyrics_timeouts.log` | File for tracks that hit timeout. |
| `debug_log` | string | `debug.log` | Debug-only log file (when enabled). |
| `log_retention_days` | integer | `10` | Days before timeout log resets. |
| `max_debug_count` | integer | `100` | Maximum debug log entries before truncation. |
| `max_log_count` | integer | `100` | Maximum main log entries before truncation. |
| `enable_debug` | object | `{"env":"DEBUG","default":"0"}` | Enables debug logging if environment variable `DEBUG=1`. |

---

## Player Settings

Controls which music players are monitored and MPD connection details.

```json
"player": {
  "enable_cmus": true,
  "enable_mpd": true,
  "enable_playerctl": true,
  "mpd": {
    "host": {"env": "MPD_HOST", "default": "localhost"},
    "port": {"env": "MPD_PORT", "default": 6600},
    "password": {"env": "MPD_PASSWORD", "default": null},
    "timeout": 10
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `enable_cmus` | boolean | `true` | Enable **cmus** detection (highest priority). |
| `enable_mpd` | boolean | `true` | Enable **MPD** detection (second priority). |
| `enable_playerctl` | boolean | `true` | Enable **playerctl/MPRIS** detection (lowest priority). |
| `mpd.host` | object | `{"env":"MPD_HOST","default":"localhost"}` | MPD server hostname. Override with `MPD_HOST`. |
| `mpd.port` | object | `{"env":"MPD_PORT","default":6600}` | MPD server port. Override with `MPD_PORT`. |
| `mpd.password` | object | `{"env":"MPD_PASSWORD","default":null}` | MPD password (if any). Override with `MPD_PASSWORD`. |
| `mpd.timeout` | integer | `10` | Connection timeout (seconds) for MPD. |

---

## Status Messages

Text shown in the status bar during lyric fetching.

`terminal_states` defines states that automatically clear after **2 seconds**.

```json
"status_messages": {
  "start": "Starting lyric search...",
  "local": "Checking local files",
  "synced": "Searching online sources",
  "lrc_lib": "Checking LRCLIB database",
  "instrumental": "Instrumental track detected",
  "time_out": "In time-out log",
  "failed": "No lyrics found",
  "no_player": "scanning for activity",
  "mpd": "",
  "cmus": "loading cmus",
  "done": "Loaded",
  "clear": ""
},
"terminal_states": ["done", "instrumental", "time_out", "failed", "mpd", "clear", "cmus", "no_player"]
```

You may customise any message. Setting a message to an empty string (`""`) hides it.

---

## Lyrics Settings

Controls how lyrics are discovered, cached, and validated.

```json
"lyrics": {
  "search_timeout": 15,
  "cache_dir": "~/.local/state/lyrus/synced_lyrics",
  "local_extensions": ["a2", "lrc", "txt"],
  "validation": {
    "title_match_length": 15,
    "artist_match_length": 15
  },
  "Syncedlyrics": true,
  "Sources": ["Musixmatch", "Lrclib", "NetEase", "Megalobiz", "Genius"],
  "Fallback": true,
  "Format_priority": ["a2", "lrc", "txt"],
  "read_embedded_lyrics": true,
  "skip_embedded_txt": true,
  "Translation": {
    "enable_translation": false,
    "language": "en"
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `search_timeout` | integer | `15` | Maximum seconds to wait for online searches. |
| `cache_dir` | string | `~/.local/state/lyrus/synced_lyrics` | Directory for downloaded lyrics cache. |
| `local_extensions` | array | `["a2","lrc","txt"]` | File extensions to look for locally. |
| `validation.title_match_length` | integer | `15` | Minimum characters title must match. |
| `validation.artist_match_length` | integer | `15` | Minimum characters artist must match. |
| `Syncedlyrics` | boolean | `true` | Use syncedlyrics library to search multiple online sources. |
| `Sources` | array | `["Musixmatch","Lrclib","NetEase","Megalobiz","Genius"]` | Ordered list of providers for syncedlyrics. |
| `Fallback` | boolean | `true` | Fallback to plain lyrics if synced not found. |
| `Format_priority` | array | `["a2","lrc","txt"]` | Preferred format order when multiple candidates exist. |
| `read_embedded_lyrics` | boolean | `true` | Extract lyrics from audio file metadata (FLAC, OGG, MP3, MP4). |
| `skip_embedded_txt` | boolean | `true` | Ignore embedded plain-text lyrics (keep only synced embedded). |
| `Translation.enable_translation` | boolean | `false` | Request translated lyrics (if provider supports). |
| `Translation.language` | string | `"en"` | Target language code (e.g. `"en"`, `"es"`). |

---

## UI Settings

Controls appearance and terminal behaviour.

```json
"ui": {
  "alignment": "left",
  "name": true,
  "colors": {
    "txt": {
      "active": {"env": "TXT_ACTIVE", "default": "254"},
      "inactive": {"env": "TXT_INACTIVE", "default": "white"}
    },
    "lrc": {
      "active": {"env": "LRC_ACTIVE", "default": "046"},
      "inactive": {"env": "LRC_INACTIVE", "default": "250"}
    },
    "error": {"env": "ERROR_COLOR", "default": 196}
  },
  "scroll_timeout": 4,
  "sync": { }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `alignment` | string | `"left"` | Default lyric alignment. One of `"left"`, `"center"`, `"right"`. |
| `name` | boolean | `true` | Show/hide track name and artist in status bar. |
| `scroll_timeout` | integer | `4` | Seconds after manual scroll before auto-scroll resumes. |
| `colors` | object | see config | Color definitions. Colors may be numbers (`0–255`) or names (`black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`). Each can be overridden via environment variable. |
| `sync` | object | see below | Advanced lyric synchronisation tuning. |

---

## Sync Options

```json
"sync": {
  "refresh_interval_ms": 1000,
  "coolcpu_ms": 100,
  "smart-tracking": 0,
  "bisect_offset": 0,
  "proximity_threshold": 0,
  "wrap_width_percent": 90,
  "smart_refresh_duration": 1,
  "smart_coolcpu_ms": 20,
  "jump_threshold_sec": 1,
  "end_trigger_threshold_sec": 1,
  "proximity": {
    "smart-proximity": true,
    "refresh_proximity_interval_ms": 100,
    "smart_coolcpu_ms_v2": 50,
    "proximity_threshold_sec": 0.1,
    "proximity_threshold_percent": 200,
    "proximity_min_threshold_sec": 0.0,
    "proximity_max_threshold_sec": 1
  },
  "sync_offset_sec": 0.005,
  "VRR_R_bol": false,
  "VRR_bol": false
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `refresh_interval_ms` | integer | `1000` | Base update interval (ms). |
| `coolcpu_ms` | integer | `100` | CPU-saving idle interval (ms) when nothing changes. |
| `smart-tracking` | integer | `0` | Enable predictive tracking. `0` = off, `1` = on. |
| `bisect_offset` | float | `0` | Seconds offset applied before timestamp bisection. |
| `proximity_threshold` | float | `0` | Legacy proximity threshold. |
| `wrap_width_percent` | integer | `90` | Percentage of terminal width used for text wrapping. |
| `smart_refresh_duration` | float | `1` | Seconds after a jump to use faster refresh. |
| `smart_coolcpu_ms` | integer | `20` | Fast refresh interval during smart refresh. |
| `jump_threshold_sec` | float | `1` | Maximum allowed drift before triggering jump refresh. |
| `end_trigger_threshold_sec` | float | `1` | Seconds before track end to trigger final update. |
| `proximity.smart-proximity` | boolean | `true` | Enable proximity-based accelerated polling near line changes. |
| `proximity.refresh_proximity_interval_ms` | integer | `100` | Polling interval (ms) when near line change. |
| `proximity.smart_coolcpu_ms_v2` | integer | `50` | Alternate fast interval. |
| `proximity.proximity_threshold_sec` | float | `0.1` | Absolute time threshold for proximity activation. |
| `proximity.proximity_threshold_percent` | float | `200` | Relative threshold (% of line duration) for proximity. |
| `proximity.proximity_min_threshold_sec` | float | `0.0` | Minimum time before next line to activate proximity. |
| `proximity.proximity_max_threshold_sec` | float | `1` | Maximum time before next line to activate proximity. |
| `sync_offset_sec` | float | `0.005` | Global fine-tune offset applied to all timestamps. |
| `VRR_R_bol` | boolean | `false` | Experimental: variable refresh rate sync. |
| `VRR_bol` | boolean | `false` | Experimental: VRR mode. |

---

## Key Bindings

All key bindings are fully customisable.

Use:

- Single characters (`"q"`)
- `KEY_` constants (`"KEY_UP"`)
- Arrays for multiple bindings
- `null` to disable a binding

```json
"key_bindings": {
  "quit": ["q", "Q"],
  "refresh": "R",
  "scroll_up": "KEY_UP",
  "scroll_down": "KEY_DOWN",
  "time_decrease": ["-", "_"],
  "time_increase": ["=", "+"],
  "time_jump_increase": ["]"],
  "time_jump_decrease": ["["],
  "time_reset": "0",
  "align_cycle_forward": "a",
  "align_cycle_backward": "A",
  "align_left": "1",
  "align_center": "2",
  "align_right": "3"
}
```

| Action | Default | Description |
|---|---|---|
| `quit` | `q`, `Q` | Exit the program. |
| `refresh` | `R` | Force redraw. |
| `scroll_up` | `KEY_UP` | Scroll lyrics up (manual mode). |
| `scroll_down` | `KEY_DOWN` | Scroll lyrics down. |
| `time_decrease` | `-`, `_` | Decrease sync offset by 0.1 s. |
| `time_increase` | `=`, `+` | Increase sync offset by 0.1 s. |
| `time_jump_increase` | `]` | Increase sync offset by 5 s. |
| `time_jump_decrease` | `[` | Decrease sync offset by 5 s. |
| `time_reset` | `0` | Reset sync offset to 0. |
| `align_cycle_forward` | `a` | Cycle alignment forward (`left → center → right`). |
| `align_cycle_backward` | `A` | Cycle alignment backward. |
| `align_left` | `1` | Set alignment to left. |
| `align_center` | `2` | Set alignment to center. |
| `align_right` | `3` | Set alignment to right. |

---

## Environment Variable Overrides

Several settings can be overridden at runtime using environment variables. These are marked in the configuration as:

```json
{"env": "VARNAME", "default": value}
```

### Common Overrides

- `DEBUG=1` — enable debug logging
- `MPD_HOST`, `MPD_PORT`, `MPD_PASSWORD` — MPD connection
- `TXT_ACTIVE`, `TXT_INACTIVE`, `LRC_ACTIVE`, `LRC_INACTIVE`, `ERROR_COLOR` — colour overrides

---


# Default configurations:
```json
"global": {
	"logs_dir": "~/.cache/lyrus",
	"log_file": "application.log",
	"log_level": "FATAL",
	"lyrics_timeout_log": "lyrics_timeouts.log",
	"debug_log": "debug.log",
	"log_retention_days": 10,
	"max_debug_count": 100,
	"max_log_count": 100,
	"enable_debug": {"env": "DEBUG", "default": "0"}
},
"player": {
	"enable_cmus": true,
	"enable_mpd": true,
	"enable_playerctl": true,
	"mpd": {
		"host": {"env": "MPD_HOST", "default": "localhost"},
		"port": {"env": "MPD_PORT", "default": 6600},
		"password": {"env": "MPD_PASSWORD", "default": null},
		"timeout": 10
	}
},
"status_messages": {
	"start": "Starting lyric search...",
	"local": "Checking local files",
	"synced": "Searching online sources",
	"lrc_lib": "Checking LRCLIB database",
	"instrumental": "Instrumental track detected",
	"time_out": "In time-out log",
	"failed": "No lyrics found",
	"no_player": "scanning for activity",
	"mpd": "",
	"cmus": "loading cmus",
	"done": "Loaded",
	"clear": ""
},
"terminal_states": ["done", "instrumental", "time_out", "failed", "mpd", "clear", "cmus", "no_player"],
"lyrics": {
	"search_timeout": 15,
	"cache_dir": "~/.local/state/lyrus/synced_lyrics",
	"local_extensions": ["a2", "lrc", "txt"],
	"validation": {"title_match_length": 15, "artist_match_length": 15},
	"Syncedlyrics": true,
	"Sources": ["Musixmatch", "Lrclib", "NetEase", "Megalobiz", "Genius"],
	"Fallback": true,
	"Format_priority": ["a2", "lrc", "txt"],
	"read_embedded_lyrics": true,
	"skip_embedded_txt": true, 
	"Translation": {
		"enable_translation": false,
		"language": "en",
	}
},
"ui": {
	"alignment": "left",
	"name": true,
	"colors": {
		"txt": {
			"active": {"env": "TXT_ACTIVE", "default": "254"},
			"inactive": {"env": "TXT_INACTIVE", "default": "white"}
		},
		"lrc": {
			"active": {"env": "LRC_ACTIVE", "default": "046"},
			"inactive": {"env": "LRC_INACTIVE", "default": "250"}
		},
		"error": {"env": "ERROR_COLOR", "default": 196}
	},
	"scroll_timeout": 4,
	"sync": {
		"refresh_interval_ms": 1000,
		"coolcpu_ms": 100,
		"smart-tracking": 0,
		"bisect_offset": 0,
		"proximity_threshold": 0,
		"wrap_width_percent": 90,
		"smart_refresh_duration": 1,
		"smart_coolcpu_ms": 20,
		"jump_threshold_sec": 1,
		"end_trigger_threshold_sec": 1,
		"proximity": {
			"smart-proximity": true,
			"refresh_proximity_interval_ms": 100,
			"smart_coolcpu_ms_v2": 50,
			"proximity_threshold_sec": 0.1,
			"proximity_threshold_percent": 200,
			"proximity_min_threshold_sec": 0.0,
			"proximity_max_threshold_sec": 1
		},
		"sync_offset_sec": 0.005,
		"VRR_R_bol": false,
		"VRR_bol": false
	}
},
"key_bindings": {
	"quit": ["q", "Q"],
	"refresh": "R",
	"scroll_up": "KEY_UP",
	"scroll_down": "KEY_DOWN",
	"time_decrease": ["-", "_"],
	"time_increase": ["=", "+"],
	"time_jump_increase": ["]"],
	"time_jump_decrease": ["["],
	"time_reset": "0",
	"align_cycle_forward": "a",
	"align_cycle_backward": "A",
	"align_left": "1",
	"align_center": "2",
	"align_right": "3"
}
```


---
### higher interval sync setting you might want, the default setting is actually not bad
```json
    "sync": {
      "refresh_interval_ms": 500,
      "coolcpu_ms": 200,
      "smart-tracking": 0,
      "bisect_offset": 0,
      "proximity_threshold": 0,
      "wrap_width_percent": 90,
      "smart_refresh_duration": 1,
      "smart_coolcpu_ms": 25,
      "jump_threshold_sec": 1,
      "end_trigger_threshold_sec": 1,
      "proximity": {
        "smart-proximity": true,
        "refresh_proximity_interval_ms": 10,
        "smart_coolcpu_ms_v2": 10,
        "proximity_threshold_sec": 0.1,
        "proximity_threshold_percent": 200,
        "proximity_min_threshold_sec": 0.0,
        "proximity_max_threshold_sec": 1.5
      },
      "sync_offset_sec": 0.001,
      "VRR_R_bol": false,
      "VRR_bol": false
    }
```