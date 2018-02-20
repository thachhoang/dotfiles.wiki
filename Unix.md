# Follow a file

To follow files through log rollovers:
```bash
tail -F dev.log
```

Alternatively, [for play/pause controls and no line wrapping](https://unix.stackexchange.com/questions/20493/how-to-disable-line-wrap-in-a-terminal):

```bash
less -S +F dev.log
```
- Ctrl+C to stop (left/right to scroll horizontally)
- Shift+F to resume tailing
- Ctrl+C, Q to quit