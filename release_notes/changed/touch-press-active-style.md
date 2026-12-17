gpui: Apply `active` and `group_active` styles while a touch may still become a
tap. A tap dispatches its mouse press only on release, so pressed styles never
showed for touch before; a pan or long press clears them.
