```
;;; copy to $HOME/.lemrc

(in-package :lem-user)
(load-theme "emacs-dark")

(setf *scroll-recenter-p* t)
(setf (variable-value 'truncate-lines :global) nil)
(setf (variable-value 'lem.line-numbers:line-numbers :global) t)

;(add-hook *before-save-hook* 'delete-trailing-whitespace)

;;==============================================================================
;; vi-mode
;;
(define-key lem-vi-mode:*command-keymap* "q" 'quit-window)
(define-key lem-vi-mode:*insert-keymap* "C-n" 'lem.abbrev:abbrev-with-pop-up-window)

(add-hook lem-vi-mode::*enable-hook*
          (lambda ()
            (message "enable")))

(add-hook lem-vi-mode::*disable-hook*
          (lambda ()
            (message "disable")))

(ql:quickload :fbar)
(lem-fbar:fbar (truename "~/Documents/ros-lisp/"))

;;-----------------------------------------------------------------------------
;;
(define-command redraw () () (redraw-display t))
(define-key lem:*global-keymap* "F5" 'redraw)

;;==============================================================================
;; Emacs comforts

(define-key lem.listener-mode:*listener-mode-keymap* "C-Up" 
  'lem.listener-mode:listener-prev-input)

(define-key lem.listener-mode:*listener-mode-keymap* "C-Down" 
  'lem.listener-mode:listener-next-input)

;;==============================================================================
;; Window operations
;;
(define-command split-3-window-horizontally () ()
   (let ((w-width (window-width)))
     (split-active-window-horizontally)
     (shrink-window-horizontally(-(window-width) ( floor ( / w-width 3 ))))
     (other-window )
     (split-active-window-horizontally )
     (other-window )
     (other-window -2 )))
   
;;-----------------------------------------------------------------------------
;; Window sizing via ALT-arrows; consider them "enlarge and reduce", not
;; directional.
(define-key *global-keymap* "M-Up" 'grow-window)
(define-key *global-keymap* "M-Right" 'grow-window-horizontally)
(define-key *global-keymap* "M-Down" 'shrink-window)
(define-key *global-keymap* "M-Left" 'shrink-window-horizontally)

;;-----------------------------------------------------------------------------
;; Window-oriented key Bindings
;;
 (define-key *global-keymap* "M-o" 'other-window )
 (define-key *global-keymap* "M-i" 'delete-other-windows )
 (define-key *global-keymap* "M-u" 'split-active-window-vertically )
 (define-key *global-keymap* "M-U" 'split-3-window-horizontally )
 (define-key *global-keymap* "M-z" 'query-replace )
 (define-key *global-keymap* "C-x l" 'start-lisp-repl )

;;==============================================================================
;; paredit-like features
;;
(defun forward-slurp- ()
  (save-excursion 
    (let ((goal-point (scan-lists (current-point) 1 1 t)) )
      (when goal-point
	(delete-character goal-point -1 )
	(form-offset goal-point 1)
	(insert-character goal-point #\))))))
(define-command forward-slurp () ()  (forward-slurp-))
;;-----------------------------------------------------------------------------
(defun forward-barf- ()
  (save-excursion 
    (let ((goal-point (scan-lists (current-point) 1 1 t)) )
      (when goal-point
	(delete-character goal-point -1 )
	(form-offset goal-point -1)
	(insert-character goal-point #\))))))
(define-command forward-barf () () (forward-barf-))

(define-key lem-lisp-mode::*lisp-mode-keymap* "C-Right" 'forward-slurp)
(define-key lem-lisp-mode::*lisp-mode-keymap* "C-Shift-Right" 'forward-barf)
```

