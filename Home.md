Once, in the middle of the night, while preparing myself for the number theory class, I suddenly felt myself like i badly need to share some thoughts with the world, so here we are.

# Motivation
Emacs is a secret weapon of many great programmers around the world. Well, it's not much secret actually, but i'm lazy to commit list of people who actually uses it, so let's pretend it's a secret. Let's stop with propaganda for now. The art and science of Emacs is a well studied subject, but sometimes you don't have much time to dive deep into it. The purpose of this notes is to give you just enough of what I think you need to start using this editor. Myriad of sources exist to help you explore more in depth.

# Getting help

Perhaps the best thing about Emacs is it's documentation system. Start exploring it with `C-h C-h`. The first thing to get used to is self-describing commands and keys. For example, try `C-x C-h` to describe all key bindings that start with `C-x`. 

## Additional resources
Despite Emacs documentation is exhaustive, you may want to visit external resources to enlighten yourself. I found [Mastering Emacs](https://www.masteringemacs.org/) very helpful at preparing myself for the later journey into `C-h i` world. By extracting essential knowledge, this book organises your first Emacs tour in an easy to follow way. And it mentions some useful modes and third-party packages, even existence of which is sometimes hard to be find out.

# Key bindings summary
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