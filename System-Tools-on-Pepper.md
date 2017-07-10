# TMUX

We run everything via [tmux]() on our Pepper. Here's how to cross-compile tmux for Pepper. An older version is needed as the newest doesn't work with Pepper's locale:

```
wget https://github.com/tmux/tmux/releases/download/2.1/tmux-2.1.tar.gz
tar xzvf tmux-2.1.tar.gz
cd tmux-2.1
./configure --host=i686-linux-gnu "CFLAGS=-m32" "CXXFLAGS=-m32" "LDFLAGS=-m32" --enable-static --disable-utf8proc
make -j8
scp tmux nao@10.82.0.81:spqrel/bin # make sure you use YOUR Pepper's IP address, obviously
```

Have a look at the [TMux Cheatsheet](https://tmuxcheatsheet.com/)!
