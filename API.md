# Standby remote control

The same commands over OSC (UDP, port 53000) and HTTP (GET, port 53100). Ports are in Settings, Control.

| Command | Does |
|---|---|
| `/go` | GO |
| `/stop` | Stop everything with the stop fade; a second one is immediate |
| `/pause` `/resume` `/toggle-pause` | Pause |
| `/next` `/previous` `/first` | Move standby |
| `/cue/<number>/start` | Start a cue |
| `/cue/<number>/stop` | Stop a cue |
| `/cue/<number>/standby` | Put a cue on standby |

OSC: an argument of 0 or false is ignored, so a button that also sends its release fires once.
HTTP: `http://<ip>:53100/go`. `http://<ip>:53100/api/status` gives standby and running cues as JSON.

Stream Deck: Bitfocus Companion (Generic OSC or Generic HTTP), or in the Stream Deck software a Website button with "GET request in background".
