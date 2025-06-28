The newest version of Mofiqul/adwaita.nvim removed various coloring for sake of consistency with GNOME 48 Adwaita theme.

- commit a3ba3b00 (june 11) made some text green ??
- commit 3ba643f3 broke compat with ocaml-lsp-server, removed most colors, very freaking quiet.
- commit dee89be4 (before june 1)) was the last "preferably" colorful version

This fork attempts to revert that, and in the process forging a new identity.

- Tested support for ocaml-lsp-server (OCaml, Reason)
