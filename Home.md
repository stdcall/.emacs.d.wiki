I felt that someone can find my configuration notes useful, so i decided to publish them here.

# Getting help
Perhaps the best thing about emacs is it's documentation. Start exploring it with `C-h C-h`. The first thing to know about emacs is how to use it's self-describing system.

## Additional resources
Despite Emacs documentation is exhaustive, you may need external resources to enlighten yourself. I found [Mastering Emacs](https://www.masteringemacs.org/) very helpful at preparing myself for the long journey into `C-h i` world. Then main By extracting essential knowledge about working with emacs, the book organises your first Emacs tour in a meaningful way. Also, it mentions some useful modes and third-party packages which are sometimes hard to find yourself are even exist. 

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
  turns emacs into Haskell IDE.