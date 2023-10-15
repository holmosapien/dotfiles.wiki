I like copy-on-select in my terminal, but Gnome-Terminal does not offer this as an option. I have a patch to the source code that I can apply to provide copy-on-select, but upstream is updated infrequently enough that I forget how to apply the patches every time I need to.

## Ubuntu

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

Now we can apply the patch to `src/terminal-screen.cc` to make our changes (see patch below). After the patch has been applied, `refresh` to commit the patch list and then `pop` to restore the source tree to its original state.

``` 
# quilt refresh
# quilt pop -a
```

Now we can build!

```
# dpkg-buildpackage -us -uc
```

## Fedora

```
# dnf install 'dnf-command(download)' fedora-packager gcc rpmdevtools
# dnf download --source gnome-terminal
# rpm -i gnome-terminal-3.48.1-2.fc39.src.rpm
```

Now we need to copy the clipboard patch to the rpmbuild `SOURCES` directory.

```
# cat >  $HOME/rpmbuild/SOURCES/gnome-terminal-clipboard.patch
...
```

We also need to update `$HOME/rpmbuild/SPECS/gnome-terminal.spec` to add the patch. In this example, we're adding the clipboard patch as `Patch1`, since `Patch0` was the highest numbered patch:

```
Patch0:  gnome-terminal-cntr-ntfy-autottl-ts.patch
Patch1:  gnome-terminal-clipboard.patch
```

Now we can build!

```
# yum-builddep gnome-terminal
# rpmbuild -bb $HOME/rpmbuild/SPECS/gnome-terminal.spec
```

## Clipboard Patch

```
diff -c -r gnome-terminal-3.42.2-orig/src/terminal-screen.cc gnome-terminal-3.42.2/src/terminal-screen.cc
*** gnome-terminal-3.42.2-orig/src/terminal-screen.cc	2022-03-06 04:27:10.440912046 +0000
--- gnome-terminal-3.42.2/src/terminal-screen.cc	2022-03-06 04:28:17.314613773 +0000
***************
*** 164,169 ****
--- 164,171 ----
  static gboolean terminal_screen_popup_menu (GtkWidget *widget);
  static gboolean terminal_screen_button_press (GtkWidget *widget,
                                                GdkEventButton *event);
+ static gboolean terminal_screen_button_release (GtkWidget *widget,
+                                                 GdkEventButton *event);
  
  static gboolean terminal_screen_focus_in (GtkWidget *widget,
                                            GdkEventFocus *event);
***************
*** 654,659 ****
--- 656,662 ----
    widget_class->style_updated = terminal_screen_style_updated;
    widget_class->drag_data_received = terminal_screen_drag_data_received;
    widget_class->button_press_event = terminal_screen_button_press;
+   widget_class->button_release_event = terminal_screen_button_release;
    widget_class->popup_menu = terminal_screen_popup_menu;
    widget_class->hierarchy_changed = terminal_screen_hierarchy_changed;
  
***************
*** 2107,2112 ****
--- 2110,2142 ----
  }
  
  static gboolean
+ terminal_screen_button_release (GtkWidget      *widget,
+                                 GdkEventButton *event)
+ {
+   gboolean ret;
+ 
+   TerminalScreen *screen = TERMINAL_SCREEN (widget);
+   gboolean (* button_release_event) (GtkWidget*, GdkEventButton*) =
+     GTK_WIDGET_CLASS (terminal_screen_parent_class)->button_release_event;
+ 
+   ret = FALSE;
+   if (button_release_event) {
+     ret = button_release_event (widget, event);
+   }
+ 
+   if (event->button == 1) {
+     gboolean can_copy;
+ 
+     can_copy = vte_terminal_get_has_selection (VTE_TERMINAL (screen));
+ 
+     if (can_copy)
+       vte_terminal_copy_clipboard (VTE_TERMINAL (screen));
+   }
+ 
+   return ret;
+ }
+ 
+ static gboolean
  terminal_screen_focus_in (GtkWidget     *widget,
                            GdkEventFocus *event)
  {
```