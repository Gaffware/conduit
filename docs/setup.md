# Setting up Conduit

Conduit uses two separate connections:

- a **network cable** for track names, BPM and beat position
- an **audio cable**, if you also want to record the sound

You can use the network cable alone for a setlist without audio.

![The network cable carries track names from the XDJ-XZ to the laptop; the audio cable carries sound through an audio interface](images/setup-overview.png)

**On this page:** [Before you start](#before-you-start) · [Connect the network](#1-connect-the-network) · [Connect the audio](#2-connect-the-audio) · [Set up recording](#3-set-up-recording-in-conduit) · [Troubleshooting](#troubleshooting)

## Before you start

- Prepare your USB drives in rekordbox. Track names come from the rekordbox library on the drive.
- Close rekordbox on the laptop. It uses the same connection as Conduit.
- Run Conduit on only one computer on the DJ network.

## 1. Connect the network

Use whichever setup matches your gear. A USB cable to the players is not enough.

### XDJ-XZ straight to the laptop

Run one network cable from a spare LINK port on the XZ to your laptop.

![XDJ-XZ connected directly to a laptop with one network cable](images/setup-xz-direct.png)

### XDJ-XZ through a switch

If you have CDJs too and no spare LINK port, plug the XZ, the CDJs and your laptop into the same network switch.

![XDJ-XZ and laptop both connected to a network switch](images/setup-xz-switch.png)

### CDJs and a mixer

Plug every player, the mixer and your laptop into the same switch or hub.

![Two CDJs, a mixer and a laptop all connected to one network switch](images/setup-cdj-booth.png)

### Check that it works

1. Switch the players on and open Conduit.
2. If Windows Firewall asks, allow Conduit on **Private networks**.
3. The top bar shows **LIVE** and the number of devices found.
4. Load a track. Its name appears on the matching deck.

## 2. Connect the audio

Skip this section if you only want a setlist. To record sound, you need an audio interface with a stereo line input.

### XDJ-XZ

Connect **MASTER 1**, **MASTER 2** or **BOOTH** on the XZ to the line inputs on your audio interface, then connect the interface to your laptop by USB.

![XDJ-XZ MASTER or BOOTH output into an audio interface, which connects to the laptop by USB](images/audio-xz.png)

**The output you choose affects your recording level:**

| Output | Sockets | Recording level changes when you turn |
| --- | --- | --- |
| MASTER 1 | XLR | the **MASTER LEVEL** knob |
| MASTER 2 | RCA | the **MASTER LEVEL** knob |
| BOOTH | 1/4-inch jack | the **BOOTH LEVEL** knob |

Which one is best depends on your own setup: which outputs are already feeding speakers, which cables you have, and which inputs your interface takes. If you can, pick the one you're least likely to adjust during your set. Set your recording level with that knob where you'll have it on the night, and leave some headroom in case you turn it up.

Not sure which to use? Email **[conduit@gaffware.com](mailto:conduit@gaffware.com?subject=Conduit%20audio%20setup)** with your player or mixer model and your audio interface.

The XZ's own USB audio input can't be recorded in Conduit, which is why you need the interface.

### A separate mixer

Connect **REC OUT** on the mixer to the line inputs on your audio interface, then connect the interface to your laptop by USB. The players stay connected to the mixer as normal.

![Mixer REC OUT into an audio interface, which connects to the laptop by USB](images/audio-mixer.png)

## 3. Set up recording in Conduit

1. Tick **Record audio**. The first time, Conduit asks for your audio source. Choose the input on your audio interface, not one marked as a microphone.
2. Tick **Preview monitor level** and play the loudest part of a track.
3. Adjust the gain on your interface until the peaks sit around **-10 to -6 dB**. If the clip light comes on, turn it down.
4. Press **Start**.

Conduit remembers your source for next time. To pick a different one, press **Change...** before you start.

Setlists and recordings are saved in `Documents\Conduit`.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| No devices appear | Check the network cable and that the players are on. Close rekordbox. Allow Conduit on private networks in Windows Firewall. |
| A deck shows no track name | Check that the track was exported to the USB drive from rekordbox. |
| A banner says another copy of Conduit is on the network | Close Conduit on the other computer, then restart it on this one. |
| An input says "Can't be recorded from" | Windows can't read that input's format. The XZ's USB audio does this. Use an audio interface. |
| "Audio off: ... not found" | Reconnect your interface, then tick **Record audio** again. |
| "Very quiet" appears under the meter | Turn up the gain on your interface, or the output level on your mixer. |
| The recording gets louder or quieter partway through | The level knob for that output was turned during the set. On the XZ, that's MASTER LEVEL or BOOTH LEVEL. |
| The recording is distorted | Turn down the interface gain. If it still distorts, turn down the mixer's output. |

Still stuck? Email **[conduit@gaffware.com](mailto:conduit@gaffware.com?subject=Conduit%20setup%20help)** with your log files attached. To find them, open **About > Report a bug** in Conduit and choose **Open log folder**.
