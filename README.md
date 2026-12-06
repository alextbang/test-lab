# My home test lab

## System components
- MacOS host
- Debian VM for running test apps/services
    - traefik/whoami - minimal web server for network testing
        - https://hub.docker.com/r/traefik/whoami
        - docker pull traefik/whoami:latest
    - Homebox
        - https://homebox.software/en/ - home/personal inventory management and tracker
        - docker pull sysadminsmedia/homebox:latest
    - Paperless-ngx - paperless document manager, tracker, archive
        - https://hub.docker.com/r/paperlessngx/paperless-ngx
        - docker pull paperlessngx/paperless-ngx:latest
    - Portainer - Container management platform
        - https://docs.portainer.io/
        - docker pull portainer/portainer:latest
    - Open Ziti for ZTA
    - Keycloak for IdP
