I like copy-on-select in my terminal without having to use a special key sequence, but Ptyxis does not offer this as an option. I have a patch to the source code that I can apply to provide copy-on-select, but upstream is updated infrequently enough that I forget how to apply the patches every time I need to.

## Fedora

```
# dnf install 'dnf-command(download)' fedora-packager gcc rpmdevtools
# dnf download --source ptyxis
# rpm -i ptyxis-49.1-1.fc43.src.rpm
```

Now we need to copy the clipboard patch to the rpmbuild `SOURCES` directory.

```
# cat > $HOME/rpmbuild/SOURCES/ptyxis-clipboard.patch
...
```

We also need to update `$HOME/rpmbuild/SPECS/ptyxis.spec` to add the patch.

```
Patch0: ptyxis-clipboard.patch
```

Now we can build!

```
# yum-builddep ptyxis
# rpmbuild -bb $HOME/rpmbuild/SPECS/ptyxis.spec
```

## Clipboard Patch

```
diff --git a/src/ptyxis-terminal.c b/src/ptyxis-terminal.c
index 86a0ae7..1e5d543 100644
--- a/src/ptyxis-terminal.c
+++ b/src/ptyxis-terminal.c
@@ -452,7 +452,26 @@ paste_clipboard_action (GtkWidget  *widget,
 static void
 ptyxis_terminal_selection_changed (VteTerminal *terminal)
 {
-  ptyxis_terminal_update_clipboard_actions (PTYXIS_TERMINAL (terminal));
+  PtyxisTerminal *self = PTYXIS_TERMINAL (terminal);
+
+  ptyxis_terminal_update_clipboard_actions (self);
+
+  // Auto-copy selection if enabled
+  if (vte_terminal_get_has_selection (terminal))
+    {
+      PtyxisSettings *settings = ptyxis_application_get_settings (PTYXIS_APPLICATION_DEFAULT);
+
+      GdkClipboard *clipboard = gtk_widget_get_clipboard (GTK_WIDGET (self));
+      g_autofree char *text = vte_terminal_get_text_selected (terminal, VTE_FORMAT_TEXT);
+
+      if (text && text[0] != 0)
+        {
+          gdk_clipboard_set_text (clipboard, text);
+
+          if (ptyxis_settings_get_toast_on_copy_clipboard (settings))
+            ptyxis_terminal_toast (self, 1, _("Copied to clipboard"));
+        }
+    }
 }
 
 static void
```