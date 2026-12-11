# T5cockpit_SimulatorQ2

The VR-only version of [T5cockpit_Simulator](https://github.com/L904tech/T5cockpit_simulator), for the Meta Quest 2.
Instead of passthrough into a real cockpit, you sit in a modelled English Electric Lightning T5 cockpit with working
instruments, and fly the same QRA scramble from RAF Binbrook over North Lincolnshire, the Humber and the Yorkshire coast.

It runs in the Quest Browser as a WebXR page and needs no install: **https://l904tech.github.io/T5cockpit_simulatorQ2/**

## Controls (Quest 2)

| Control | Action |
|---|---|
| Right controller, held like a stick | Tilt to fly: back = climb, forward = dive, left or right = bank |
| Right thumbstick forward / back | More or less power |
| Side (grip) trigger | Wheel brakes |
| A | Centre the stick and start the scramble; then reheat on or off |
| Thumbstick click | Show or hide the small readout |
| B | Start again (re-centre, then a fresh scramble) |

## The cockpit

- Pilot's flight instruments in front of the left seat: airspeed, attitude, altimeter, Machmeter, heading, vertical speed, g meter and clock.
- Engine instruments on the raised centre panel: RPM and jet-pipe temperature for both engines, reheat lamps, undercarriage greens.
- A repeat set of flight instruments in front of the empty right seat.
- Canopy frame, glare shield, side consoles, throttles and control stick that move with your inputs.

Everything else (flight model, sounds, the QRA shed, airfield lighting, satellite imagery, offline download) is the same as the
Quest 3 version. Publishing works the same way too: GitHub Actions builds the imagery and publishes to GitHub Pages on every push.
