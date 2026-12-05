# OpenVPN

Lightweight OpenVPN Docker image based on Alpine Linux.

[OpenVPN](https://openvpn.net/) · [GitHub](https://github.com/magna-z/docker-openvpn) · [Docker Hub](https://hub.docker.com/r/magnaz/openvpn) · [All tags](https://hub.docker.com/r/magnaz/openvpn/tags)

## Available images

| Branch | OpenVPN version | Docker tags | Image size |
|:---|:---|:---|---:|
| **2.7** | **2.7.10** | `v2.7.10` `2.7.10` `latest` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.7.10?label=%20) |
| | 2.7.7 | `v2.7.7` `2.7.7` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.7.7?label=%20) |
| | 2.7.5 | `v2.7.5` `2.7.5` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.7.5?label=%20) |
| **2.6** | **2.6.20** | `v2.6.20` `2.6.20` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.6.20?label=%20) |
| | 2.6.16 | `v2.6.16` `2.6.16` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.6.16?label=%20) |
| | 2.6.5 | `v2.6.5` `2.6.5` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.6.5?label=%20) |
| **2.5** | **2.5.8** | `v2.5.8` `2.5.8` | ![Size](https://img.shields.io/docker/image-size/magnaz/openvpn/v2.5.8?label=%20) |

The `latest` tag currently points to OpenVPN **2.7.10**.

## Quick start

Pull the latest image:

```bash
docker pull magnaz/openvpn:latest
```

Pull a specific version:

```bash
docker pull magnaz/openvpn:v2.7.10
```

Check the OpenVPN version:

```bash
docker run --rm magnaz/openvpn:latest --version
```

Display available OpenVPN options:

```bash
docker run --rm magnaz/openvpn:latest --help
```
