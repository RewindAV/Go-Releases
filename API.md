# Go remote control

Go listens to OSC, plain text over UDP or TCP, and HTTP. All of them know the same commands. Ports and switches are in Settings, Control.

| Way | Port | On at first |
|---|---|---|
| OSC (UDP) | 53000 | yes |
| UDP, text (OSC is understood here too) | 53001 | no |
| TCP, text | 53002 | no |
| HTTP | 53100 | yes |
| HTTPS | 53143 | no |

## Commands

5 stands for the number of a cue. Every number is there once; a cue in group 5 is called 5.1, 5.2 and so on, so `/cue/5.1/start` starts the first one. Such a number changes when the cue moves to another group.

| OSC, HTTP | UDP, TCP | Does |
|---|---|---|
| `/go` | `go` | GO |
| `/stop` | `stop` | Stop everything; a second one is immediate |
| `/pause` | `pause` | Pause everything |
| `/resume` | `resume` | Resume |
| `/toggle-pause` | `toggle-pause` | Pause or resume |
| `/next` | `next` | Standby to the next cue |
| `/previous` | `previous` | Standby to the previous cue |
| `/first` | `first` | Standby to the first cue |
| `/forward` | `forward` | Forward in what plays |
| `/back` | `back` | Back in what plays |
| `/cue/5/start` | `cue 5 start` | Start cue 5 |
| `/cue/5/stop` | `cue 5 stop` | Stop cue 5 |
| `/cue/5/toggle` | `cue 5 toggle` | Start cue 5, or stop it when it plays |
| `/cue/5/standby` | `cue 5 standby` | Standby to cue 5 |
| `/cue/5/pause` | `cue 5 pause` | Pause cue 5 only |
| `/cue/5/resume` | `cue 5 resume` | Resume cue 5 |
| `/cue/5/toggle-pause` | `cue 5 toggle-pause` | Pause or resume cue 5 |
| `/cue/5/forward` | `cue 5 forward` | Forward in cue 5 |
| `/cue/5/back` | `cue 5 back` | Back in cue 5 |
| `/cue/5/next` | `cue 5 next` | Next item of playlist 5 |
| `/cue/5/previous` | `cue 5 previous` | Previous item of playlist 5 |

The same list is in the app (Settings, Control, All commands) and on `http://<ip>:53100/commands`.

- **OSC**: an argument of 0 or false is ignored, so a button that also sends its release fires once.
- **UDP**: one command per line, or one per packet.
- **TCP**: one command per line, ending in CR, LF or both. Go answers every line with `OK` or `ERROR` and the reason. `status` gives standby and running cues as one line of JSON.
- **HTTP**: `http://<ip>:53100/go`. `http://<ip>:53100/api/status` gives standby and running cues as JSON, `http://<ip>:53100/api/status?all` the cue list as well.

Capitals, extra spaces and a / in front make no difference.

## Commands of your own

Settings, Control, Own commands: any text, and what it does (GO, Stop, start or stop a cue, …). It works over all of the above. With OSC the arguments count too: `/exec/12 1` is the address `/exec/12` with the argument 1. Learn takes the next command that comes in.

A cue can also have an OSC address of its own (cue, Triggers): `/doors` over OSC and `http://<ip>:53100/api/doors` over HTTP start it. Triggers only start cues that are armed; own commands and `/cue/5/start` start any cue.

## In a browser

`http://<ip>:53100/` on a phone, tablet or computer:

- **Cues**: the list; touch a cue to put it on standby.
- **Groups**: only the groups, without what is in them, each with start, pause, stop and a bar to drag to another position.
- **Pages of your own** with buttons for cues and transport. Edit: touch a button to change it, drag it to move it. The pages are saved in the show.
- **Settings** of the app.

Changing pages and settings needs "Change from a browser" in Settings, Control. There is no password: everybody on the network can use what is switched on.

HTTPS uses a certificate that is made on the machine itself, so a browser warns once.

## Sending to other devices

Settings, Network. A device can have a template with the word TEXT in it. For grandMA3 `/cmd "TEXT"`: a cue with `Go+ Sequence 1` then sends `/cmd "Go+ Sequence 1"`. A line that starts with / is sent as it is. Templates work for OSC, UDP and TCP.

With Ping on, Go asks the device every few seconds whether it is there; after three times without an answer it shows red. A Windows computer only answers when its firewall allows it.

Moving forward through a group sends the network, MIDI and DMX cues that are passed over after all, in the order of the timeline. "Send when skipped" switches this off per network device and per MIDI output.

## Others

Stream Deck: Bitfocus Companion (Generic OSC, TCP/UDP or HTTP), or in the Stream Deck software a Website button with "GET request in background".

DMX: add an input (Art-Net, sACN or Enttec DMX USB Pro) and triggers in Settings, DMX. A trigger fires when the channel enters its range; it has to leave the range before it fires again.
