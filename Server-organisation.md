# Organisation of the software on the UGent server

### Accounts
The account provided by the course organisers (`selab2`) was only used to set up a user account for Jasper (`jasper`). Mainly so I can use my own sudo password.

### Installed packages
(At least) The following packages were installed on the UGent server:
- docker, using apt
- docker-compose, manually (through [this process](https://stackoverflow.com/a/60089968))
- certbot, using snap
- git

### Dr. Trottoir project files
are located in `/srv/Dr-Trottoir-2/`
The git repo was cloned using Jaspers GitHub account.

### Docker IP range
The default IP range used internally by docker is the same as the Eduroam IP range, causing conflicts.
The docker IP range on the UGent server was changed following [this answer](https://serverfault.com/a/942176).
A new file `/etc/docker/daemon.json` was created with the following content:
```
{
  "bip": "10.200.0.1/24",
  "default-address-pools":[
    {"base":"10.201.0.0/16","size":24},
    {"base":"10.202.0.0/16","size":24}
  ]
}
```

### Certbot
was used to setup https. It automatically renews our certificates, but needs the folder `srv/Dr-Trottoir-2/certbot-webroot` to do so. Removing that folder will stop the automatic renewal.
The certbot certificates are located at `/etc/letsencrypt/live/...`. Docker provides these to NGINX.

### Orphans
Docker-compose somehow always 'loses' the NGINX container.
So, when bringing the containers down or restarting them, always use `--remove-orphans` with the `docker-compose` command.
