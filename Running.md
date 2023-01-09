To run fastmap, use `bash` as the command to execute the shell script as fastmap is not stable or compatible with other shells such as `zsh`, `fish`, `ash`, `sh`.

The file that controls everything in fastmap is `fastmap.sh` however, I recently added a `RUN.sh` file which updates fastmap to the latest version when run and automatically executes the `fastmap.sh` file

```bash
bash RUN.sh

#OR IF YOU HAVE THE PACKAGES ALREADY INSTALLED AND UPDATED

bash fastmap.sh
```⏎