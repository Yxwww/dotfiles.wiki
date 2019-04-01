## Copying

Using
https://github.com/wincent/clipper

- copy anything from tmux buffer to system clipboard
```bash
# Clipper.
bind-key y run-shell "tmux save-buffer - | nc -U ~/.clipper.sock"

# "copy-pipe" requires tmux >= 1.8
bind-key -T copy-mode-vi Enter send-keys -X copy-pipe-and-cancel "nc -U ~/.clipper.sock"
```
- forward yanked data to system clipboard
```vim
" .vimrc
nnoremap <leader>y :call system('nc -U ~/.clipper.sock', @0)<CR>
```

debugging with log file
```
{
  "address": "~/.clipper.sock",
  "logfile": "~/Library/Logs/clipper.log"
}
```


