# bash-scripts

## archpac.sh

Package installer for arch. Searches given or passed string through pacman, yay, and flatpak for packages, and lets you choose the origin to install from.
Can run directly as bash script or add to .bashrc to run as funciton.
Must have yay and flatpak installed before running.

### TODO

- Make script
  - Make executable
  - Make function so can add to .bashrc

## dockstart.sh

Starts all containers passed in. Made because containers sometimes didnt startup on computer shutdown even with restart policy.
Starts containers using `docker compose up`.
- any flags passed into script will be used in the start command.

Can pass in custom locations (can pass in multiple):
- `-c {container directory}` will start the container if there is a `docker-compose.yml` file.
- `-f {directory}` will search all subdirectories for `docker-compose.yml` files and start those containers.
