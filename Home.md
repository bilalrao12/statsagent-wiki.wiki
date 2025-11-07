> STATSAGENT: The Stats agent

<br>


### Usage
```

NAME:
   statsagent - StatsAgent

USAGE:
   statsagent [global options] command [command options]

VERSION:
   1.x.y

COMMANDS:
   help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --uuid                              Generate a UUID for use in configuration files (default: false)
   --check-config, -c                  Check if the configuration is valid and correct (default: false)
   --daemon, -d                        Run as a daemon command (default: false)
   --foreground, -n                    Run as a foreground process (default: false)
   --set-config value, -f value        Set configuration path (default: "/usr/local/statsagent/etc/statsagent.json")
   --pid-file value, -p value          Pid file
   --pcap value                        Import a Pcap file
   --debug value, -x value             Define Log level (debug, info, warn, error)
   --no-syslog, -l                     Disable logging to syslog (default: false)
   --stdout, -S                        Enable logging to stdout (default: false)
   --realtime-pcap, -r                 Replay a pcap in real-time (default: false)
   --reopen-pcap, -R                   Reopen a pcap file (default: false)
   --default-layer value, -L value     Set the default layer (ethernet, linux_sll, linux_sll2)
   --add-seconds-pcap value, -t value  Add seconds to pcap
   --module-params value, -M value     Set Module parameters
   --generate-new-config, -g           Generate a new configuration file on stdout (default: false)
   --generate-env-config, -e           Generate a new environment configuration file on stdout (default: false)
   --help, -h                          Show Help Menu (default: false)
   --print-version, -v                 Print the version of StatsAgent (default: false)
```

```mermaid

graph TD
    A[Network Traffic] -->|Capture| B[StatsAgent]
    B --> C{Protocol Parser}
    C -->|SIP| D[SIP Parser]
    C -->|RTP| E[RTP Parser]
    C -->|Other| F[Other Protocols]
    
    D -->|HEP3| G[HEP Encapsulation]
    E -->|HEP3| G
    F -->|HEP3| G
    
    G --> H{Output}
    H -->|TCP| I[HEP Server/HOMER]
    H -->|UDP| I
    
    B --> J[File Writer]
    J -->|PCAP| K[PCAP Files]
    J -->|RTP| L[RTP Files]
    
    M[Config File] --> B
    N[CLI Parameters] --> B

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#dfd,stroke:#333,stroke-width:2px
    style G fill:#fdd,stroke:#333,stroke-width:2px
    style I fill:#ddf,stroke:#333,stroke-width:2px
    style J fill:#ffd,stroke:#333,stroke-width:2px

```


## Architecture Overview

```mermaid
graph TD
    A[Network Traffic] -->|Capture| B[StatsAgent]
    B --> C{Protocol Parser}
    C -->|SIP| D[SIP Parser]
    C -->|RTP| E[RTP Parser]
    C -->|Other| F[Other Protocols]
    
    D -->|HEP3| G[HEP Encapsulation]
    E -->|HEP3| G
    F -->|HEP3| G
    
    G --> H{Output}
    H -->|TCP| I[HEP Server/HOMER]
    H -->|UDP| I
    
    B --> J[File Writer]
    J -->|PCAP| K[PCAP Files]
    J -->|RTP| L[RTP Files]
    
    M[Config File] --> B
    N[CLI Parameters] --> B

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#dfd,stroke:#333,stroke-width:2px
    style G fill:#fdd,stroke:#333,stroke-width:2px
    style I fill:#ddf,stroke:#333,stroke-width:2px
    style J fill:#ffd,stroke:#333,stroke-width:2px
```




---

# STATISTICS OVERVIEW

# Statistics System Overview

Comprehensive statistics system for VoIP traffic monitoring including SIP, RTP/RTCP, NGCP, and system-level packet statistics.

## System Components

### 1. SIP Statistics
SIP packet statistics with categorization by message types.

**Files:**
- `statsagent/sniffer/sipstats/sipstats.go`
- `statsagent/webservice/apirouter/sipstats.go`
- `statsagent/SIP_STATS_API.md`

**API Endpoints:**
- `GET /api/sip/stats` - get SIP statistics
- `POST /api/sip/stats/reset` - reset SIP statistics
- `POST /api/sip/stats/log` - force log
- `GET /api/sip/stats/interval` - logging interval
- `POST /api/sip/stats/file-output` - configure file output

**Categories:**
- **Call**: INVITE, BYE, ACK, CANCEL
- **Registration**: REGISTER, 200 OK for REGISTER
- **Options**: OPTIONS, 200 OK for OPTIONS
- **Notify**: NOTIFY, SUBSCRIBE
- **Info**: INFO, MESSAGE, PRACK
- **Other**: All other SIP methods

### 2. RTP Statistics
RTP/RTCP packet statistics with encryption detection.

**Files:**
- `statsagent/sniffer/rtpstats/rtpstats.go`
- `statsagent/webservice/apirouter/rtpstats.go`
- `statsagent/RTP_STATS_API.md`

**API Endpoints:**
- `GET /api/rtp/stats` - get RTP statistics
- `POST /api/rtp/stats/reset` - reset RTP statistics
- `POST /api/rtp/stats/log` - force log
- `GET /api/rtp/stats/interval` - logging interval
- `POST /api/rtp/stats/file-output` - configure file output

**Types:**
- **RTP-Plain**: Unencrypted RTP packets
- **RTP-SRTP**: Encrypted RTP packets
- **RTCP-Plain**: Unencrypted RTCP packets
- **RTCP-SRTP**: Encrypted RTCP packets

### 3. NGCP Statistics
Statistics for NGCP (Next Generation Control Protocol) packets for WebRTC.

**Files:**
- `statsagent/sniffer/ngcpstats/ngcpstats.go`
- `statsagent/webservice/apirouter/ngcpstats.go`
- `statsagent/NGCP_STATS_API.md`

**API Endpoints:**
- `GET /api/ngcp/stats` - get NGCP statistics
- `POST /api/ngcp/stats/reset` - reset NGCP statistics
- `POST /api/ngcp/stats/log` - force log
- `GET /api/ngcp/stats/interval` - logging interval
- `POST /api/ngcp/stats/file-output` - configure file output

**Packet Types:**
- **REQUEST-OFFER**: Requests with session offer
- **REQUEST-ANSWER**: Requests with offer response
- **REQUEST-DELETE**: Session deletion requests
- **REQUEST-PING**: Ping requests
- **RESPONSE-OK**: Confirmation responses
- **RESPONSE-PONG**: Pong responses

### 4. Global Statistics
Combined statistics including SIP, RTP/RTCP, NGCP, and system statistics.

**Files:**
- `statsagent/sniffer/globalstats/globalstats.go`
- `statsagent/webservice/apirouter/globalstats.go`
- `statsagent/GLOBAL_STATS_API.md`

**API Endpoints:**
- `GET /api/global/stats` - get global statistics
- `POST /api/global/stats/reset` - reset all statistics
- `POST /api/global/stats/log` - force log
- `GET /api/global/stats/interval` - logging interval
- `POST /api/global/stats/file-output` - configure file output

**Components:**
- **System**: Packets, drops, freeze, drop percentage, PPS
- **SIP**: SIP packet statistics
- **RTP**: RTP/RTCP packet statistics
- **NGCP**: NGCP packet statistics
- **Summary**: Overall summary

## Features

1. Automatic logging by timer
2. Counter reset after logging
3. File output (if enabled)

## File Formats

### JSON Format
Complete structured statistics for analysis and integration.

### CSV Format
Tabular format for analysis in Excel, Google Sheets, or other tools.

## Usage Examples

### Real-time Monitoring
```bash
# Global statistics
watch -n 10 'curl -s http://localhost:18090/api/global/stats | jq ".summary"'

# SIP statistics
watch -n 10 'curl -s http://localhost:18090/api/sip/stats | jq ".total"'

# RTP statistics
watch -n 10 'curl -s http://localhost:18090/api/rtp/stats | jq ".total"'

# NGCP statistics
watch -n 10 'curl -s http://localhost:18090/api/ngcp/stats | jq ".summary"'
```

### File Output Configuration
```bash
# Enable global statistics JSON output
curl -X POST http://localhost:18090/api/global/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/global_stats", "format": "json"}'

# Enable SIP statistics CSV output
curl -X POST http://localhost:18090/api/sip/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/sip_stats", "format": "csv"}'

# Enable RTP statistics JSON output
curl -X POST http://localhost:18090/api/rtp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/rtp_stats", "format": "json"}'

# Enable NGCP statistics JSON output
curl -X POST http://localhost:18090/api/ngcp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/ngcp_stats", "format": "json"}'
```

### Performance Analysis
```bash
# Packet drop percentage
curl -s http://localhost:18090/api/global/stats | jq '.system.drop_percentage'

# Processed SIP packet count
curl -s http://localhost:18090/api/global/stats | jq '.summary.sip_packets'

# RTP packet count
curl -s http://localhost:18090/api/global/stats | jq '.summary.rtp_packets'

# NGCP packet count
curl -s http://localhost:18090/api/global/stats | jq '.summary.ngcp_packets'

# Overall performance
curl -s http://localhost:18090/api/global/stats | jq '.system.packets_per_second'
```

## File Examples

### SIP Statistics (JSON)
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "sip_stats",
  "stats": {
    "Call": {
      "count": 120,
      "total_size": 19200
    },
    "Registration": {
      "count": 10,
      "total_size": 1600
    }
  },
  "summary": {
    "total_packets": 130,
    "total_bytes": 20800
  }
}
```

### RTP Statistics (JSON)
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "rtp_stats",
  "stats": {
    "RTP-Plain": {
      "count": 50000,
      "total_size": 8000000
    },
    "RTCP-Plain": {
      "count": 1000,
      "total_size": 80000
    }
  },
  "summary": {
    "total_packets": 51000,
    "total_bytes": 8080000
  }
}
```

### NGCP Statistics (JSON)
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "ngcp_stats",
  "stats": {
    "REQUEST-OFFER": {
      "count": 50,
      "total_size": 8000
    },
    "RESPONSE-OK": {
      "count": 50,
      "total_size": 8000
    }
  },
  "summary": {
    "total_packets": 100,
    "total_bytes": 16000
  }
}
```

### Global Statistics (JSON)
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "global_stats",
  "system": {
    "total_packets": 1000000,
    "total_drops": 150,
    "total_freeze_queue": 25,
    "drop_percentage": 0.015,
    "packets_per_second": 16666
  },
  "sip": {
    "stats": {
      "Call": {
        "count": 120,
        "total_size": 19200
      }
    },
    "total": {
      "count": 120,
      "total_size": 19200
    }
  },
  "rtp": {
    "stats": {
      "RTP-Plain": {
        "count": 50000,
        "total_size": 8000000
      }
    },
    "total": {
      "count": 50000,
      "total_size": 8000000
    }
  },
  "ngcp": {
    "stats": {
      "REQUEST-OFFER": {
        "count": 50,
        "total_size": 8000
      }
    },
    "total": {
      "count": 50,
      "total_size": 8000
    }
  },
  "summary": {
    "total_packets": 1000000,
    "total_drops": 150,
    "total_freeze": 25,
    "drop_percentage": 0.015,
    "sip_packets": 120,
    "sip_bytes": 19200,
    "rtp_packets": 50000,
    "rtp_bytes": 8000000,
    "ngcp_packets": 50,
    "ngcp_bytes": 8000,
    "total_processed_packets": 50170,
    "total_processed_bytes": 8027200
  }
}
```

### CSV Format Example
```csv
Timestamp,Type,System_Packets,System_Drops,System_Freeze,System_DropPercentage,System_PPS,SIP_Packets,SIP_Bytes,RTP_Packets,RTP_Bytes,NGCP_Packets,NGCP_Bytes,Total_Processed_Packets,Total_Processed_Bytes
2024-01-15T10:30:00Z,global_stats,1000000,150,25,0.015,16666,120,19200,50000,8000000,50,8000,50170,8027200
```

## Configuration

### Statistics Settings
```json
{
  "STATS_SETTINGS": {
    "Interval": "1m",
    "Enabled": true,
    "Path": "/usr/local/statsagent/stats",
    "Format": "csv"
  }
}
```

### Interval Options
- `"30s"` - every 30 seconds
- `"1m"` - every minute
- `"5m"` - every 5 minutes
- `"1h"` - every hour

### Format Options
- `"json"` - structured JSON format
- `"csv"` - tabular CSV format

## Integration

All statistics systems are integrated and can be accessed via:
- Individual APIs for specific statistics
- Global API for combined view
- File output for long-term analysis
- Real-time monitoring capabilities

## Monitoring and Alerting

### Key Metrics
- **Packet drop rate** - system health indicator
- **SIP call volume** - VoIP activity
- **RTP media flow** - media quality
- **NGCP WebRTC activity** - modern VoIP usage
- **Overall throughput** - system performance

### Alert Examples
```bash
# High drop rate alert
curl -s http://localhost:18090/api/global/stats | jq 'if .system.drop_percentage > 0.1 then "High drop rate: \(.system.drop_percentage)%" else "OK" end'

# Low SIP activity alert
curl -s http://localhost:18090/api/global/stats | jq 'if .summary.sip_packets < 10 then "Low SIP activity" else "SIP OK" end'

# RTP encryption check
curl -s http://localhost:18090/api/rtp/stats | jq 'if (.stats["RTP-SRTP"].count > 0) then "Encrypted RTP detected" else "No encrypted RTP" end'
```



---

# STATS CONFIGURATION

# StatsAgent Statistics Configuration

## Overview

StatsAgent now supports configurable statistics recording using parameters from the `stats_settings` section in the configuration.

## Configuration Parameters

### STATS_SETTINGS

```json
{
    "stats_settings": {
        "active": true,           // Enable/disable statistics
        "interval": "1m",         // Statistics recording interval
        "protocol": {             // Protocol-specific enable flags
            "sip": true,          // Enable SIP statistics
            "rtp": true,          // Enable RTP statistics
            "ngcp": true          // Enable NGCP statistics
        },
        "path": "/usr/local/statsagent/stats",  // Path for saving files
        "format": "csv"           // File format (csv or json)
    }
}
```

### Parameter Description

- **active** (bool, default: true): Main statistics enable flag
- **interval** (string, default: "1m"): Statistics recording interval in Go duration format (e.g., "30s", "1m", "5m", "1h")
- **protocol** (object): Protocol-specific enable flags
  - **sip** (bool, default: true): Enable SIP packet statistics collection
  - **rtp** (bool, default: true): Enable RTP packet statistics collection  
  - **ngcp** (bool, default: true): Enable NGCP packet statistics collection
- **path** (string, default: "/usr/local/statsagent/stats"): Path for saving statistics files
- **format** (string, default: "csv"): Statistics file format ("csv" or "json")

## Configuration Examples

### Basic Setup (all protocols, statistics every minute in CSV)

```json
{
    "stats_settings": {
        "active": true,
        "interval": "1m",
        "protocol": {
            "sip": true,
            "rtp": true,
            "ngcp": true
        },
        "path": "/usr/local/statsagent/stats",
        "format": "csv"
    }
}
```

### Statistics every 30 seconds in JSON

```json
{
    "stats_settings": {
        "active": true,
        "interval": "30s",
        "protocol": {
            "sip": true,
            "rtp": true,
            "ngcp": true
        },
        "path": "/usr/local/statsagent/stats",
        "format": "json"
    }
}
```

### Only SIP and RTP statistics, no NGCP

```json
{
    "stats_settings": {
        "active": true,
        "interval": "1m",
        "protocol": {
            "sip": true,
            "rtp": true,
            "ngcp": false
        },
        "path": "/usr/local/statsagent/stats",
        "format": "csv"
    }
}
```

### Only SIP statistics enabled

```json
{
    "stats_settings": {
        "active": true,
        "interval": "1m",
        "protocol": {
            "sip": true,
            "rtp": false,
            "ngcp": false
        },
        "path": "/usr/local/statsagent/stats",
        "format": "json"
    }
}
```

### Disable all statistics

```json
{
    "stats_settings": {
        "active": false,
        "interval": "1m",
        "protocol": {
            "sip": false,
            "rtp": false,
            "ngcp": false
        },
        "path": "/usr/local/statsagent/stats",
        "format": "csv"
    }
}
```

## File Formats

### CSV Format

Files are created with the name `stats_YYYY-MM-DD_HH-MM-SS.csv` and contain:

```csv
timestamp,interval,shard,rtp,rtcp,sip,sip_rtp
1640995200,1m,0,150,25,45,12
1640995200,1m,1,142,23,38,10
1640995200,1m,2,155,28,52,15
1640995200,1m,total,447,76,135,37
```

### JSON Format

Files are created with the name `stats_YYYY-MM-DD_HH-MM-SS.json` and contain:

```json
{
  "timestamp": 1640995200,
  "interval": "1m",
  "shard_0": {
    "rtp": 150,
    "rtcp": 25,
    "sip": 45,
    "sip_rtp": 12
  },
  "shard_1": {
    "rtp": 142,
    "rtcp": 23,
    "sip": 38,
    "sip_rtp": 10
  },
  "total": {
    "rtp": 447,
    "rtcp": 76,
    "sip": 135,
    "sip_rtp": 37
  }
}
```

## Logging

Statistics are also output to the log with INFO level:

```
{"level":"info","rtp":150,"rtcp":25,"sip":45,"index":0,"interval":"1m","message":"HashStructure Stats"}
```

## Notes

1. If `path` is empty, files are not created, but statistics are still output to the log
2. If `format` is not supported, JSON is used by default
3. The directory for files is created automatically if it doesn't exist
4. Statistics are collected across all shards and include total sums
5. The statistics thread can be stopped by setting `active: false` or `enabled: false`



---

# STATS CHANGES SUMMARY

# Statistics Functionality Changes Summary

## What was changed

### 1. Modification of `printStats()` function in `hashdata/hash_structure.go`

**Before:**
```go
func (h *HashStructure) printStats() {
    ticker := time.NewTicker(1 * time.Minute)
    for range ticker.C {
        // Logging statistics every minute
    }
}
```

**After:**
```go
func (h *HashStructure) printStats() {
    // Check configuration parameters
    if !raconfig.MainConfig.Setting.STATS_SETTINGS.Active || 
       !raconfig.MainConfig.Setting.STATS_SETTINGS.Enabled {
        return
    }

    // Parse interval from configuration
    interval, err := time.ParseDuration(raconfig.MainConfig.Setting.STATS_SETTINGS.Interval)
    if err != nil {
        // Fallback to 1 minute on error
        interval = 1 * time.Minute
    }

    ticker := time.NewTicker(interval)
    defer ticker.Stop()

    for range ticker.C {
        // Check that statistics are still active
        if !raconfig.MainConfig.Setting.STATS_SETTINGS.Active || 
           !raconfig.MainConfig.Setting.STATS_SETTINGS.Enabled {
            break
        }

        // Collect and write statistics
        stats := h.collectStats()
        // Console logging
        // File writing (if path is specified)
    }
}
```

### 2. Added new functions

#### `collectStats()` - statistics collection
- Collects statistics across all shards
- Calculates total sums
- Returns structured data

#### `writeStatsToFile()` - file writing
- Creates directory automatically
- Supports CSV and JSON formats
- Generates filenames with timestamps

#### `formatStatsAsCSV()` - CSV formatting
- Creates CSV files with headers
- Includes shard data and total sums

### 3. Using configuration parameters

The statistics thread now uses the following parameters from `STATS_SETTINGS`:

- **`active`** - main enable flag
- **`enabled`** - additional enable flag
- **`interval`** - recording interval (e.g., "30s", "1m", "5m")
- **`path`** - path for saving files
- **`format`** - file format ("csv" or "json")

## Benefits of changes

1. **Configuration flexibility** - interval can be changed without recompilation
2. **File writing** - statistics are saved for subsequent analysis
3. **Format support** - CSV for Excel analysis, JSON for programmatic processing
4. **Safety** - parameter validation checks
5. **Backward compatibility** - old configurations continue to work

## Usage examples

### Basic setup
```json
{
    "stats_settings": {
        "active": true,
        "interval": "1m",
        "enabled": true,
        "path": "/usr/local/statsagent/stats",
        "format": "csv"
    }
}
```

### Frequent statistics for debugging
```json
{
    "stats_settings": {
        "active": true,
        "interval": "10s",
        "enabled": true,
        "path": "/tmp/debug_stats",
        "format": "json"
    }
}
```

### Disable statistics
```json
{
    "stats_settings": {
        "active": false,
        "enabled": false
    }
}
```

## Changed files

- `hashdata/hash_structure.go` - main logic
- `STATS_CONFIGURATION.md` - documentation
- `test_stats_config.sh` - test script
- `STATS_CHANGES_SUMMARY.md` - this summary

## Testing

To test the new functionality, run:
```bash
./test_stats_config.sh
```

This script:
1. Creates a test configuration
2. Compiles StatsAgent
3. Runs with statistics every 10 seconds
4. Checks file creation
5. Shows statistics file contents



---

# SIP STATS API

# SIP Statistics API

API for obtaining SIP packet statistics with automatic logging and file output capability.

## Configuration

Statistics settings are managed through the `stats_settings` section in the configuration file:

```json
{
  "stats_settings": {
    "active": true,
    "interval": "1m",
    "enabled": false,
    "path": "/usr/local/statsagent/stats",
    "format": "csv"
  }
}
```

### Configuration Parameters

- **active** (bool) - enable/disable statistics collection (default: true)
- **interval** (string) - statistics logging interval (default: "1m")
- **enabled** (bool) - enable/disable file output (default: false)
- **path** (string) - path for saving statistics files (default: "/usr/local/statsagent/stats")
- **format** (string) - file format: "json" or "csv" (default: "csv")

## Automatic Logging

SIP packet statistics are automatically logged at the interval specified in the configuration. After logging, counters are reset for the next period.

### File Output

The system supports writing statistics to files in two formats:
- **JSON** - complete structured statistics
- **CSV** - tabular format for analysis in Excel/Google Sheets

#### File Output Configuration

```bash
# Enable JSON file output
curl -X POST http://localhost:18090/api/sip/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/sip_stats",
    "format": "json"
  }'

# Enable CSV file output
curl -X POST http://localhost:18090/api/sip/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/sip_stats",
    "format": "csv"
  }'

# Disable file output
curl -X POST http://localhost:18090/api/sip/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": false
  }'
```

#### File Structure

**JSON file** (`sip_stats_2024-01-15_10-30-00.json`):
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "total_stats": { ... },
  "by_type": { ... },
  "by_category": { ... },
  "summary": { ... }
}
```

**CSV file** (`sip_stats_2024-01-15_10-30-00.csv`):
```csv
timestamp,total_packets,total_bytes,unique_types,unique_categories,avg_packet_size,min_packet_size,max_packet_size
2024-01-15T10:30:00Z,1500,3072000,5,3,1024.00,256,2048

packet_type,count,total_size,min_size,max_size,avg_size,category
INVITE,800,1536000,512,2048,1280.00,Call Setup
REGISTER,200,409600,256,1024,512.00,Registration

category,count,total_size,min_size,max_size,avg_size
Call Setup,800,1536000,512,2048,1280.00
Registration,200,409600,256,1024,512.00
Others,500,1126400,256,2048,1024.00
```

### Log Format

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "total_stats": {
    "count": 1500,
    "total_size": 3072000,
    "min_size": 256,
    "max_size": 2048,
    "avg_size": 1024.0,
    "first_seen": "2024-01-15T10:29:00Z",
    "last_seen": "2024-01-15T10:30:00Z"
  },
  "by_type": {
    "INVITE": {
      "count": 800,
      "total_size": 1536000,
      "min_size": 512,
      "max_size": 2048,
      "avg_size": 1280.0,
      "first_seen": "2024-01-15T10:29:00Z",
      "last_seen": "2024-01-15T10:30:00Z",
      "category": "Call Setup"
    }
  },
  "by_category": {
    "Call Setup": {
      "count": 800,
      "total_size": 1536000,
      "min_size": 512,
      "max_size": 2048,
      "avg_size": 1280.0,
      "first_seen": "2024-01-15T10:29:00Z",
      "last_seen": "2024-01-15T10:30:00Z",
      "category": "Call Setup"
    }
  },
  "summary": {
    "total_packets": 1500,
    "total_bytes": 3072000,
    "unique_types": 5,
    "unique_categories": 3,
    "avg_packet_size": 1024.0,
    "min_packet_size": 256,
    "max_packet_size": 2048
  }
}
```

## Overview

StatsAgent now includes a global class for collecting and analyzing SIP packet statistics. The system automatically tracks all SIP packets passing through the agent and provides detailed statistics by packet types, categories, and sizes.

## Features

- **Automatic SIP packet detection** - system automatically detects SIP packets by their content
- **Type classification** - support for all major SIP methods (INVITE, REGISTER, ACK, BYE, CANCEL, etc.)
- **Categorization** - grouping packets by functional categories (Call Setup, Registration, Messaging, etc.)
- **Size statistics** - tracking minimum, maximum, and average packet sizes
- **Timestamps** - recording first and last appearance time for each packet type
- **Thread safety** - support for concurrent access from multiple goroutines
- **REST API** - HTTP endpoints for retrieving statistics

## API Endpoints

### 1. Get Overall Statistics
```
GET /api/sip/stats
```

**Response:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "total_stats": {
    "count": 1500,
    "total_size": 2048000,
    "min_size": 256,
    "max_size": 4096,
    "avg_size": 1365.33,
    "first_seen": "2024-01-15T09:00:00Z",
    "last_seen": "2024-01-15T10:30:00Z",
    "category": "Unknown"
  },
  "by_type": {
    "INVITE": {
      "count": 500,
      "total_size": 1024000,
      "min_size": 512,
      "max_size": 2048,
      "avg_size": 1024.0,
      "first_seen": "2024-01-15T09:00:00Z",
      "last_seen": "2024-01-15T10:25:00Z",
      "category": "Call Setup"
    },
    "REGISTER": {
      "count": 200,
      "total_size": 256000,
      "min_size": 256,
      "max_size": 512,
      "avg_size": 384.0,
      "first_seen": "2024-01-15T09:05:00Z",
      "last_seen": "2024-01-15T10:20:00Z",
      "category": "Registration"
    }
  },
  "by_category": {
    "Call Setup": {
      "count": 800,
      "total_size": 1536000,
      "min_size": 256,
      "max_size": 2048,
      "avg_size": 1280.0,
      "first_seen": "2024-01-15T09:00:00Z",
      "last_seen": "2024-01-15T10:25:00Z",
      "category": "Call Setup"
    }
  },
  "summary": {
    "total_packets": 1500,
    "total_bytes": 2048000,
    "unique_types": 8,
    "unique_categories": 5,
    "avg_packet_size": 1365.33,
    "min_packet_size": 256,
    "max_packet_size": 4096
  }
}
```

### 2. Get Statistics by Packet Type
```
GET /api/sip/stats/type/{type}
```

**Example:**
```
GET /api/sip/stats/type/INVITE
```

**Response:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "INVITE",
  "stats": {
    "count": 500,
    "total_size": 1024000,
    "min_size": 512,
    "max_size": 2048,
    "avg_size": 1024.0,
    "first_seen": "2024-01-15T09:00:00Z",
    "last_seen": "2024-01-15T10:25:00Z",
    "category": "Call Setup"
  }
}
```

### 3. Get Statistics by Category
```
GET /api/sip/stats/category/{category}
```

**Example:**
```
GET /api/sip/stats/category/Call%20Setup
GET /api/sip/stats/category/Registration
GET /api/sip/stats/category/Others
```

**Response:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "category": "Others",
  "stats": {
    "count": 150,
    "total_size": 76800,
    "min_size": 256,
    "max_size": 1024,
    "avg_size": 512.0,
    "first_seen": "2024-01-15T09:00:00Z",
    "last_seen": "2024-01-15T10:25:00Z",
    "category": "Others"
  }
}
```

### 4. Reset Statistics
```
POST /api/sip/stats/reset
```

**Response:**
```json
{
  "status": "success",
  "message": "SIP statistics reset successfully"
}
```

### 5. Force Log Statistics
```
POST /api/sip/stats/log
```

**Response:**
```json
{
  "status": "success",
  "message": "SIP statistics logged successfully",
  "timestamp": "2024-01-15T10:30:00Z",
  "stats": {
    "timestamp": "2024-01-15T10:30:00Z",
    "total_stats": { ... },
    "by_type": { ... },
    "by_category": { ... },
    "summary": { ... }
  }
}
```

### 6. Get Logging Interval Information
```
GET /api/sip/stats/interval
```

**Response:**
```json
{
  "interval": "1m",
  "description": "SIP statistics are logged every 1m",
  "auto_reset": true,
  "file_output": {
    "enabled": false,
    "path": "/usr/local/statsagent/stats",
    "format": "csv"
  }
}
```

### 7. Configure File Output
```
POST /api/sip/stats/file-output
```

**Request Body:**
```json
{
  "enabled": true,
  "path": "./logs/sip_stats",
  "format": "json"
}
```

**Response:**
```json
{
  "status": "success",
  "message": "SIP stats file output configured",
  "config": {
    "enabled": true,
    "path": "./logs/sip_stats",
    "format": "json"
  }
}
```

### 8. Get File Output Configuration
```
GET /api/sip/stats/file-output
```

**Response:**
```json
{
  "file_output_config": {
    "enabled": true,
    "path": "./logs/sip_stats",
    "format": "json"
  }
}
```

## Supported SIP Packet Types

### Methods (Requests)
- `INVITE` - connection establishment
- `REGISTER` - registration
- `ACK` - acknowledgment
- `BYE` - connection termination
- `CANCEL` - request cancellation
- `OPTIONS` - capabilities query
- `INFO` - informational messages
- `PRACK` - provisional acknowledgment
- `UPDATE` - session update
- `SUBSCRIBE` - event subscription
- `NOTIFY` - notifications
- `REFER` - redirection
- `MESSAGE` - instant messages
- `PUBLISH` - event publication

### Responses
- `200 OK` - successful response
- `201 Created` - created
- `202 Accepted` - accepted
- `3xx` - redirection
- `400 Bad Request` - bad request
- `401 Unauthorized` - unauthorized
- `403 Forbidden` - forbidden
- `404 Not Found` - not found
- `486 Busy Here` - busy here
- `603 Decline` - declined

## Packet Categories

- **Call Setup** - connection establishment (INVITE, ACK, PRACK, UPDATE)
- **Call Termination** - connection termination (BYE, CANCEL)
- **Registration** - registration (REGISTER)
- **Presence** - presence (PUBLISH)
- **Messaging** - messaging (MESSAGE)
- **Subscription** - subscription (SUBSCRIBE, NOTIFY)
- **Response** - responses (200, 201, 202)
- **Error** - errors (400, 401, 403, 404, 486, 603)
- **Others** - other methods (OPTIONS, INFO, REFER)
- **Unknown** - unknown types

## Usage in Code

### Getting Global Instance
```go
stats := sipstats.GetGlobalSIPStats()
```

### Recording Packet Statistics
```go
if sipstats.IsSIPPacket(payload) {
    packetType := sipstats.ParseSIPPacketType(payload)
    packetSize := sipstats.GetSIPPacketSize(payload)
    stats.RecordPacket(packetType, packetSize)
}
```

### Getting Statistics
```go
// Overall statistics
totalStats := stats.GetTotalStats()

// Statistics by types
allStats := stats.GetAllStats()
inviteStats := stats.GetStats(sipstats.INVITE)

// Statistics by categories
categoryStats := stats.GetStatsByCategory()
```

### Resetting Statistics
```go
stats.Reset()
```

## Configuration

SIP packet statistics are enabled by default and do not require additional configuration. The system automatically starts collecting statistics when processing SIP packets.

## Performance

- Statistics are collected with minimal overhead
- Uses thread-safe implementation with RWMutex
- Supports concurrent access from multiple goroutines
- Memory is used efficiently - statistics are stored in map with pointers

## Monitoring

For monitoring statistics performance, you can use standard Go metrics:
- Number of goroutines
- Memory usage
- Operation execution time

Statistics are automatically logged when accessing API endpoints.



---

# RTP STATS API

# RTP/RTCP Statistics API

API for obtaining RTP/RTCP packet statistics with automatic logging and file output capability.

## Configuration

Statistics settings are managed through the `stats_settings` section in the configuration file:

```json
{
  "stats_settings": {
    "active": true,
    "interval": "1m",
    "enabled": false,
    "path": "/usr/local/statsagent/stats",
    "format": "csv"
  }
}
```

### Configuration Parameters

- **active** (bool) - enable/disable statistics collection (default: true)
- **interval** (string) - statistics logging interval (default: "1m")
- **enabled** (bool) - enable/disable file output (default: false)
- **path** (string) - path for saving statistics files (default: "/usr/local/statsagent/stats")
- **format** (string) - file format: "json" or "csv" (default: "csv")

## Automatic Logging

RTP/RTCP packet statistics are automatically logged at the interval specified in the configuration. After logging, counters are reset for the next period.

### File Output

The system supports writing statistics to files in two formats:
- **JSON** - complete structured statistics
- **CSV** - tabular format for analysis in Excel/Google Sheets

#### File Output Configuration

```bash
# Enable JSON file output
curl -X POST http://localhost:18090/api/rtp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/rtp_stats",
    "format": "json"
  }'

# Enable CSV file output
curl -X POST http://localhost:18090/api/rtp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/rtp_stats",
    "format": "csv"
  }'

# Disable file output
curl -X POST http://localhost:18090/api/rtp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": false
  }'
```

## API Endpoints

### 1. Get Current RTP/RTCP Statistics
```
GET /api/rtp/stats
```

**Response:**
```json
{
  "stats": {
    "RTP-Plain": {
      "count": 120,
      "total_size": 19200
    },
    "RTCP-Plain": {
      "count": 10,
      "total_size": 800
    },
    "RTP-SRTP": {
      "count": 5,
      "total_size": 800
    }
  },
  "total": {
    "count": 135,
    "total_size": 20800
  },
  "description": "RTP/RTCP packet statistics with encryption type breakdown"
}
```

### 2. Reset RTP/RTCP Statistics
```
POST /api/rtp/stats/reset
```

**Response:**
```json
{
  "message": "RTP/RTCP statistics reset successfully",
  "stats": {}
}
```

### 3. Force Log Statistics
```
POST /api/rtp/stats/log
```

**Response:**
```json
{
  "message": "RTP/RTCP statistics logged and reset"
}
```

### 4. Get Logging Interval Information
```
GET /api/rtp/stats/interval
```

**Response:**
```json
{
  "interval": "1m",
  "description": "RTP/RTCP statistics are logged every 1m",
  "auto_reset": true,
  "file_output": {
    "enabled": false,
    "path": "/usr/local/statsagent/stats",
    "format": "csv"
  }
}
```

### 5. Configure File Output
```
POST /api/rtp/stats/file-output
```

**Request Body:**
```json
{
  "enabled": true,
  "path": "./logs/rtp_stats",
  "format": "json"
}
```

**Response:**
```json
{
  "message": "RTP file output configuration updated",
  "config": {
    "enabled": true,
    "path": "./logs/rtp_stats",
    "format": "json"
  }
}
```

### 6. Get File Output Configuration
```
GET /api/rtp/stats/file-output
```

**Response:**
```json
{
  "config": {
    "enabled": true,
    "path": "./logs/rtp_stats",
    "format": "json"
  }
}
```

## Packet Types

### RTP Packets
- **RTP-Plain**: Regular RTP packets without encryption
- **RTP-SRTP**: Encrypted RTP packets (SRTP)

### RTCP Packets
- **RTCP-Plain**: Regular RTCP packets without encryption
- **RTCP-SRTP**: Encrypted RTCP packets (SRTCP)

## Packet Type Detection

The system automatically determines packet type based on:
1. **RTP Version**: Must be 2 (first 2 bits = 10)
2. **Payload Type**: 
   - 0-127 for RTP packets
   - 200-207 for RTCP packets
3. **Encryption**: Header analysis to determine SRTP/SRTCP

## Statistics Files

### JSON Format
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "rtp_stats",
  "stats": {
    "RTP-Plain": {
      "count": 120,
      "total_size": 19200
    },
    "RTCP-Plain": {
      "count": 10,
      "total_size": 800
    }
  },
  "summary": {
    "total_packets": 130,
    "total_bytes": 20000
  }
}
```

### CSV Format
```csv
Timestamp,PacketType,EncryptionType,Count,TotalSize
2024-01-15T10:30:00Z,RTP,Plain,120,19200
2024-01-15T10:30:00Z,RTCP,Plain,10,800
```

## Usage Examples

### RTP Traffic Monitoring
```bash
# Get current statistics
curl http://localhost:18090/api/rtp/stats

# Enable file output
curl -X POST http://localhost:18090/api/rtp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/rtp_stats", "format": "json"}'

# Force log statistics
curl -X POST http://localhost:18090/api/rtp/stats/log
```

### Encrypted Traffic Analysis
```bash
# Get statistics for SRTP packets only
curl http://localhost:18090/api/rtp/stats | jq '.stats["RTP-SRTP"]'

# Reset statistics for new period
curl -X POST http://localhost:18090/api/rtp/stats/reset
```



---

# NGCP STATS API

# NGCP Statistics API

API for obtaining statistics on NGCP (Next Generation Control Protocol) packets with automatic logging and file output capability.

## Description

NGCP statistics track Next Generation Control Protocol packets used for WebRTC and other modern VoIP protocols.

### NGCP Packet Types
- **REQUEST** - requests from client to server
- **RESPONSE** - responses from server to client

### NGCP Commands
- **OFFER** - session offer (SDP offer)
- **ANSWER** - response to offer (SDP answer)
- **DELETE** - session deletion
- **OK** - confirmation
- **PING** - connection check
- **PONG** - ping response
- **UNKNOWN** - unknown command

## Automatic Logging

NGCP statistics are automatically logged at intervals specified in the configuration. After logging, counters are reset for the next period.

### File Output

The system supports writing statistics to files in two formats:
- **JSON** - complete structured statistics
- **CSV** - tabular format for analysis in Excel/Google Sheets

#### File Output Configuration

```bash
# Enable JSON file output
curl -X POST http://localhost:18090/api/ngcp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/ngcp_stats",
    "format": "json"
  }'

# Enable CSV file output
curl -X POST http://localhost:18090/api/ngcp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/ngcp_stats",
    "format": "csv"
  }'

# Disable file output
curl -X POST http://localhost:18090/api/ngcp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": false
  }'
```

## API Endpoints

### 1. Get NGCP Statistics
```
GET /api/ngcp/stats
```

**Response:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "ngcp_stats",
  "stats": {
    "REQUEST-OFFER": {
      "count": 50,
      "total_size": 8000
    },
    "REQUEST-ANSWER": {
      "count": 45,
      "total_size": 7200
    },
    "RESPONSE-OK": {
      "count": 95,
      "total_size": 15200
    },
    "REQUEST-PING": {
      "count": 10,
      "total_size": 1600
    },
    "RESPONSE-PONG": {
      "count": 10,
      "total_size": 1600
    }
  },
  "summary": {
    "total_packets": 210,
    "total_bytes": 33600
  }
}
```

### 2. Reset NGCP Statistics
```
POST /api/ngcp/stats/reset
```

**Response:**
```json
{
  "message": "NGCP statistics reset successfully",
  "stats": {
    "timestamp": "2024-01-15T10:30:00Z",
    "type": "ngcp_stats",
    "stats": {},
    "summary": {
      "total_packets": 0,
      "total_bytes": 0
    }
  }
}
```

### 3. Force Log NGCP Statistics
```
POST /api/ngcp/stats/log
```

**Response:**
```json
{
  "message": "NGCP statistics logged",
  "stats": {
    // Complete report (same as GET /api/ngcp/stats)
  }
}
```

### 4. Get Logging Interval Information
```
GET /api/ngcp/stats/interval
```

**Response:**
```json
{
  "interval": "1m",
  "description": "NGCP statistics are logged every 1m",
  "auto_reset": true,
  "file_output": {
    "enabled": false,
    "path": "/usr/local/statsagent/stats",
    "format": "csv"
  }
}
```

### 5. Configure File Output
```
POST /api/ngcp/stats/file-output
```

**Request Body:**
```json
{
  "enabled": true,
  "path": "./logs/ngcp_stats",
  "format": "json"
}
```

**Response:**
```json
{
  "message": "NGCP file output configuration updated",
  "config": {
    "enabled": true,
    "path": "./logs/ngcp_stats",
    "format": "json"
  }
}
```

### 6. Get File Output Configuration
```
GET /api/ngcp/stats/file-output
```

**Response:**
```json
{
  "config": {
    "enabled": true,
    "path": "./logs/ngcp_stats",
    "format": "json"
  }
}
```

## Data Structure

### Packet Type Statistics (stats)
Keys are formed as `{PACKET_TYPE}-{COMMAND_TYPE}`:
- **REQUEST-OFFER** - requests with session offer
- **REQUEST-ANSWER** - requests with offer response
- **REQUEST-DELETE** - session deletion requests
- **REQUEST-PING** - ping requests
- **RESPONSE-OK** - confirmation responses
- **RESPONSE-PONG** - pong responses
- and other combinations

### Summary Statistics (summary)
- **total_packets** (int64) - Total number of NGCP packets
- **total_bytes** (int64) - Total size of NGCP packets in bytes

## Statistics Files

### JSON Format
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "ngcp_stats",
  "stats": {
    "REQUEST-OFFER": {
      "count": 50,
      "total_size": 8000
    },
    "RESPONSE-OK": {
      "count": 50,
      "total_size": 8000
    }
  },
  "summary": {
    "total_packets": 100,
    "total_bytes": 16000
  }
}
```

### CSV Format
```csv
Timestamp,PacketType,CommandType,Count,TotalSize
2024-01-15T10:30:00Z,REQUEST,OFFER,50,8000
2024-01-15T10:30:00Z,RESPONSE,OK,50,8000
```

## Usage Examples

### NGCP Traffic Monitoring
```bash
# Get NGCP statistics
curl http://localhost:18090/api/ngcp/stats

# Enable file output
curl -X POST http://localhost:18090/api/ngcp/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/ngcp_stats", "format": "json"}'

# Force log statistics
curl -X POST http://localhost:18090/api/ngcp/stats/log
```

### NGCP Traffic Analysis
```bash
# Get only summary statistics
curl http://localhost:18090/api/ngcp/stats | jq '.summary'

# Get packet count
curl http://localhost:18090/api/ngcp/stats | jq '.summary.total_packets'

# Get statistics by packet types
curl http://localhost:18090/api/ngcp/stats | jq '.stats'

# Reset statistics for new period
curl -X POST http://localhost:18090/api/ngcp/stats/reset
```

### Real-time Monitoring
```bash
# Monitor every 10 seconds
watch -n 10 'curl -s http://localhost:18090/api/ngcp/stats | jq ".summary"'

# Monitor only packet count
watch -n 10 'curl -s http://localhost:18090/api/ngcp/stats | jq ".summary.total_packets"'

# Monitor by packet types
watch -n 10 'curl -s http://localhost:18090/api/ngcp/stats | jq ".stats"'
```

### WebRTC Traffic Analysis
```bash
# Get statistics for OFFER packets
curl -s http://localhost:18090/api/ngcp/stats | jq '.stats | to_entries | map(select(.key | contains("OFFER")))'

# Get statistics for ANSWER packets
curl -s http://localhost:18090/api/ngcp/stats | jq '.stats | to_entries | map(select(.key | contains("ANSWER")))'

# Get statistics for PING/PONG
curl -s http://localhost:18090/api/ngcp/stats | jq '.stats | to_entries | map(select(.key | contains("PING") or contains("PONG")))'
```

## Integration with Global Statistics

NGCP statistics are integrated into global statistics and available via:
```
GET /api/global/stats
```

In the global report, NGCP data is presented in the `ngcp` section:
```json
{
  "ngcp": {
    "stats": {
      "REQUEST-OFFER": {
        "count": 50,
        "total_size": 8000
      }
    },
    "total": {
      "count": 50,
      "total_size": 8000
    }
  },
  "summary": {
    "ngcp_packets": 50,
    "ngcp_bytes": 8000,
    "total_processed_packets": 100150,
    "total_processed_bytes": 16008000
  }
}
```

## NGCP Features

1. **WebRTC Support**: NGCP is used for WebRTC connections
2. **SDP Exchange**: OFFER/ANSWER packets contain SDP data
3. **ICE Candidates**: ICE support for NAT traversal
4. **Sessions**: Session lifecycle management via DELETE
5. **Connection Health**: PING/PONG for connection checking

## Performance Monitoring

### Key Metrics
- **OFFER packet count** - session creation activity
- **ANSWER packet count** - connection establishment success
- **DELETE packet count** - session termination
- **PING/PONG ratio** - connection health
- **Packet sizes** - data transfer volume

### Alerts
```bash
# Check for high DELETE packet count
curl -s http://localhost:18090/api/ngcp/stats | jq '.stats | to_entries | map(select(.key | contains("DELETE"))) | .[0].value.count'

# Check for missing PONG responses
curl -s http://localhost:18090/api/ngcp/stats | jq '(.stats | to_entries | map(select(.key | contains("PING"))) | .[0].value.count) - (.stats | to_entries | map(select(.key | contains("PONG"))) | .[0].value.count)'
```



---

# GLOBAL STATS API

# Global Statistics API

API for obtaining combined statistics including SIP, RTP/RTCP, NGCP, and system-level packet statistics with automatic logging and file output capability.

## Description

Global statistics provide a comprehensive view of all VoIP traffic processed by the system, combining data from multiple sources into a unified report.

### Components
- **System**: Packet drops, freeze queue, drop percentage, packets per second
- **SIP**: SIP packet statistics by categories
- **RTP**: RTP/RTCP packet statistics by encryption type
- **NGCP**: NGCP packet statistics by command type
- **Summary**: Combined totals and performance metrics

## Automatic Logging

Global statistics are automatically logged at intervals specified in the configuration. After logging, counters are reset for the next period.

### File Output

The system supports writing statistics to files in two formats:
- **JSON** - complete structured statistics
- **CSV** - tabular format for analysis in Excel/Google Sheets

#### File Output Configuration

```bash
# Enable JSON file output
curl -X POST http://localhost:18090/api/global/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/global_stats",
    "format": "json"
  }'

# Enable CSV file output
curl -X POST http://localhost:18090/api/global/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "path": "./logs/global_stats",
    "format": "csv"
  }'

# Disable file output
curl -X POST http://localhost:18090/api/global/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{
    "enabled": false
  }'
```

## API Endpoints

### 1. Get Global Statistics
```
GET /api/global/stats
```

**Response:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "global_stats",
  "system": {
    "total_packets": 1000000,
    "total_drops": 150,
    "total_freeze_queue": 25,
    "drop_percentage": 0.015,
    "packets_per_second": 16666
  },
  "sip": {
    "stats": {
      "Call": {
        "count": 120,
        "total_size": 19200
      },
      "Registration": {
        "count": 10,
        "total_size": 1600
      }
    },
    "total": {
      "count": 130,
      "total_size": 20800
    }
  },
  "rtp": {
    "stats": {
      "RTP-Plain": {
        "count": 50000,
        "total_size": 8000000
      },
      "RTCP-Plain": {
        "count": 1000,
        "total_size": 80000
      }
    },
    "total": {
      "count": 51000,
      "total_size": 8080000
    }
  },
  "ngcp": {
    "stats": {
      "REQUEST-OFFER": {
        "count": 50,
        "total_size": 8000
      },
      "RESPONSE-OK": {
        "count": 50,
        "total_size": 8000
      }
    },
    "total": {
      "count": 100,
      "total_size": 16000
    }
  },
  "summary": {
    "total_packets": 1000000,
    "total_drops": 150,
    "total_freeze": 25,
    "drop_percentage": 0.015,
    "sip_packets": 130,
    "sip_bytes": 20800,
    "rtp_packets": 51000,
    "rtp_bytes": 8080000,
    "ngcp_packets": 100,
    "ngcp_bytes": 16000,
    "total_processed_packets": 51230,
    "total_processed_bytes": 8116800
  }
}
```

### 2. Reset Global Statistics
```
POST /api/global/stats/reset
```

**Response:**
```json
{
  "message": "Global statistics reset successfully",
  "stats": {
    "timestamp": "2024-01-15T10:30:00Z",
    "type": "global_stats",
    "system": {
      "total_packets": 0,
      "total_drops": 0,
      "total_freeze_queue": 0,
      "drop_percentage": 0.0,
      "packets_per_second": 0
    },
    "sip": {
      "stats": {},
      "total": {
        "count": 0,
        "total_size": 0
      }
    },
    "rtp": {
      "stats": {},
      "total": {
        "count": 0,
        "total_size": 0
      }
    },
    "ngcp": {
      "stats": {},
      "total": {
        "count": 0,
        "total_size": 0
      }
    },
    "summary": {
      "total_packets": 0,
      "total_drops": 0,
      "total_freeze": 0,
      "drop_percentage": 0.0,
      "sip_packets": 0,
      "sip_bytes": 0,
      "rtp_packets": 0,
      "rtp_bytes": 0,
      "ngcp_packets": 0,
      "ngcp_bytes": 0,
      "total_processed_packets": 0,
      "total_processed_bytes": 0
    }
  }
}
```

### 3. Force Log Global Statistics
```
POST /api/global/stats/log
```

**Response:**
```json
{
  "message": "Global statistics logged",
  "stats": {
    // Complete report (same as GET /api/global/stats)
  }
}
```

### 4. Get Logging Interval Information
```
GET /api/global/stats/interval
```

**Response:**
```json
{
  "interval": "1m",
  "description": "Global statistics are logged every 1m",
  "auto_reset": true,
  "file_output": {
    "enabled": false,
    "path": "/usr/local/statsagent/stats",
    "format": "csv"
  }
}
```

### 5. Configure File Output
```
POST /api/global/stats/file-output
```

**Request Body:**
```json
{
  "enabled": true,
  "path": "./logs/global_stats",
  "format": "json"
}
```

**Response:**
```json
{
  "message": "Global file output configuration updated",
  "config": {
    "enabled": true,
    "path": "./logs/global_stats",
    "format": "json"
  }
}
```

### 6. Get File Output Configuration
```
GET /api/global/stats/file-output
```

**Response:**
```json
{
  "config": {
    "enabled": true,
    "path": "./logs/global_stats",
    "format": "json"
  }
}
```

## Data Structure

### System Statistics (system)
- **total_packets** (uint64) - Total packets received
- **total_drops** (uint64) - Total packets dropped
- **total_freeze_queue** (uint64) - Total packets in freeze queue
- **drop_percentage** (float64) - Drop percentage
- **packets_per_second** (uint64) - Packets per second

### SIP Statistics (sip)
- **stats** - Statistics by SIP categories (Call, Registration, etc.)
- **total** - Total SIP statistics

### RTP Statistics (rtp)
- **stats** - Statistics by RTP types (RTP-Plain, RTP-SRTP, etc.)
- **total** - Total RTP statistics

### NGCP Statistics (ngcp)
- **stats** - Statistics by NGCP command types (REQUEST-OFFER, etc.)
- **total** - Total NGCP statistics

### Summary Statistics (summary)
- **total_packets** (uint64) - Total system packets
- **total_drops** (uint64) - Total system drops
- **total_freeze** (uint64) - Total system freeze
- **drop_percentage** (float64) - System drop percentage
- **sip_packets** (int64) - Total SIP packets
- **sip_bytes** (int64) - Total SIP bytes
- **rtp_packets** (int64) - Total RTP packets
- **rtp_bytes** (int64) - Total RTP bytes
- **ngcp_packets** (int64) - Total NGCP packets
- **ngcp_bytes** (int64) - Total NGCP bytes
- **total_processed_packets** (int64) - Total processed packets
- **total_processed_bytes** (int64) - Total processed bytes

## Statistics Files

### JSON Format
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "type": "global_stats",
  "system": {
    "total_packets": 1000000,
    "total_drops": 150,
    "total_freeze_queue": 25,
    "drop_percentage": 0.015,
    "packets_per_second": 16666
  },
  "sip": {
    "stats": {
      "Call": {
        "count": 120,
        "total_size": 19200
      }
    },
    "total": {
      "count": 120,
      "total_size": 19200
    }
  },
  "rtp": {
    "stats": {
      "RTP-Plain": {
        "count": 50000,
        "total_size": 8000000
      }
    },
    "total": {
      "count": 50000,
      "total_size": 8000000
    }
  },
  "ngcp": {
    "stats": {
      "REQUEST-OFFER": {
        "count": 50,
        "total_size": 8000
      }
    },
    "total": {
      "count": 50,
      "total_size": 8000
    }
  },
  "summary": {
    "total_packets": 1000000,
    "total_drops": 150,
    "total_freeze": 25,
    "drop_percentage": 0.015,
    "sip_packets": 120,
    "sip_bytes": 19200,
    "rtp_packets": 50000,
    "rtp_bytes": 8000000,
    "ngcp_packets": 50,
    "ngcp_bytes": 8000,
    "total_processed_packets": 50170,
    "total_processed_bytes": 8027200
  }
}
```

### CSV Format
```csv
Timestamp,Type,System_Packets,System_Drops,System_Freeze,System_DropPercentage,System_PPS,SIP_Packets,SIP_Bytes,RTP_Packets,RTP_Bytes,NGCP_Packets,NGCP_Bytes,Total_Processed_Packets,Total_Processed_Bytes
2024-01-15T10:30:00Z,global_stats,1000000,150,25,0.015,16666,120,19200,50000,8000000,50,8000,50170,8027200
```

## Usage Examples

### Global Traffic Monitoring
```bash
# Get global statistics
curl http://localhost:18090/api/global/stats

# Enable file output
curl -X POST http://localhost:18090/api/global/stats/file-output \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "path": "./logs/global_stats", "format": "json"}'

# Force log statistics
curl -X POST http://localhost:18090/api/global/stats/log
```

### Performance Analysis
```bash
# Get only summary statistics
curl http://localhost:18090/api/global/stats | jq '.summary'

# Get system performance
curl http://localhost:18090/api/global/stats | jq '.system'

# Get drop percentage
curl http://localhost:18090/api/global/stats | jq '.system.drop_percentage'

# Get packets per second
curl http://localhost:18090/api/global/stats | jq '.system.packets_per_second'

# Reset statistics for new period
curl -X POST http://localhost:18090/api/global/stats/reset
```

### Real-time Monitoring
```bash
# Monitor every 10 seconds
watch -n 10 'curl -s http://localhost:18090/api/global/stats | jq ".summary"'

# Monitor system performance
watch -n 10 'curl -s http://localhost:18090/api/global/stats | jq ".system"'

# Monitor drop percentage
watch -n 10 'curl -s http://localhost:18090/api/global/stats | jq ".system.drop_percentage"'

# Monitor packets per second
watch -n 10 'curl -s http://localhost:18090/api/global/stats | jq ".system.packets_per_second"'
```

### Traffic Analysis by Protocol
```bash
# Get SIP traffic summary
curl -s http://localhost:18090/api/global/stats | jq '.sip.total'

# Get RTP traffic summary
curl -s http://localhost:18090/api/global/stats | jq '.rtp.total'

# Get NGCP traffic summary
curl -s http://localhost:18090/api/global/stats | jq '.ngcp.total'

# Compare protocol volumes
curl -s http://localhost:18090/api/global/stats | jq '{sip: .summary.sip_packets, rtp: .summary.rtp_packets, ngcp: .summary.ngcp_packets}'
```

### System Health Monitoring
```bash
# Check drop rate
curl -s http://localhost:18090/api/global/stats | jq 'if .system.drop_percentage > 0.1 then "High drop rate: \(.system.drop_percentage)%" else "Drop rate OK: \(.system.drop_percentage)%" end'

# Check freeze queue
curl -s http://localhost:18090/api/global/stats | jq 'if .system.total_freeze_queue > 100 then "High freeze queue: \(.system.total_freeze_queue)" else "Freeze queue OK: \(.system.total_freeze_queue)" end'

# Check overall performance
curl -s http://localhost:18090/api/global/stats | jq 'if .system.packets_per_second > 10000 then "High throughput: \(.system.packets_per_second) PPS" else "Throughput: \(.system.packets_per_second) PPS" end'
```

## Integration with Individual Statistics

Global statistics integrate data from individual statistics systems:

### SIP Integration
- Aggregates data from `/api/sip/stats`
- Includes all SIP categories and totals
- Provides unified view of SIP traffic

### RTP Integration
- Aggregates data from `/api/rtp/stats`
- Includes all RTP/RTCP types and totals
- Provides unified view of media traffic

### NGCP Integration
- Aggregates data from `/api/ngcp/stats`
- Includes all NGCP command types and totals
- Provides unified view of WebRTC traffic

### System Integration
- Integrates with afpacket sniffer statistics
- Provides system-level performance metrics
- Correlates with application-level statistics

## Performance Monitoring

### Key Metrics
- **System drop rate** - overall system health
- **Packets per second** - system throughput
- **Freeze queue** - system congestion
- **Protocol distribution** - traffic mix analysis
- **Total processed packets** - application workload

### Alert Examples
```bash
# High drop rate alert
curl -s http://localhost:18090/api/global/stats | jq 'if .system.drop_percentage > 0.1 then "ALERT: High drop rate \(.system.drop_percentage)%" else "OK" end'

# Low throughput alert
curl -s http://localhost:18090/api/global/stats | jq 'if .system.packets_per_second < 1000 then "ALERT: Low throughput \(.system.packets_per_second) PPS" else "OK" end'

# High freeze queue alert
curl -s http://localhost:18090/api/global/stats | jq 'if .system.total_freeze_queue > 100 then "ALERT: High freeze queue \(.system.total_freeze_queue)" else "OK" end'

# Protocol imbalance alert
curl -s http://localhost:18090/api/global/stats | jq 'if (.summary.rtp_packets / .summary.total_processed_packets) > 0.95 then "ALERT: High RTP ratio" else "Protocol mix OK" end'
```

## Correlation Analysis

Global statistics enable correlation analysis between different traffic types:

### Call Quality Correlation
```bash
# Correlate SIP calls with RTP media
curl -s http://localhost:18090/api/global/stats | jq '{
  sip_calls: .sip.stats.Call.count,
  rtp_packets: .summary.rtp_packets,
  ratio: (.summary.rtp_packets / .sip.stats.Call.count)
}'
```

### WebRTC vs Traditional VoIP
```bash
# Compare NGCP vs SIP activity
curl -s http://localhost:18090/api/global/stats | jq '{
  traditional_voip: .summary.sip_packets,
  webrtc: .summary.ngcp_packets,
  webrtc_ratio: (.summary.ngcp_packets / (.summary.sip_packets + .summary.ngcp_packets))
}'
```

### System Performance Impact
```bash
# Analyze system performance vs traffic load
curl -s http://localhost:18090/api/global/stats | jq '{
  total_packets: .system.total_packets,
  processed_packets: .summary.total_processed_packets,
  drop_rate: .system.drop_percentage,
  efficiency: (.summary.total_processed_packets / .system.total_packets)
}'
```



---

# CONFIGURATION

# StatsAgent Configuration Documentation


## Socket Settings
```json
{
  "socket": [{
    "name": "default",              // Socket name
    "active": true,                 // Enable/disable socket
    "socket_type": "afpacket",      // Socket type: afpacket, pcap
    "device": "any",                // Network interface
    "snap_len": 8192,              // Packet snapshot length
    "promisc": true,               // Promiscuous mode
    "tcp_reasm": true,             // TCP reassembly
    "ipfragments": true,           // IP fragments handling
    "websocket_detection": false,   // WebSocket detection
    "vxlan_detection": false,      // VXLAN detection
    "erspan": false,               // ERSPAN support
    "filter": "",                  // BPF filter
    "capture_mode": ["SIP","RTP"]  // Capture modes
  }]
}
```


## Protocol Settings
```json
{
  "protocol": [{
    "name": "sip",                // Protocol name
    "filter": "port 5060",        // Protocol-specific BPF filter
    "min_port": 5060,            // Minimum port number
    "max_port": 5061,            // Maximum port number
    "protocol": ["udp", "tcp"],  // Transport protocols
    "description": "SIP protocol configuration" // Description
  },
  {
    "name": "rtp",
    "filter": "",
    "min_port": 10000,
    "max_port": 20000,
    "protocol": ["udp"],
    "description": "RTP protocol configuration"
  }]
}
```
# The protocol section defines protocol-specific configurations:
- name: Protocol identifier
- filter: BPF filter specific to this protocol
- min_port/max_port: Port range for protocol detection
- protocol: List of transport protocols (udp, tcp)
- description: Optional description of the protocol configuration
- Common protocol configurations include:
- SIP (Session Initiation Protocol)
- RTP (Real-time Transport Protocol)
- RTCP (RTP Control Protocol)
- WebRTC
- Custom protocols can be added as needed


## Log Settings
```json
{
  "log_settings": {
    "active": true,               // Enable logging
    "timestamp": true,            // Add timestamps
    "path": "/usr/local/statsagent/log", // Log path
    "level": "error",            // Log level
    "stdout": true,              // Output to stdout
    "json": false,               // JSON format
    "syslog": false             // System logging
  }
}

```

## Stats Settings

```json
{
  "stats_settings": {
        "active": true,
        "interval": "1m",
        "enabled": false,
        "path": "/usr/local/statsagent/stats",
        "format": "csv"
    }
}

```


## HTTP Settings
```json
{
  "http_settings": {
    "active": true,              // Enable HTTP server
    "host": "0.0.0.0",          // Address
    "port": 18090,               // Port
    "api_prefix": "",           // API prefix
    "debug": false             // Debug mode
  }
}
```


## System Settings
```json
{
  "system_settings": {
    "hostname": "hostname",     // Host name
    "node_name": "node",       // Node name
    "daemon": false,           // Daemon mode
    "pid_file": "/var/run/statsagent.pid" // PID file
  }
}
```

## Prometheus Settings
```json
{
  "prometheus_settings": {
    "active": false,           // Enable Prometheus
    "host": "0.0.0.0",        // Address
    "port": 8008              // Port
  }
}
```



### Notes:

- All time intervals are specified in Go duration format (e.g., "10s", "1m", "6h")
- Ports must be in range 1-65535
- IP addresses can be specified in both IPv4 and IPv6 format
- File paths should be absolute
- Default values are shown in the examples above
- Configuration can be overridden using environment variables with prefix STATSAGENT_



---

# SECURITY

# Security Policy

## Supported Versions

The following versions of our project receive security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously and appreciate your efforts to responsibly disclose them. If you discover a security issue, please report it to us via email at **support@qxip.net**.

### What to Expect
- We will acknowledge receipt of your report ASAP and/or within **48 working hours**.
- We will investigate the issue and provide updates on our progress every **5 business days**.
- If the vulnerability is confirmed, we will work to develop and release a fix as soon as possible.
- We will notify you once the issue has been resolved and publicly disclose it in a responsible manner.

Please refrain from disclosing vulnerabilities publicly until we have had an opportunity to address them. We appreciate your cooperation in making our projects secure for everyone.



---

# LICENSE

THIS SOFTWARE IS EXCLUSIVE PROPERTY OF QXIP BV (C) 2025. ALL RIGHTS RESERVED.

1. Any use, reproduction, distribution, modification, or public display of the software is strictly prohibited without prior written consent from QXIP BV.

2. Restrictions

- You may not copy, reproduce, or distribute the software in any form without a valid license or agreement with QXIP BV.
- Reverse engineering, decompiling, or attempting to derive the source code of the software is strictly forbidden.
- You may not license, sublicense, sell, or lease the software to any third party without a written permission.

3. Ownership

- All rights, title, and interest in the software remain the exclusive property of QXIP BV. 
- This license does not grant you any intellectual property rights beyond those expressly stated.