With the default setting, fusepy will be mounted on filesystem. But when we want to share it via Samba, Windows client will report "Network Path not found" error when connecting.

You can pass `allow_other` argument to FUSE() to solve this problem. For example:

     FUSE(Passthrough(root), mountpoint, nothreads=True, foreground=True, debug=True, allow_other=True)

The full source can be found on:
https://www.stavros.io/posts/python-fuse-filesystem/