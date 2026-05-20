# Algo Signal Alerts — MQL4 Script

A MetaTrader 4 script that constructs a **composite synthetic index** from three configurable market instruments and fires alerts on significant upward or downward shifts.

---

## Overview

Rather than monitoring a single instrument, this script averages the closing prices of three indices (default: US500, US30, NASDAQ) into one composite value each cycle. When the composite shifts beyond a configurable threshold, it triggers sound, email, or push notifications — giving you a multi-market momentum view in a single alert stream.

---

## Features

- **Multi-instrument composite** — equal-weight average of three symbols via `iClose()`
- **Threshold-based alerting** — fires only on meaningful shifts to reduce noise
- **Three notification channels:** sound alert, email, and mobile push
- **Configurable symbols and timeframe**
- **Lightweight loop** — polls once per minute (`Sleep(60000)`)
- Logs all events to the MT4 **Experts** tab

---

## How It Works

1. Every minute, `iClose()` fetches the latest close for each of the three symbols
2. The three values are averaged into a single composite reading
3. The composite is compared to the previous cycle's value:
   - Delta ≥ `AlertThreshold` and rising → **Upward Shift Detected**
   - Delta ≥ `AlertThreshold` and falling → **Downward Shift Detected**
4. Enabled notification channels fire and the event is printed to the Experts log

---

## Input Parameters

| Parameter         | Type            | Default     | Description                                      |
|-------------------|-----------------|-------------|--------------------------------------------------|
| `Index1`          | string          | `US500`     | First index symbol                               |
| `Index2`          | string          | `US30`      | Second index symbol                              |
| `Index3`          | string          | `NASDAQ`    | Third index symbol                               |
| `Timeframe`       | ENUM_TIMEFRAMES | `PERIOD_H1` | Chart timeframe for analysis                     |
| `LookbackPeriod`  | int             | `14`        | Lookback period for moving average calculation   |
| `AlertThreshold`  | double          | `2.0`       | Minimum composite shift to trigger alert         |
| `EnableAlerts`    | bool            | `true`      | Fire an on-screen/sound alert                    |
| `EnableEmail`     | bool            | `false`     | Send an email notification                       |
| `EnablePush`      | bool            | `false`     | Send a mobile push notification                  |

---

## Installation

1. Copy `Algo_Signal_Alerts_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from the Navigator → Scripts panel
4. Configure inputs and click **OK**

> **Note:** Symbol names must match exactly as they appear in your broker's Market Watch.

> **Note:** For email/push, configure **Tools → Options → Notifications** in MT4.

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)
- All three symbols available in Market Watch

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
