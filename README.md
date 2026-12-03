# Claquete

Video studio for planning, producing and rendering videos. The browser launcher in this repository opens an authorized HTTPS instance of Claquete. The local server distribution is available from Go4pp.

[Open the launcher in the Go4pp App Store](https://go4pp.com/rede/apps/claquete/) · [Download the launcher ZIP](https://go4pp.com/rede/apps/download/go4pp-claquete-launcher-1.0.0.zip)

See [the launcher guide](launcher/README.md) for local setup.

## Install the Claquete server

[Download the Claquete self-host source archive](https://go4pp.com/rede/apps/download/claquete-selfhost-0.1.0.tar.gz) and follow [the server guide](https://go4pp.com/rede/apps/download/claquete-selfhost-0.1.0.en.txt). The ZIP launcher documents browser integration. The tar.gz includes the native local server, Docker Compose, the source and third-party notices. The tested local profile includes password sign-in, studio management, and offline rendering.

SHA-256 of the server archive: `e75121a53ce1452dbde11d03d4ad8dac7325f59758cf68c18c9dcd3f5642a379`.

## Operator wrapper

[Download the Docker Compose wrapper](server/go4pp-claquete-operator-wrapper-0.1.0-apache-2.0.zip) and [verify its SHA-256](server/SHA256SUMS.txt). The wrapper requires an authorized native Claquete source snapshot. Follow the English installation guide included in the archive.
