# CryptoPRO CSP in Docker/Podman container

Container allows ...
* ... to use qualified electronic signature on nalog.ru portal
* ... login on nalog.ru or gosuslugi.ru using electronic digital sign

Use case has been tested on Ubuntu 22.04.4 LTS using Rutoken EDS 3.0

Pay attention that CryptoPRO CSP license ownership is your responsibility.

Current container just try to decrease quick start complexity.

# HOWTO Build and install

## Do on host system

Install on host system:
* pcscd
* libccid
See more details on
* https://support.cryptopro.ru/index.php?/Knowledgebase/Article/View/390/0/rbot-s-kriptopro-csp-v-linux-n-primere-debian-11
* https://dev.rutoken.ru/pages/viewpage.action?pageId=76218369

Run service "pcscd"
```
sudo systemctl enable --now pcscd
```

Allow access to EDS tokens for unprivileged user on host OS:
```
cat <<EOF > /tmp/pcsc.rules
polkit.addRule(function(action, subject) {
if (action.id == "org.debian.pcsc-lite.access_card" &&
    subject.user == "$USER") {
        return polkit.Result.YES;
}
});

polkit.addRule(function(action, subject) {
if (action.id == "org.debian.pcsc-lite.access_pcsc" &&
    subject.user == "$USER") {
        return polkit.Result.YES;
}
});
EOF

sudo cp /tmp/pcsc.rules /usr/share/polkit-1/rules.d/pcsc.rules
```

## Build container image(s)

Download DEB package preliminary into current folder:
* CryptoPRO distro from https://www.cryptopro.ru/fns_experiment
* Rutoken Driver from https://www.rutoken.ru/support/download/pkcs/#linux
* Rutoken Plugin from https://www.rutoken.ru/support/download/get/rtPlugin-deb-x64.html
* Rutoken Connect from https://www.rutoken.ru/support/download/get/rtconnect-x64-deb.html
* CryptoPRO browser plugin https://cryptopro.ru/products/cades/plugin

Chromium-Gost already includes CryptoPRO CAdES and Gosuslugi browser extensions.
Rutoken browser extensions are force-installed from Chrome Web Store on first launch,
so internet access is required at least once.

!!! Warning !!! If you download DEB packages again then remove DEB files of old versions before start build container image.

Build Docker image
```
make docker-img
```
or build Podman image
```
make podman-img
```

After trial period expiration (in 90 days) you'll have to buy license or rebuild container image again.

Note: Docker and Podman has similar container sizes:
```
$ docker image ls | grep crypto
cryptopro        latest              c2efb2b8ab16   2 minutes ago    915MB

$ podman image ls | grep crypto
localhost/cryptopro       latest         dfaf2dbe6cfd  26 minutes ago     930 MB

```

## Configure X11

If you're on a Wayland session, you may also need to run this once on the host to allow the X11 forwarding:
```sh
xhost +local:
```

## Use case

- Plug-in Rutoken EDS.
- Run Docker container:
```sh
make docker-run
```
or run Podman container
```sh
make podman-run
```

## Notes

* pcscd MUST be the same version on host and in container. Otherwise you will see on host errors like:

# Troubleshooting

## User is NOT authorized for action: `access_pcsc`

### Error

When run `opensc-tool --list-readers` in container
Then on host we see next error message

```
  systemctl status pcscd 
...
Mar 29 16:38:52 pc2 pcscd[227592]: 99999999 auth.c:143:IsClientAuthorized() Process 319219 (user: 1000) is NOT authorized for action: access_pcsc
Mar 29 16:38:52 pc2 pcscd[227592]: 00000133 winscard_svc.c:355:ContextThread() Rejected unauthorized PC/SC client
```

### Fix

Run on host under `root` user
```
    cat <<EOF > /usr/share/polkit-1/rules.d/pcsc.rules
polkit.addRule(function(action, subject) {
    if (action.id == "org.debian.pcsc-lite.access_card" &&
        subject.user == "$USER") {
            return polkit.Result.YES;
    }
});

polkit.addRule(function(action, subject) {
    if (action.id == "org.debian.pcsc-lite.access_pcsc" &&
        subject.user == "$USER") {
            return polkit.Result.YES;
    }
});
EOF
```

## No smart card readers found

### Error

When run 'opensc-tool --list-readers' in container
Then `systemctl status pcscd` on host will show next error messages:
```
  systemctl status pcscd 
...
Mar 29 16:10:30 pc2 pcscd[227592]: 69700788 winscard_svc.c:402:ContextThread() Communication protocol mismatch!
Mar 29 16:10:30 pc2 pcscd[227592]: 00000012 winscard_svc.c:404:ContextThread() Client protocol is 4:5
Mar 29 16:10:30 pc2 pcscd[227592]: 00000003 winscard_svc.c:406:ContextThread() Server protocol is 4:4
```

### Reason

PSCSD client in container tried to use newer protocol version and PSCSD server on host rejected it's requests.

### Fix

Use the same PSCSD versions on host and in container
