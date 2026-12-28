# Remote build host

> Replace example address `192.0.2.20` with your private relay address.

Use your own SSH alias and a directory writable by the deployment account. Keep the real address, login and local paths in private configuration. The examples use a placeholder Linux build host.

Rebuild from the Mac and retrieve logs/artifacts:

```sh
python3 scripts/remote-build.py --host 192.0.2.20 --root /srv/ps5-muse
```

Or run `bash scripts/build.sh` from that directory over SSH. The remote Docker image
is `ps5-muse-toolchain`. Build containers are temporary; they expose no network ports.
The remote-build helper excludes local secrets, runtime configuration, stale build
outputs and unused research checkouts. It does not delete remote files.

The selected architecture is now a local job relay and compiler worker, described
in [RELAY-DEPLOY.md](RELAY-DEPLOY.md). It receives Muse plans/source through a
shared-folder contract or authenticated provider API. It does not log into Muse
or require Build Host to pair as a Muse gadget. A real connector must still deliver
those messages. The user approved the required Homepage labels for MuseStation;
no Homepage configuration file or unrelated service is changed.

After the console is available, run `scripts/deploy-hello.sh` on Build Host with PS5_HOST
set to its LAN address, or retrieve the ELFs and use another verified loader client.
No console addresses are compiled into the artifacts.

During this build the LAN SSH endpoint stopped accepting connections. The existing
key agent and configured Tailscale SSH route restored access; no SSH policy or
firewall settings were changed. The temporary shared control socket is a session
convenience, not a requirement of the build scripts. Native details and rebuild
commands are in NATIVE-APP.md.
