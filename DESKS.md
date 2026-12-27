# Desks, mixers and switchers

Network cue, Type `Desk`, `New`. Go fills in the port and the messages; the IP address is yours.
"Connected" in Settings, Network means that the device really answered or holds the connection. grandMA3, ColorSource, MagicQ and Hog 4 do not answer to OSC by themselves; there it only shows when they send something to Go.

| Desk | How | On the desk |
|---|---|---|
| grandMA3 | OSC, UDP 8000 | In & Out, OSC: Receive and Receive Command on, same port |
| grandMA2 | Telnet, TCP 30000 | Global Settings: Telnet Login Enabled. The login is stored in the show file as plain text |
| ETC Eos | OSC, UDP 8000 | Setup, Show Control, OSC: RX on, same port. For "Connected": TX to this computer, on the OSC port of Go |
| ETC ColorSource AV | OSC | OSC on, same port |
| ChamSys MagicQ | OSC, UDP 8000 | Setup, Network: OSC mode and receive port |
| Hog 4 | OSC, UDP 7001 | Control Panel, Open Sound Control: input on, same port |
| Obsidian Onyx | Telnet, TCP 2323 | Telnet on in Onyx Manager, same port |
| Avolites Titan | WebAPI, 4430 | Numbers are the user numbers of playbacks and macros |
| DiGiCo SD, Quantum | OSC | External Control on, add a "DiGiCo Pad" device with this computer's address and the ports, load its Commands Allowed file |
| Yamaha CL, QL, TF, DM3, DM7, Rivage | TCP 49280 | - |
| Allen & Heath dLive, Avantis, SQ, Qu | MIDI over TCP 51325 | Same MIDI channel |
| Behringer X32, X Air, Wing, Midas M32, MR | OSC, UDP 10023, 10024, 2223 | Wing: OSC remote control not locked |
| Analog Way LivePremier, Alta 4K, Midra 4K | REST API, 80 | No password on the Web RCS |
| Analog Way LiveCore, Midra | TCP 10600, 10500 | - |
| Barco E2, S3, EX, PDS-4K, Encore3 | JSON-RPC, 9999 | Preset numbers as in the Toolset |
| Pixelhue P10, P20, P80, Q8 | Open API, 19998 | Take and Cut work on the selected screens, or on those of the preset in preview |

Anything with MIDI Show Control: MIDI cue, Message `Show Control`.
