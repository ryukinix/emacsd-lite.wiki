# FAQ

1. Packages is not installing at startup, bad request at attempt to install undo-tree.

Due a [bug](https://debbugs.gnu.org/34341) on emacs version 26 (fixed on 26.3), TLS algorithm is fucked. Use that snippet on the init.el to fix it.

```emacs-lisp
(setq gnutls-algorithm-priority "NORMAL:-VERS-TLS1.3") 
```