# Go remote control

The same commands over OSC (UDP, port 53000) and HTTP (GET, port 53100). Ports are in Settings, Control. HTTPS (port 53143) can be switched on there too; its certificate is made on the machine itself, so a browser warns once.

Control page for a phone, tablet or other computer: `http://<ip>:53100/`.

| Command | Does |
|---|---|
| `/go` | GO |
| `/stop` | Stop everything with the stop fade; a second one is immediate |
| `/pause` `/resume` `/toggle-pause` | Pause |
| `/next` `/previous` `/first` | Move standby |
| `/forward` `/back` | Through what plays, by the number of seconds in Settings |
| `/cue/<number>/start` | Start a cue |
| `/cue/<number>/stop` | Stop a cue |
| `/cue/<number>/standby` | Put a cue on standby |

A cue can also have an address of its own (cue, Triggers, OSC): `/doors` over OSC and `http://<ip>:53100/api/doors` over HTTP start it. Triggers only start cues that are armed.

OSC: an argument of 0 or false is ignored, so a button that also sends its release fires once.
HTTP: `http://<ip>:53100/go`. `http://<ip>:53100/api/status` gives standby and running cues as JSON, `http://<ip>:53100/api/status?all` the cue list as well.

Stream Deck: Bitfocus Companion (Generic OSC or Generic HTTP), or in the Stream Deck software a Website button with "GET request in background".

DMX: add an input (Art-Net, sACN or Enttec DMX USB Pro) and triggers in Settings, DMX. A trigger fires when the channel enters its range; it has to leave the range before it fires again.
