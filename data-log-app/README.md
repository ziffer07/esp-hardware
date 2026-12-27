## Esp32 In-built LED toggle code

In this code we write logic to turn on and off the LED which is at pin2 on ESP32 board.

We have used Embassy here, so it is much easier than using timer from esp_hal crate for which we had to create an Instant and then check for time elapsed. This gives us the built in toggle.

### Packages

```rust
use embassy_executor::Spawner;
use embassy_time::{Duration, Timer};
use esp_hal::clock::CpuClock;
use esp_hal::timer::timg::TimerGroup;
use esp_hal::gpio::{Level, Output, OutputConfig};
use log::{error, info};
```

We have used embassy-rtos, embassy executor and embassy-time. These will come in the prewritten code if you build the project used ``` esp-generate --chip esp32 <project-name> ```. In here check the embassy option and these features will be unlocked.

We need to add esp_hal crates Level, Output and OutputConfig functionality manually in order for the code to know which pin we are targetting. Without Hardware Abstraction Layer, this will be changing the bit by finding the memory address of the pin manually.


### Panic Handler

```rust
#[panic_handler]
fn panic(panic_info: &core::panic::PanicInfo) -> ! {
    error!("{}", panic_info);
    loop {}
}
```
We need a panic handler, similar to any other chip using rust embedded, we need this for our program to run. It comes prewritten with the code above.

### Bootloader

```rust
esp_bootloader_esp_idf::esp_app_desc!();
```
The ESP-IDF bootloader expects an Application Description structure to be located at a specific address. Failure to include this description will result in confusing bootloader errors.

### Entrypoint
```rust
#[esp-rtos::main]
async fn main(spawner: Spawner) -> ! {
    // ...
}
```

If you are not using embassy you can use the esp-hal creates main macro ```#[main]``` but when using async feature we need the rtos functionality.

```rust
esp_println::logger::init_logger_from_env();

let config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
let peripherals = esp_hal::init(config);

let timg0 = TimerGroup::new(peripherals.TIMG0);
let sw_interrupt =
    esp_hal::interrupt::software::SoftwareInterruptControl::new(peripherals.SW_INTERRUPT);
esp_rtos::start(timg0.timer0, sw_interrupt.software_interrupt0);

info!("Embassy initialized!");

// TODO: Spawn some tasks
let _ = spawner;
```

This is initialization code, it is also prewritten when we do esp-generate by enabling embassy functionality. After this we add the led functionality.

```rust
let mut led = Output::new(peripherals.GPIO2, Level::High, OutputConfig::default());

loop {
    led.toggle();
    Timer::after(Duration::from_secs(5)).await;
}
```

Here, we use the Output from esp_hal and assign the led its peripheral and then its inital state. Then in the loop you toggle the led and add a delay of 5 seconds.

This is all the code that you need to turn led on and off on an esp32 chip