# Ansible Role: Docker

## Deployment notes

Requires a systemd host with Docker Engine installed and a provisioned administrator. The daemon owns its socket. Set `use_dkr_net: true` to provision the shared `dkr_network` before deploying consumers. Docker group membership grants privileged access.
