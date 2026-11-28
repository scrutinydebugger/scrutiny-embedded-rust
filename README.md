# Scrutiny Embedded Rust

Rust instrumentation library for [Scrutiny Debugger](https://scrutinydebugger.com/). Port of the C++ [scrutiny-embedded](https://github.com/scrutinydebugger/scrutiny-embedded) library.

`no_std`, no heap allocation. All buffers are provided by the application.

The library must be added to the firmware and called periodically. Data comes in and goes out through two byte streams; moving that data to and from the hardware (serial port, CAN bus, IP stack, etc.) is the responsibility of the integrator.

For the integration guide, see: https://scrutinydebugger.com/guide-instrumentation.html

## Troubleshooting

See the [troubleshooting guide online](https://scrutinydebugger.com/guide-instrumentation.html#troubleshooting).

## Installation

```toml
[dependencies]
scrutiny-embedded-rust = { git = "https://github.com/scrutinydebugger/scrutiny-embedded-rust", branch = "master" }
```

| Cargo feature       | Default | Description                                  |
|---------------------|---------|----------------------------------------------|
| `datalogging`       | yes     | Oscilloscope-like data capture               |
| `support_64bits`    | yes     | Adds 64-bit variable types                   |
| `protected_regions` | yes     | Forbidden / read-only memory ranges          |
| `std`               | no      | Test harness only. Not meant for production. |

## Example of integration

Bare-metal application with a serial port. `serial_read_byte()`, `serial_write()` and `micros()` stand for the board support package.

```rust
use scrutiny_embedded_rust::config::Config;
use scrutiny_embedded_rust::main_handler::MainHandler;
use static_cell::ConstStaticCell;   // For static buffers without "unsafe"

static RX_BUF: ConstStaticCell<[u8; 128]> = ConstStaticCell::new([0; 128]);
static TX_BUF: ConstStaticCell<[u8; 256]> = ConstStaticCell::new([0; 256]);

// The entry point is target specific (e.g. #[cortex_m_rt::entry]).
fn main() -> ! {
    // The communication buffers are the only mandatory configuration.
    let mut config = Config::new();
    config.set_buffers(RX_BUF.take(), TX_BUF.take());   // Panic if taken twice.
    config.max_bitrate = 100000; // Optional
    config.display_name = "MyBoard"; // Optional

    let Some(mut scrutiny) = MainHandler::new(config) else {
        loop {}
    };

    let mut last_us = micros();
    loop {
        if let Some(byte) = serial_read_byte() {
            scrutiny.receive_data(&[byte]);
        }

        let now_us = micros();
        let timestep_100ns = now_us.wrapping_sub(last_us).saturating_mul(10); // Timesteps are in 100ns units
        last_us = now_us;
        scrutiny.process(timestep_100ns);

        let mut out = [0u8; 32];
        let n = scrutiny.pop_data(&mut out);
        serial_write(&out[..usize::from(n)]);
    }
}
```

## Loops and datalogging

Each time domain of the application (task, ISR, etc.) that needs datalogging is declared with a loop handler. Loop handlers are `static` and run in their own time domain; they communicate with the `MainHandler` through a lock-free channel.

Variable-frequency loops require the timestep on every call. Datalogging is allowed on every loop by default; call `without_datalogging()` (`datalogging` feature) to disable it on a loop.

```rust
use scrutiny_embedded_rust::loop_handler::{FixedFreqLoopHandler, LoopHandler, VariableFreqLoopHandler};

static FAST: FixedFreqLoopHandler = FixedFreqLoopHandler::new("1kHz", 10_000); // Period in 100ns units
static SLOW: VariableFreqLoopHandler = VariableFreqLoopHandler::new("Background");
static LOOPS: [&LoopHandler; 2] = [FAST.handler(), SLOW.handler()];

static DL_BUF: ConstStaticCell<[u8; 4096]> = ConstStaticCell::new([0; 4096]);

fn configure(config: &mut Config) {
    config.set_loops(&LOOPS);
    config.set_datalogger_buffer(DL_BUF.take(), None);
}

// Interrupt declaration is target specific (e.g. #[interrupt]).
fn timer_1khz_isr() {
    FAST.process();
}

fn background_task(timestep_100ns: u32) {
    SLOW.process_with_time(timestep_100ns);
}
```

## Build-time configuration

Set as environment variables when building.

| Variable                               | Default     |
|----------------------------------------|-------------|
| `SCRUTINY_COMM_RX_TIMEOUT_US`          | `50000`     |
| `SCRUTINY_COMM_HEARTBEAT_TIMEOUT_US`   | `5000000`   |
| `SCRUTINY_REQUEST_MAX_PROCESS_TIME_US` | `100000`    |
| `SCRUTINY_DATALOGGING_MAX_SIGNAL`      | `32`        |
| `SCRUTINY_DATALOGGING_ENCODING`        | `raw`       |

## Development

```bash
cargo build
cargo test --all-features
cargo clippy --all-features -- -D warnings
```
