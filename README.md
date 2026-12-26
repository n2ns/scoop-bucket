# N2NS Lab Scoop bucket

Install the host for [N2N Nexus](https://github.com/n2ns/n2n-nexus) on Windows with Scoop. The host connects AI coding sessions so they can find each other and exchange messages.

```powershell
scoop bucket add n2ns https://github.com/n2ns/scoop-bucket
scoop install n2ns/n2n-nexus-host
n2n-nexus-host version
```

The last command prints the installed host version. Follow the [installation guide](https://github.com/n2ns/n2n-nexus/blob/main/docs/INSTALL.md) to start the host and register your clients.

Manifests are updated by the n2n-nexus release workflow.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
