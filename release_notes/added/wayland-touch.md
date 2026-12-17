gpui_platform_linux: Deliver touch screen input on Wayland. Taps, pans with
momentum, long presses and touch drags now work like on the other touch
platforms instead of reaching the app only as an emulated pointer, when the
compositor offers one.
