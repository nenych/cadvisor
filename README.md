#### Build the Docker image

```bash
export TAG=aspira_custom1 #Increase the version number
export ALL_ARCHITECTURES=amd64

make release --directory=build
```

#### Verify images

```bash
crane ls europe-west1-docker.pkg.dev/internal-757403788717/infrastructure/cadvisor
```

#### Note

Containerd changes are taken from:
<https://github.com/chengjoey/cadvisor/tree/feat/containerd-disk-usage>
<https://github.com/google/cadvisor/pull/3502>
