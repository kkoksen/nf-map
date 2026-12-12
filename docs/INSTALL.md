# Installing nf-map

1. Download this repository (**Code > Download ZIP**).
2. Copy the inner `nf-map` folder into your server's `resources` folder.
3. Remove any other minimap or radar map resource. Only one can be active.
4. Add it to `server.cfg`:

   ```cfg
   ensure nf-map
   ```

5. Restart the server, then fully close and reopen FiveM: map textures can stay cached.

If the old map still shows, delete the `server-cache` and `server-cache-priv` folders of FiveM while the game is closed.

[Back to the overview](../README.md)
