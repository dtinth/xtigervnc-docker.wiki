```yaml
services:
  display:
    build: .
    tmpfs: /tmp
    environment:
      VNC_GEOMETRY: 1280x720
  novnc:
    image: geek1011/easy-novnc
    command: -a :5800 -h display --no-url-password
    ports:
      - 127.0.0.1:5800:5800
  sh:
    image: ubuntu
    ipc: host
    command: sleep inf
    environment:
      DISPLAY: display:0
```

```
docker compose up -d
docker compose exec sh bash
```

```
apt update
apt install fonts-thai-tlwg chromium-browser pulseaudio wget curl fluxbox vim -y
echo 'load-module module-null-sink sink_name=virtual sink_properties=device.description=Virtual' | tee /etc/pulse/default.pa.d/vac.pa
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
apt install ./google-chrome-stable_current_amd64.deb -y
```

```
docker compose exec sh pulseaudio
```
