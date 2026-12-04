# My home test lab

## System components
- MacOS host
- Keycloak for IdP
-  Teleport for PAM?

- Debian VM for running test apps/services
    - Portainer - Container management platform
        - https://docs.portainer.io/
        - docker pull portainer/portainer:latest
    - traefik/whoami - minimal web server for network testing
        - https://hub.docker.com/r/traefik/whoami
        - docker pull traefik/whoami:latest
    - homebox
        - https://homebox.software/en/ - home/personal inventory management and tracker
        - docker pull sysadminsmedia/homebox:latest
