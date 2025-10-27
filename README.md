# Network Delay Configuration Files

This directory contains JSON configuration files for simulating network delays in HIL simulations.

## Available Configurations

### delay_config.json
**Progressive delay scenario** - Tests system response to increasing delays:
- 50ms delay from 5-15s (light network load)
- 150ms delay from 30-45s (moderate congestion)
- 300ms delay from 60-75s (heavy congestion)
- 500ms delay from 90-100s (severe delay)
- Bandwidth: 1e12 packets/s (effectively unlimited)

Use this for testing how the system handles progressively degrading network conditions.

### delay_config_no_delay.json
**Baseline configuration** - No delays applied:
- Empty delay periods array
- Bandwidth: 1e12 packets/s (unlimited)
- Use for baseline performance testing
- Compare against delayed scenarios

### delay_config_constant.json
**Constant delay scenario** - Consistent 100ms delay:
- 100ms mean delay throughout entire simulation
- 10ms standard deviation
- Bandwidth: 1e12 packets/s (unlimited)
- Use for testing system behavior under constant latency

### delay_config_bandwidth_limited.json
**Bandwidth-limited scenario** - Constrained network with packet drops:
- 200ms delay from 10-30s with bandwidth limit of 1000 packets/s
- 500ms delay from 40-60s with same bandwidth limit
- Expect packet drops due to bandwidth constraints
- Use for testing robustness under extreme network conditions

## Usage

Specify the delay config file relative to this directory when running simulations:

```bash
# Use progressive delays
./proj_HIL_teleopcity --delay_config network/delay_configs/delay_config.json

# Use constant delay
./proj_HIL_teleopcity --delay_config network/delay_configs/delay_config_constant.json

# Use no delay (baseline)
./proj_HIL_teleopcity --delay_config network/delay_configs/delay_config_no_delay.json

# Test bandwidth-limited scenario
./proj_HIL_teleopcity --delay_config network/delay_configs/delay_config_bandwidth_limited.json
```

## Creating Custom Configurations

Copy one of the existing files and modify it to suit your needs:

```bash
cp delay_config.json my_custom_config.json
# Edit my_custom_config.json with your delay periods
```

See the main documentation in `chrono-HIL/DELAY_CONFIG_README.md` for detailed format information.

## JSON Format

```json
{
  "description": "Description of scenario",
  "bandwidth_limit": 1e12,     // packets/s (optional, default: 1e12)
  "delay_periods": [
    {
      "start_time": 10.0,      // seconds (simulation time)
      "end_time": 20.0,        // seconds (simulation time)
      "delay_mean": 100.0,     // milliseconds
      "delay_stddev": 10.0,    // milliseconds (optional)
      "description": "Optional description"
    }
  ]
}
```

## Parameters Explained

### bandwidth_limit
- **Units**: Packets per second
- **Default**: 1e12 (effectively unlimited)
- **Purpose**: Simulates network bandwidth constraints
- **Effect**: Packets exceeding this rate will be dropped
- **Typical values**:
  - `1e12` - No bandwidth limit (delay-only testing)
  - `10000` - Moderate bandwidth constraint
  - `1000` - Severe bandwidth constraint (expect packet drops)

### Delay Periods
- `start_time`, `end_time`: **Seconds** of simulation time
- `delay_mean`, `delay_stddev`: **Milliseconds**
- Multiple periods can be defined
- Periods outside any configuration have zero delay

## Tips

- **High bandwidth (1e12)**: Focus on delay effects only
- **Low bandwidth (< 10000)**: Test packet loss scenarios
- **Combine delay + low bandwidth**: Realistic network degradation
- **Use logging**: Enable to see when packets are dropped
- **Progressive testing**: Start with low delays, increase gradually

## Understanding Bandwidth Limiting

The bandwidth calculation estimates network capacity based on:
- Queue size (how many packets are waiting)
- Expected delay (how long packets stay queued)

**Formula**: `bandwidth = queue_size * 8 / (delay_ms * 0.001)`

When bandwidth exceeds the limit, packets are dropped. This simulates:
- Network congestion
- Router buffer overflow
- Packet loss in constrained networks
