# ucal-pods

This repository contains the beamline-specific configuration and services for the ${BEAMLINE_NAME} beamline.
It is designed to work with the nbs-pods framework.

## Prerequisites

- [Pixi](https://pixi.sh) installed
- podman installed

## Setup

1. Install dependencies:
```bash
pixi install
```

## Directory Structure

- `compose/`: Contains beamline-specific services and overrides
- `config/`: Contains beamline-specific configuration
  - `ipython/`: Contains beamline device and GUI configuration files
- `deploy.py`: Main deployment script (calls nbs-pods CLI)

## Service Management

Services are automatically discovered by scanning the `compose/` directory.
Beamline-specific services should be placed in `compose/beamline/` or directly in `compose/`.

For example, if your beamline has a custom detector service, create:
```
compose/
└── custom-detector/
    └── docker-compose.yml
```

The service will be automatically discovered and available for deployment.

### Service Configuration Files

Each service can have up to three configuration files:

1. `docker-compose.yml`: Base configuration
   - Required for all services
   - Contains the core service definition

2. `docker-compose.override.yml`: Standard overrides
   - Optional
   - Always applied if present
   - Use for permanent customizations

3. `docker-compose.development.yml`: Development settings
   - Optional
   - Only applied when using `--dev` flag
   - Use for development-specific settings (volumes, ports, etc.)

For example, to override a base service from nbs-pods:

```
compose/
└── bsui/
    ├── docker-compose.yml          # Base configuration
    ├── docker-compose.override.yml # Always applied
    └── docker-compose.development.yml # Applied with --dev flag
```

## Usage

To start all services:
```bash
pixi run start                      # Normal mode
pixi run start --dev service1       # Development mode for service1
```

Or use the ucal-pods CLI directly:
```bash
pixi run ucal-pods start             # Start all services
pixi run ucal-pods start service1 service2
pixi run ucal-pods start service1 --dev service2  # service2 in dev mode
```

To stop all services:
```bash
pixi run stop
# or
pixi run ucal-pods stop
```

To list available services:
```bash
pixi run ucal-pods list
```

## Configuration

1. Edit `config/ipython/profile_default/startup/beamline.toml` to configure beamline settings
2. Edit `config/ipython/profile_default/startup/devices.toml` to configure devices
3. Add beamline-specific services in `compose/` (services are auto-discovered)
