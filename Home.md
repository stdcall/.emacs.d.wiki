I felt that someone can find my configuration notes useful, so i decided to publish them here.

# Basic key bindings summary
First of all you should consider rebinding your `CAPS LOCK` to `CTRL` key. Otherwise using emacs may cause strong fingers pain.

The keys listed here are essential, to find out more you should consult Emacs online documentation. 

## Movement
As already mentioned in README.md, arrow keys are disabled. You can start moving the cursor by using `C-f`, `C-b`, `C-n`, `C-p`. 

## Marking
Many definitions rely on your current major-mode, so paragraph in markdown-mode and elisp-mode are not the same.
* `M-h` mark-paragraph
* `C-M-h` defun
* `M-@` word
* `C-M-@` or `C-M-SPC` sexp
* `C-x h` entire buffer

# Other .emacs.d configurations
* [magnars .emacs.d](https://github.com/magnars/.emacs.d) This was my first inspiration.
* [haskell config](https://github.com/chrisdone/emacs-haskell-config)

  Turns emacs into Haskell IDE.