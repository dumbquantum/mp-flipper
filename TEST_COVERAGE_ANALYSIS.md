# Test Coverage Analysis

## Executive Summary

The mp-flipper project exposes **55+ functions** and **150+ constants** across 14 modules to MicroPython users. The existing "tests" in `examples/` are **manual demonstration scripts** — none contain assertions, none use a testing framework, and none have automated pass/fail detection. This document maps the full API surface against existing coverage and proposes priority areas for improvement.

---

## Current State of Testing

### Testing Infrastructure

| Aspect | Status |
|--------|--------|
| Testing framework | **None** (no pytest, unittest, or similar) |
| Assertion count | **0** across all 25 test files |
| CI/CD pipeline | **None** |
| Automated pass/fail | **None** — all tests require manual/visual/auditory verification |
| Test location | `examples/` directory (mixed with non-test examples) |

### Verification Methods Used

| Method | File Count | Examples |
|--------|-----------|----------|
| Manual/Visual (canvas, LED) | 11 | `flipperzero_canvas_test.py`, `flipperzero_light_test.py` |
| Manual/Auditory (speaker) | 2 | `flipperzero_speaker_test.py`, `flipperzero_speaker_note_test.py` |
| Manual/Tactile (vibro) | 1 | `flipperzero_vibro_test.py` |
| Manual/Interactive (dialog) | 1 | `flipperzero_dialog_message_test.py` |
| Print output (no checking) | 5 | `hello_test.py`, `greeter_test.py`, `rand_test.py` |
| Expected failure (no catching) | 2 | `import_error_test.py`, `raise_test.py` |
| No verification at all | 3 | `gc_test.py`, `overflow_test.py`, `sleep_test.py` |

---

## API Coverage Map

### Functions WITH Some Test Coverage

These functions are exercised in at least one example file, but with no automated verification:

| Module | Function | Covered In |
|--------|----------|------------|
| ADC | `adc_read_pin_value()` | `flipperzero_adc_test.py` |
| ADC | `adc_read_pin_voltage()` | `flipperzero_adc_test.py` |
| Canvas | `canvas_clear()` | `flipperzero_adc_test.py`, `flipperzero_canvas_test.py`, `flipperzero_draw_on_input_test.py` |
| Canvas | `canvas_update()` | `flipperzero_adc_test.py`, `flipperzero_canvas_test.py`, `flipperzero_draw_on_input_test.py` |
| Canvas | `canvas_set_color()` | `flipperzero_canvas_test.py`, `flipperzero_draw_on_input_test.py` |
| Canvas | `canvas_set_text()` | `flipperzero_adc_test.py`, `flipperzero_canvas_test.py`, `flipperzero_draw_on_input_test.py` |
| Canvas | `canvas_draw_dot()` | `flipperzero_canvas_test.py` |
| Canvas | `canvas_draw_line()` | `infrared_signal_viewer.py` (example, not test) |
| Canvas | `canvas_draw_frame()` | `tic_tac_toe.py` (example, not test) |
| Canvas | `canvas_set_text_align()` | `tic_tac_toe.py` (example, not test) |
| Canvas | `canvas_width()` | `infrared_signal_viewer.py` (example, not test) |
| Dialog | `dialog_message_set_header()` | `flipperzero_dialog_message_test.py` |
| Dialog | `dialog_message_set_text()` | `flipperzero_dialog_message_test.py` |
| Dialog | `dialog_message_set_button()` | `flipperzero_dialog_message_test.py` |
| Dialog | `dialog_message_show()` | `flipperzero_dialog_message_test.py` |
| GPIO | `gpio_init_pin()` | `flipperzero_gpio_test.py`, `flipperzero_gpio_input_test.py`, `flipperzero_gpio_interrupt_test.py`, `flipperzero_adc_test.py` |
| GPIO | `gpio_set_pin()` | `flipperzero_gpio_test.py`, `flipperzero_gpio_input_test.py`, `flipperzero_gpio_interrupt_test.py` |
| GPIO | `gpio_get_pin()` | `flipperzero_gpio_input_test.py` |
| GPIO | `@on_gpio` decorator | `flipperzero_gpio_interrupt_test.py` |
| Infrared | `infrared_receive()` | `flipperzero_infrared_test.py` |
| Infrared | `infrared_transmit()` | `flipperzero_infrared_test.py` |
| Input | `@on_input` decorator | `flipperzero_input_test.py`, `flipperzero_draw_on_input_test.py` |
| Light | `light_set()` | `flipperzero_light_test.py` |
| Light | `light_blink_start()` | `flipperzero_light_test.py` |
| Light | `light_blink_set_color()` | `flipperzero_light_test.py` |
| Light | `light_blink_stop()` | `flipperzero_light_test.py` |
| PWM | `pwm_start()` | `flipperzero_pwm_test.py` |
| Speaker | `speaker_start()` | `flipperzero_speaker_test.py`, `flipperzero_speaker_note_test.py` |
| Speaker | `speaker_set_volume()` | `flipperzero_speaker_test.py`, `flipperzero_speaker_note_test.py` |
| Speaker | `speaker_stop()` | `flipperzero_speaker_test.py`, `flipperzero_speaker_note_test.py` |
| Vibro | `vibro_set()` | `flipperzero_vibro_test.py` |

### Functions with ZERO Test Coverage

These functions exist in the API but are never exercised in any test or example:

| Module | Function | Risk |
|--------|----------|------|
| Canvas | `canvas_height()` | Low |
| Canvas | `canvas_set_font()` | Low |
| Canvas | `canvas_draw_box()` | Medium — rounded box drawing untested |
| Canvas | `canvas_draw_circle()` | Medium — circle drawing untested |
| Canvas | `canvas_draw_disc()` | Medium — filled circle untested |
| GPIO | `gpio_deinit_pin()` | **High** — resource cleanup never tested |
| Infrared | `infrared_is_busy()` | Medium — concurrency guard untested |
| PWM | `pwm_stop()` | **High** — resource cleanup never tested |
| PWM | `pwm_is_running()` | Medium — state query untested |
| UART | Full module (class methods) | **High** — only a basic read example exists (`uart.py`, not a test) |
| File I/O | `read()`, `readline()`, `readlines()` | **High** — only `write()` and `close()` exercised in `open.py` |
| File I/O | `seek()`, `tell()` | **High** — file positioning never tested |
| File I/O | Context manager (`with` statement) | Medium |
| Logging | `getEffectiveLevel()` | Low |
| Logging | `level` property | Low |
| Random | `random()`, `randrange()`, `choice()`, `getrandbits()`, `uniform()` | Medium — only `seed()` and `randint()` tested |

---

## Proposed Improvements — Prioritized

### Priority 1: Establish a Testing Framework (Foundation)

**Problem**: There is no infrastructure for automated testing. Every test requires a human with a Flipper Zero device.

**Recommendation**: Introduce a two-tier testing strategy:

1. **Host-side unit tests** using Python's `unittest` or `pytest` that can run without hardware. This requires creating mock/stub implementations of the `flipperzero` C module. Target: test pure-Python logic (argument validation, state management, type checking in the MicroPython port layer).

2. **On-device integration test runner** — a script that runs on the Flipper, executes tests, and reports pass/fail via console output or a file. This already partially exists in the example scripts but lacks assertions.

**Files to create**:
- `tests/` directory (separate from `examples/`)
- `tests/conftest.py` or `tests/test_runner.py` for on-device test harness
- `tests/mocks/flipperzero.py` for host-side mock module

### Priority 2: Resource Cleanup Functions (High Risk)

**Problem**: `gpio_deinit_pin()` and `pwm_stop()` are never tested. These handle hardware resource cleanup. If they silently fail, pins and PWM channels could be left in undefined states, potentially causing hardware conflicts or power drain.

**Recommendation**: Add tests that verify:
- `gpio_deinit_pin()` properly releases a pin after `gpio_init_pin()`
- `pwm_stop()` stops PWM output after `pwm_start()`
- Re-initialization after deinitialization works correctly
- Double-deinit doesn't crash

### Priority 3: UART Module (No Dedicated Test)

**Problem**: The UART module exposes a full class interface (`read`, `readline`, `readlines`, `write`, `flush`, `close`, context manager) but the only example (`uart.py`) demonstrates a basic read loop. None of the UART class methods are verified in a test file.

**Recommendation**: Create `flipperzero_uart_test.py` covering:
- `uart_open()` with both `UART_MODE_LPUART` and `UART_MODE_USART`
- `write()` + `read()` roundtrip (loopback test with TX/RX connected)
- `readline()` with line-delimited data
- `readlines()` with multi-line data
- Context manager (`with` statement) for automatic cleanup
- `close()` idempotence
- Error behavior on closed UART

### Priority 4: File I/O Module (Minimal Coverage)

**Problem**: `open.py` only exercises `open()`, `write()`, and `close()`. The read path (`read()`, `readline()`, `readlines()`), file positioning (`seek()`, `tell()`), and the context manager interface are untested.

**Recommendation**: Create `flipperzero_fileio_test.py` covering:
- Write then read roundtrip for both text and binary modes
- `readline()` and `readlines()` with multi-line content
- `seek()` and `tell()` for random access
- Context manager (`with open(...) as f:`)
- Error conditions: opening non-existent files, writing to read-only files
- File modes: `'r'`, `'w'`, `'a'`, `'rb'`, `'wb'`

### Priority 5: Canvas Drawing Primitives (Partial Coverage)

**Problem**: Only `canvas_draw_dot()` and `canvas_set_text()` are tested in dedicated test files. The shape primitives (`canvas_draw_box`, `canvas_draw_frame`, `canvas_draw_circle`, `canvas_draw_disc`, `canvas_draw_line`) are only used in example apps, not tests.

**Recommendation**: Create `flipperzero_canvas_shapes_test.py` that exercises:
- `canvas_draw_line()` — horizontal, vertical, diagonal
- `canvas_draw_box()` — with and without rounded corners
- `canvas_draw_frame()` — with and without rounded corners
- `canvas_draw_circle()` and `canvas_draw_disc()` — various radii
- `canvas_set_font()` — both `FONT_PRIMARY` and `FONT_SECONDARY`
- `canvas_width()` and `canvas_height()` — verify expected display dimensions (128x64)
- Boundary conditions: coordinates at 0, at max width/height, negative values

### Priority 6: Error and Edge Case Testing

**Problem**: No test validates error behavior. There are no tests for invalid arguments, out-of-range values, null/None inputs, or operations on uninitialized resources.

**Recommendation**: Create `error_handling_test.py` covering:
- GPIO operations on uninitialized pins
- ADC read on non-ADC-capable pins
- PWM with invalid frequency/duty cycle values
- Speaker with out-of-range volume values
- Canvas drawing with out-of-bounds coordinates
- `gpio_init_pin()` with invalid mode/pull/speed combinations
- Operations after resource cleanup (use-after-deinit)

### Priority 7: Random Module (Mostly Untested)

**Problem**: Only `seed()` and `randint()` are tested. The functions `random()`, `randrange()`, `choice()`, `getrandbits()`, and `uniform()` have zero coverage.

**Recommendation**: Add `random_test.py` (or extend `rand_test.py`) with:
- `random()` returns values in [0.0, 1.0)
- `randrange()` respects start/stop/step parameters
- `choice()` returns element from provided list
- `getrandbits()` returns correct bit-width values
- `uniform()` returns values within specified bounds
- Seeded reproducibility: same seed produces same sequence

### Priority 8: Add Assertions to Existing Tests

**Problem**: Every existing test relies on manual observation. Even simple verifiable outcomes (like `canvas_width() == 128`) have no assertions.

**Recommendation**: Retrofit assertions into existing test files where possible:
- `rand_test.py`: assert `randint(a, b)` returns values where `a <= result <= b`
- `dict_test.py`: assert dictionary length equals expected count
- `greeter_test.py`: assert `str(Greeter("world"))` equals `"hello world!"`
- `import_test.py`: assert the imported class works correctly
- `gc_test.py`: verify memory stats before/after collection
- `overflow_test.py`: assert list length equals expected value
- `sleep_test.py`: measure elapsed time and assert approximate correctness

### Priority 9: Logging Module (Example Only)

**Problem**: `logger.py` exists as an example but is not a test. It calls most logging functions but doesn't verify any behavior.

**Recommendation**: Create `logging_test.py` that verifies:
- `setLevel()` + `getEffectiveLevel()` consistency
- Messages below threshold are suppressed
- Format string substitution works correctly
- All log level constants have correct values

### Priority 10: CI/CD Integration

**Problem**: There is no automated build or test pipeline. Tests can only be run manually on hardware.

**Recommendation**:
- Add a GitHub Actions workflow for host-side tests (pure Python logic with mocks)
- Add a build verification step (`make build-fap` succeeds)
- Add linting (flake8/mypy) for the Python stub files in `flipperzero/`
- Consider adding type-checking validation of the stubs against the C implementation

---

## Coverage Summary Table

| Module | Functions | Tested | Untested | Coverage |
|--------|-----------|--------|----------|----------|
| ADC | 2 | 2 | 0 | 100%* |
| Canvas | 13 | 7 | 6 | 54%* |
| Dialog | 4 | 4 | 0 | 100%* |
| GPIO | 5 + decorator | 4 | 1 | 80%* |
| Infrared | 3 | 2 | 1 | 67%* |
| Input | decorator | 1 | 0 | 100%* |
| Light | 4 | 4 | 0 | 100%* |
| PWM | 3 | 1 | 2 | 33%* |
| Speaker | 3 | 3 | 0 | 100%* |
| UART | 1 + 8 methods | 2 | 7 | 22%* |
| Vibro | 1 | 1 | 0 | 100%* |
| File I/O | 1 + 16 methods | 3 | 14 | 18%* |
| Logging | 7 | 6 | 1 | 86%* |
| Random | 7 | 2 | 5 | 29%* |
| **Total** | **~78** | **~42** | **~37** | **~54%*** |

*\* "Tested" means the function is called in an example script — not that behavior is verified. Effective verified coverage is **0%** since no assertions exist.*

---

## Conclusion

The most impactful improvements, in order, are:

1. **Build testing infrastructure** — without a framework and CI, no other improvement is sustainable
2. **Test resource cleanup** (`gpio_deinit_pin`, `pwm_stop`) — unverified cleanup risks hardware bugs
3. **Test UART and File I/O** — two of the most complex modules have the least coverage
4. **Add assertions to existing tests** — quick win that turns demonstrations into actual tests
5. **Test error conditions** — no negative testing exists anywhere in the project
