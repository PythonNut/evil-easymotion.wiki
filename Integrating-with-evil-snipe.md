```emacs
(evilem-define (kbd "SPC s") 'evil-snipe-repeat
  (lambda ()
    (save-excursion
      (ignore-errors
        (call-interactively #'evil-snipe-s))))
  nil
  ((evil-snipe-enable-highlight)
    (evil-snipe-enable-incremental-highlight)))

(evilem-define (kbd "SPC S") 'evil-snipe-repeat-reverse
  (lambda ()
    (save-excursion
      (ignore-errors
        (call-interactively #'evil-snipe-S))))
  nil
  ((evil-snipe-enable-highlight)
    (evil-snipe-enable-incremental-highlight)))
```