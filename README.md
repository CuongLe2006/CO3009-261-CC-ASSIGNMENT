# CO3009 – Two-Road Traffic Light System (XNUCLEO-F103RB)

Course project for Microprocessors – Microcontrollers (CO3009), Semester 1, academic year 2026-2027, Ho Chi Minh City University of Technology – VNU-HCM.

## Team Members

| Full name | Student ID |
|-----------|------------|
| Nguyễn Văn Lê Cường | 2452176 |
| Vũ Thiện Nhân | 2452888 |
| Nguyễn Đình Nguyên | 2452854 |

## Description

A traffic light system for a two-road intersection, running on the XNUCLEO-F103RB board (STM32F103RB):

- **Automatic mode**: the Red – Green – Amber lights of the two roads cycle alternately according to the configured durations.
- **Manual mode**: the user changes the light state with push buttons.
- **Tuning mode**: the Red / Green / Amber durations are adjusted with push buttons, with the values shown on the LCD.
- **Environment display**: temperature and humidity are read from the DHT20 sensor and shown on the LCD.
- **O(1) scheduler**: `SCH_Add_Task`, `SCH_Delete_Task`, `SCH_Update` (O(1)) and `SCH_Dispatch_Tasks`; one-shot tasks are supported.

## Project Structure

```
IDE/Core/Inc/   global.h  scheduler.h  software_timer.h  button.h  traffic_light.h
                dht20.h  lcd.h  display.h  fsm_automatic.h  fsm_manual.h
                fsm_tuning.h  fsm_mode.h
IDE/Core/Src/   corresponding .c files
```

## Naming Conventions

- File names: lowercase, words joined with underscores (e.g. `fsm_automatic.c`).
- Function names: `<module>_<action>()` where possible (e.g. `traffic_set()`, `fsm_mode_run()`).
- Commits: one meaningful change per commit, with a clear message (e.g. `scheduler: add one-shot task support`).

## Build and Flash

1. Open STM32CubeIDE and choose **File → Import → Existing Projects into Workspace**, then select the `IDE` folder of the repository.
2. Check `IDE/Assignment.ioc`: the board must be NUCLEO-F103RB and **System Core → SYS → Debug** must be set to **Serial Wire**.
3. Build the project with **Project → Build Project**.
4. Connect the board over USB and flash it with **Run → Debug / Run**.

## Usage

Four push buttons are used: BTN1 (D8), BTN2 (D7), BTN3 (D9), BTN4 (D10). Every mode change sets both roads to RED and resets all software timers.

**BTN1 (all modes):** switches mode in the order Automatic → Manual → Tuning → Automatic.

| Mode | BTN2 | BTN3 | BTN4 |
|------|------|------|------|
| Automatic | not used | not used | not used |
| Manual | next light state | not used | not used |
| Tuning | save the field being edited and go to the next one (RED → AMBER → GREEN → RED) | +1 second (hold to repeat) | −1 second (hold to repeat) |

**Automatic:** the two roads cycle through Red – Green – Amber with the configured durations (default RED 5 s, GREEN 3 s, AMBER 2 s). The LCD shows the light and the remaining seconds of each road on the first row and the temperature and humidity on the second row.

**Manual:** starts with both roads RED. Each press of BTN2 moves to the next state: Road 1 RED / Road 2 GREEN → Road 1 RED / Road 2 AMBER → Road 1 GREEN / Road 2 RED → Road 1 AMBER / Road 2 RED → back to the first state. Both roads are never GREEN at the same time.

**Tuning:** starts by editing RED. The light being edited blinks on both roads and the LCD shows the field and its value, plus the three saved durations. Values stay between 1 and 99 seconds and always satisfy RED = GREEN + AMBER, so the allowed range of each field depends on the other two. Pressing BTN1 leaves Tuning and discards the value that has not been saved with BTN2.

## Submitted Version

Tag: `v1.0-final`
