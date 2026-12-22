# #58 - Jitsi Meet

[![Thumbnail](https://img.youtube.com/vi/C3znIFLSe6I/maxresdefault.jpg)](https://www.youtube.com/watch?v=C3znIFLSe6I)

## Commands

### Download and Extract

```bash
# Download latest release of Jitsi Meet
wget $(wget -q -O - https://api.github.com/repos/jitsi/docker-jitsi-meet/releases/latest | grep zip | cut -d\" -f4)

# Ensure unzip package is installed
apt install unzip -y

# Unzip Jitsi Meet files
unzip <filename>
```

### Configure Jitsi Meet

```bash
# Navigate inside extracted directory (name varies with release)
cd jitsi-docker-jitsi-meet-*

# Copy example .env file
cp env.example .env

# Generate passwords
./gen-passwords.sh

# Edit .env file
nano .env
```
Configure the environment variables:

```bash
# Set Timezone
TZ=<YOUR_TIMEZONE>

# Configure Public URL to domain from where you will access it
PUBLIC_URL=https://<YOUR_DOMAIN>

# Configure JVB Advertising IP
JVB_ADVERTISE_IPS=<HOST_IP_ADDRESS>
```
Create the directories and set the permissions for Jitsi Meet:

```bash
# Create directories
mkdir -p ~/.jitsi-meet-cfg/{web,prosody/config,prosody/prosody-plugins-custom,jicofo,jvb,jigasi,jibri,transcriber}
mkdir -p ~/.jitsi-meet-cfg/storage/{jibri,prosody,transcripts,web}
mkdir -p ~/.jitsi-meet-cfg/tmp/{web-crontabs,web-load-test}

# Set permissions
chmod 777 ~/.jitsi-meet-cfg/storage/{jibri,prosody,transcripts,web}
chmod 777 ~/.jitsi-meet-cfg/tmp/{web-crontabs,web-load-test}
```
### Deploy Jitsi Meet

```bash
docker compose up -d
```

### Integrate Traefik

Add the routers and services for Jitsi:

```yml
http:
  routers:
    jitsi:
      entryPoints:
        - "websecure"
      rule: "Host(`<service_name>.<subdomain>.<domain>`)"
      tls: {}
      service: jitsi

  services:
    jitsi:
      loadBalancer:
        servers:
          - url: "https://<ip-address>:<port>"
        passHostHeader: true
```

### Restart Traefik

```bash
docker restart traefik
```

## Resources
- [Jitsi GitHub]( https://github.com/jitsi/jitsi-meet)
- [Jitsi Documentation](https://jitsi.github.io/handbook/docs/devops-guide/)