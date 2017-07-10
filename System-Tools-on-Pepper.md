# TMUX

We run everything via [tmux](https://github.com/tmux/tmux/wiki) on our Pepper. Here's how to cross-compile a statically linked `tmux` for Pepper. An older version is needed as the newest doesn't work with Pepper's locale:

```
wget https://github.com/tmux/tmux/releases/download/2.1/tmux-2.1.tar.gz
tar xzvf tmux-2.1.tar.gz
cd tmux-2.1
./configure --host=i686-linux-gnu "CFLAGS=-m32" "CXXFLAGS=-m32" "LDFLAGS=-m32" --enable-static --disable-utf8proc
make -j8
scp tmux nao@10.82.0.81:spqrel/bin # make sure you use YOUR Pepper's IP address, obviously
```
For the SPQReL team, tmux is installed in `~/spqrel/bin`.

Have a look at the [TMux Cheatsheet](https://tmuxcheatsheet.com/), but the most essential commands are

| short cut | what it does |
| ---------- | -------------- |
| `tmux a`  | attach to a session|
| `[Ctrl-b] d | detach from session |
| `[Ctrl-b] w | window selector |
| `[Ctrl-b] p | previous window |
| `[Ctrl-b] n | next window |
| `[Ctrl-b] " | split vertically |
| `[Ctrl-b] % | split horizontally |
| `[Ctrl-b] Up/Down/Left/Right | Move to the split screen above/below/left/right |
| `[Ctrl-b] z | Zoom or unzoom current split window |

## Some cool tmux tricks:

### kill all processes in the current tmux session (for shutdown):
```
tmux list-panes -s -F "#{pane_pid} #{pane_current_command}" | grep -v tmux | awk '{print $1}' | xargs kill -9
```

This is defined as an alias in our Pepper as `kill-tmux` and should be run *inside* an running tmux session.





