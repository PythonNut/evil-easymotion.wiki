If you use [`evil-leader`](https://github.com/cofi/evil-leader), then you can bind motions like this:

```emacs
(evil-leader/set-key
  "j" (evilem-create 'next-line))
```
_(Note that the actual binding is more complex, as it handles things like the Emacs `goal-column` and such. See the code for details)_