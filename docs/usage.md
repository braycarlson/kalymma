# Usage

This page describes how to create an overlay, draw to it and handle its input.

This example displays a dark rectangle in the top right corner of the screen:

```zig
var runtime: kalymma.Runtime = undefined;

try runtime.init(.{});
defer runtime.deinit();

const status = try runtime.surface_create(.{
    .anchor = .top_right,
    .height = 64,
    .margin = 16,
    .name = "status",
    .width = 256,
});

defer runtime.surface_destroy(status);

@memset(runtime.surface_frame(status), 0xFF102030);

try runtime.surface_show(status);
try runtime.surface_present(status);
```

`surface_frame` returns the pixel buffer of the overlay in ARGB format. Call `surface_present` to display the changes. An overlay cannot be resized.

A `Runtime` requires about 1.4 MB. Do not copy or move it after `init`.

## Input

`events_subscribe` registers a callback that is called from another thread when an event is available. Use the callback to wake your own thread, and call `events_poll` there to read the events:

```zig
runtime.events_subscribe(Waker, &waker, Waker.on_wake);
defer runtime.events_unsubscribe();

var list = kalymma.Event.List.init();

while (waker.wait()) {
    _ = runtime.events_poll(&list);

    for (list.slice()) |event| {
        if (event.input == .key_down) return;
    }
}
```

| Event | Description |
|---|---|
| `pointer_move` | The pointer was moved. |
| `pointer_down` | A mouse button was pressed. |
| `pointer_up` | A mouse button was released. |
| `pointer_leave` | The pointer left the overlay. |
| `key_down` | A key was pressed. |
| `focus_lost` | The overlay lost the keyboard focus. |
| `monitors_changed` | A monitor was added, removed or moved. |

## Shades

A shade is a rectangle with a solid color. It can be used to dim an area of the screen or to select a region:

```zig
const shade = try runtime.shade_create(.{ .color = 0x99000000, .rect = rect });
defer runtime.shade_destroy(shade);

try runtime.shade_place(shade, moved);
```

Mouse input passes through a shade, unless `interactive` is true. An interactive shade receives mouse and keyboard input, and displays the cursor that is set in `.cursor`. `examples/shade.zig` uses an interactive shade to draw a region with the mouse.

## Tint

`tint_apply` blends a color with the content of all monitors, including the Start menu and the taskbar. It is only available on Windows. Call `tint_is_supported` first.

## Monitors

`monitors_list` returns the name and the position of each monitor. The `primary` field is always false with the Wayland layer shell, because Wayland does not provide this information.

## Testing

`kalymma.RuntimeType(kalymma.Fake)` has the same functions as `kalymma.Runtime`, but it does not require a display. Use `runtime.platform.inject` to send input. To test an error, call `runtime.platform.fault.arm(.surface_show)`.
