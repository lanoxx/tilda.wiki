# Styling in Tilda

Tilda supports styling of the Tilda window via CSS.

## General

Tilda reads a `style.css` file from `${XDG_CONFIG_DIR}/tilda`, for most users this should resolve to: `~/.config/tilda/style.css`.

It is possible to put custom CSS rules into this file to adjust the appearance of the tilda window or the wizard window.

## Special classes

The tilda main window can be selected via the `GtkWindow#Main` selector in CSS rules to avoid applying the style to the wizard window as well.

## Examples 


    /* applies to active tabs both in tilda main window and in the wizard */
    notebook tab:checked {} 

    /* applies only to active tabs of the tilda main window */
    GtkWindow#Main notebook tab:checked {}

## Debugging
To debug styling in Tilda the `GtkInspector` can be quite useful. It can be opened in normal GTK+ applications with `CTRL+SHIFT+I` or by running the application via `GDK_DEBUG=interactive <some app>`. However, on tilda and other terminal applications such as gnome-terminal using the shortcut does not quite work, because the shortcut is being intercepted by the VTE terminal widget and therefore never reaches the `GtkInspector`. A workaround for this is to right click on the tilda terminal to open the context menu and then press `CTRL+SHIFT+I`, this should open the GtkInspector.

Not that the GtkInspector needs to be enabled in [GSettings](https://wiki.gnome.org/Projects/GTK%2B/Inspector) or the shortcut will have no effect.