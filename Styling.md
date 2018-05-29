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

Here is a more comprehensive example to get you started:

    /* #Main is the Tilda window. */
    GtkWindow#Main notebook {
        padding: 0px;
    }

     GtkWindow#Main notebook tab {
        padding: 5px;
    }

    /* The following rules affect both the tilda window and the wizard.
     * Note that GtkLabel has a transparent background by default, to style the
     * background for a tab, the style must be applied to the tab and tab:active
     * selectors.
     */
    notebook tab GtkLabel {
         padding-left: 15px;
         padding-right: 15px;
         color: #C5C5C5;       /* text color of non-active tabs */
    }

    notebook tab {
        background-color: #303030; /* background color of non-active tabs */
    }   

    notebook tab:checked {
        background-color: #D0F0A0;  /* background color of active tabs */
    }   

    .notebook tab GtkLabel {
        color: #000;                /* text-color of active tabs */
    }   

## Debugging
To debug styling in Tilda the `GtkInspector` can be quite useful. It can be opened in normal GTK+ applications with `CTRL+SHIFT+I` or by running the application via `GDK_DEBUG=interactive <some app>`. However, on tilda and other terminal applications such as gnome-terminal using the shortcut does not quite work, because the shortcut is being intercepted by the VTE terminal widget and therefore never reaches the `GtkInspector`. A workaround for this is to right click on the tilda terminal to open the context menu and then press `CTRL+SHIFT+I`, this should open the GtkInspector.

Not that the GtkInspector needs to be enabled in [GSettings](https://wiki.gnome.org/Projects/GTK%2B/Inspector) or the shortcut will have no effect.