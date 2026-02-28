# M5Stack UIFlow Skill for Claude Code

A Claude Code agent skill for deploying and debugging MicroPython firmware on **M5Stack CoreS3 SE**, **Core2**, and **Core2 for AWS** using UIFlow 2.0.

## What This Skill Does

When you're working with M5Stack firmware in Claude Code, this skill automatically activates and gives Claude deep knowledge of:

- **Audio playback** — PCM formats, `Speaker.playRaw()` gotchas, PSRAM streaming, chunked playback, voice TTS integration
- **Touch handling** — ghost touch filtering (CoreS3 SE hardware defect), debouncing, layout zones
- **Display** — ILI9342C color codes, text sizing, flicker-free timer updates, `setTextColor()` bugs
- **Transport modes** — WiFi polling, USB serial bridge, demo mode
- **Device onboarding** — M5Burner flashing, boot_option NVS config, Thonny file upload, CH9102 driver setup
- **Serial bridge** — protocol, DTR reset prevention, command parity, Thonny port conflicts
- **Cross-device portability** — confirmed zero-change portability between CoreS3 SE and Core2

## Install

Copy the skill folder into your project:

```bash
# From your project root
mkdir -p .claude/skills
cp -r m5stack-uiflow-skill/.claude/skills/m5stack-uiflow .claude/skills/
```

Or clone and symlink:

```bash
git clone https://github.com/ishamehra/m5stack-uiflow-skill.git
ln -s "$(pwd)/m5stack-uiflow-skill/.claude/skills/m5stack-uiflow" .claude/skills/m5stack-uiflow
```

## Supported Devices

| Device | SoC | Speaker | USB | Status |
|--------|-----|---------|-----|--------|
| CoreS3 SE | ESP32-S3 (LX7) | AW88298 Smart PA | Native USB OTG | Tested |
| Core2 | ESP32-D0WDQ6 (LX6) | NS4168 | CH9102F UART | Tested |
| Core2 for AWS | ESP32-D0WDQ6 (LX6) | NS4168 | CH9102F UART | Tested |

All devices run UIFlow 2.0 MicroPython with the same high-level API (`M5.Lcd`, `M5.Speaker`, `M5.Touch`).

## Skill Structure

```
.claude/skills/m5stack-uiflow/
├── SKILL.md                          # Core procedures (324 lines)
└── references/
    ├── audio.md                      # Audio playback deep dive
    ├── audio-streaming.md            # Detailed audio debugging logs
    ├── hardware.md                   # Device comparison, onboarding, portability
    └── serial-bridge.md              # Serial bridge, BLE, iOS integration, architecture
```

The main SKILL.md stays lean with essential procedures. Reference files are loaded by Claude only when needed (progressive disclosure).

## Key Problems This Skill Solves

**"Why does `Speaker.playRaw()` cut off my audio?"**
It silently truncates buffers over ~1MB. The skill teaches Claude to feed audio in 1MB chunks from PSRAM.

**"Why does my CoreS3 SE register phantom touches?"**
Hardware defect at x=58, y=202. The skill includes the 30px dead zone filter pattern.

**"Why can't I upload files with mpremote?"**
CoreS3 SE's native USB is incompatible with mpremote/ampy/rshell. The skill guides Claude to use Thonny instead.

**"Why does my serial bridge reset the ESP32 on connect?"**
pyserial asserts DTR by default. The skill shows the DTR=False pattern to prevent reset loops.

**"Why is `boot_option=0` breaking serial mode?"**
Auto-run uses raw REPL which redirects stdout away from USB serial. The skill explains the NVS fix.

## Built From Real Hardware Debugging

This skill was built from months of hands-on development with M5Stack devices in the [Microsteps](https://github.com/ishamehra/jump-start) project — a routine coaching app with a hardware companion tile. Every pattern and gotcha comes from real bugs encountered and solved.

## License

MIT
