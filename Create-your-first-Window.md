# Examples
```rust
use winit::{
    dpi::{LogicalSize, PhysicalSize},
    event::{Event, WindowEvent},
    event_loop::{ControlFlow, EventLoop},
    window::{Window, WindowBuilder},
};

fn create_window() -> Window {
    let event_loop = EventLoop::new();
    let window = WindowBuilder::new()
        .with_title("My Window")
        .with_inner_size(LogicalSize::new(640, 480))
        .build(&event_loop)
        .unwrap();

    window
}
```

This code creates a window with the title "My Window" and an inner size of 640x480 pixels. It uses the winit crate to handle events and create the window.

You can customize the window by modifying the WindowBuilder before calling build(). For example, you can set the minimum and maximum size of the window, enable resizing, or set the window icon.

Note that this code only creates the window, but it doesn't show it on the screen or handle events. To do that, you need to call event_loop.run() in a loop and handle the events you are interested in. For example:

```rust
let mut window = create_window();

let mut last_size = window.inner_size();
event_loop.run(move |event, _, control_flow| {
    *control_flow = ControlFlow::Wait;

    match event {
        Event::WindowEvent {
            event: WindowEvent::CloseRequested,
            window_id,
        } if window_id == window.id() => *control_flow = ControlFlow::Exit,
        Event::WindowEvent {
            event: WindowEvent::Resized(PhysicalSize { width, height }),
            window_id,
        } if window_id == window.id() => {
            last_size = LogicalSize::new(width, height);
            window.set_inner_size(last_size);
        }
        Event::RedrawRequested(_) => {
            // Redraw the window contents here.
        }
        _ => (),
    }
});
```
This code creates the window and runs an event loop that waits for events. It handles the CloseRequested and Resized events to close the window and update its size, respectively. It also handles the RedrawRequested event to redraw the window contents.
