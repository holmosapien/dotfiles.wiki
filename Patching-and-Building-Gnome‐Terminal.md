I like copy-on-select in my terminal, but Gnome-Terminal does not offer this as an option. I have a patch to the source code that I can apply to provide copy-on-select, but upstream is updated infrequently enough that I forget how to apply the patches every time I need to.

Once the package files have been downloaded from the Ubuntu website, install the source dependencies:

```
# apt-get install devscripts equivs quilt
# mk-build-deps -i gnome-terminal_3.49.92-2ubuntu1.dsc
```

Now we can start patching.

```
# xz -cd gnome-terminal_3.49.92-2ubuntu1.debian.tar.xz | tar xvf -
# bzip2 -cd gnome-terminal_3.49.92.orig.tar.bz2 | tar xvf -
# cp -r debian gnome-terminal-3.49.92
# cd gnome-terminal-3.49.92/
# export QUILT_PATCHES=debian/patches
# quilt push -a
# quilt new gnome-terminal-clipboard.patch
# quilt add src/terminal-screen.cc
```

Now we can edit `src/terminal-screen.cc` to make our changes (see below).

``` 
# vim -b src/terminal-screen.cc
# quilt refresh
# quilt pop -a
```

Now we can build!

```
# dpkg-buildpackage -us -uc
```

Here are the contents of the patch:

```
Index: gnome-terminal-3.48.0/src/terminal-screen.cc
===================================================================
--- gnome-terminal-3.48.0.orig/src/terminal-screen.cc
+++ gnome-terminal-3.48.0/src/terminal-screen.cc
@@ -162,6 +162,8 @@ static void terminal_screen_system_font_
 static gboolean terminal_screen_popup_menu (GtkWidget *widget);
 static gboolean terminal_screen_button_press (GtkWidget *widget,
                                               GdkEventButton *event);
+static gboolean terminal_screen_button_release (GtkWidget *widget,
+                                                GdkEventButton *event);
 static void terminal_screen_hierarchy_changed (GtkWidget *widget,
                                                GtkWidget *previous_toplevel);
 static void terminal_screen_child_exited  (VteTerminal *terminal,
@@ -675,6 +677,7 @@ terminal_screen_class_init (TerminalScre
   widget_class->style_updated = terminal_screen_style_updated;
   widget_class->drag_data_received = terminal_screen_drag_data_received;
   widget_class->button_press_event = terminal_screen_button_press;
+  widget_class->button_release_event = terminal_screen_button_release;
   widget_class->popup_menu = terminal_screen_popup_menu;
   widget_class->hierarchy_changed = terminal_screen_hierarchy_changed;
 
@@ -2019,6 +2022,33 @@ terminal_screen_button_press (GtkWidget
   return FALSE;
 }
 
+static gboolean
+terminal_screen_button_release (GtkWidget      *widget,
+                                GdkEventButton *event)
+{
+  gboolean ret;
+
+  TerminalScreen *screen = TERMINAL_SCREEN (widget);
+  gboolean (* button_release_event) (GtkWidget*, GdkEventButton*) =
+    GTK_WIDGET_CLASS (terminal_screen_parent_class)->button_release_event;
+
+  ret = FALSE;
+  if (button_release_event) {
+    ret = button_release_event (widget, event);
+  }
+
+  if (event->button == 1) {
+    gboolean can_copy;
+
+    can_copy = vte_terminal_get_has_selection (VTE_TERMINAL (screen));
+
+    if (can_copy)
+      vte_terminal_copy_clipboard (VTE_TERMINAL (screen));
+  }
+
+  return ret;
+}
+
 /**
  * terminal_screen_get_current_dir:
  * @screen:
```