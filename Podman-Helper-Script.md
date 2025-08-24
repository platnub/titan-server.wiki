Run the Podman Helper Script:
```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/platnub/titan-server/refs/heads/main/podman/helper-script.sh)"
```

Purpose 

    Manage Podman containers stored under /home/podman/containers.
    Each container gets a directory with: compose.yaml, .env, appdata/, logs/, secrets/.
    Handles permissions/ownership for rootless Podman and sets a root-mapped uid (rootless_user) based on the container user abc.
     

Menu options 

     List all containers
     

    Runs podman ps -a to show all containers.
     

     Start a container
     

    Applies directory permissions and ownership; if .env has rootless_user, chowns appdata via podman unshare.
    Starts the named container: podman start <name>.
    Waits up to ~120s for the container to reach running (and healthy if a healthcheck exists). If it fails, prints logs, restarts once, and waits again.
    On success, updates .env with rootless_user using host uid of user abc: podman top <name> user huser.
    Prints success.
     

     Stop a container
     

    Updates .env rootless_user (same detection as above) when invoked via menu option 3.
    Stops the container: podman stop <name>.
     

     Create a new container
     

    Creates directory tree: <base>/<name> with appdata/, logs/, secrets/.
    Creates and opens compose.yaml in $EDITOR (defaults to nano).
    Creates a default .env (PUID, PGID, TZ, DOCKERDIR, DATADIR) and opens it for editing.
    Optionally creates additional subfolders in appdata/ (chmod 700; chowned to rootless_user if present).
    Applies permissions/ownership.
    Optionally composes (starts) the stack using podman-compose up -d (after updating rootless_user and reapplying permissions).
     

     Recompose a container
     

    podman-compose down using <base>/<name>/compose.yaml.
    Then composes: updates rootless_user, reapplies permissions, podman-compose up -d.
     

     Exit
     

    Exits the script.
     

     Remove a container
     

    Stops the container (as in option 3).
    Removes the container: podman rm <name>.
    Brings down the compose stack: podman-compose down.
    Optional double-confirm deletion of ALL data under /home/podman/containers/<name>; if confirmed, deletes the directory.
    Prints success.
     

Key behaviors and files 

    Base directory: /home/podman/containers.
    Permissions:
        container dir: 700
        appdata/: 700
        logs/: 700
        secrets/: 400
        compose.yaml: 400
        .env: 400
        Ownership changed to user/group podman; appdata/ also chowned inside user namespace to rootless_user if set.
         
    rootless_user:
        Stored in .env.
        When updated, derived from host uid of user abc inside the running container (podman top ... user huser).
         
    Health/diagnostics on start:
        Waits for running/healthy.
        On failure or timeout, prints container logs and exit code when available.
         
     