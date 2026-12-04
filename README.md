# My home test lab

## System components
- MacOS host
- Keycloak for IdP
- Jump Server for PAM
- Debian VM for running test apps/services
    - Portainer - Container management platform
        - https://docs.portainer.io/
        - docker pull portainer/portainer:latest
    - traefik/whoami - minimal web server for network testing
        - https://hub.docker.com/r/traefik/whoami
        - docker pull traefik/whoami:latest
