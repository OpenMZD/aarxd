# Which cprxd messages can aarxd share?

This goes with ADR-02 and [issue 1](https://github.com/OpenMZD/aarxd/issues/1). It sorts every message `cprxd` has into shared, CarPlay-only, or Android Auto-only, so the shared crate starts from the right list.

Read from the code on Dec 30, 2026: `cprxd` 772eb8a, `greenlight` 7ff7d90, `mzd-kit` 73fe855, `aarxd` 2a996ad.

**How to read the tables:** the "Today" column is what I found in the code. "Where it goes" and "What changes" are my suggestions.

## The short version

| | Shared as is | Shared after a change | CarPlay-only | Total |
|---|---|---|---|---|
| Commands (host to daemon) | 9 | 6 | 1 | 16 |
| Events (daemon to host) | 7 | 4 | 3 | 14 |

- **The other sockets:** `hid.sock` and the video socket can be shared as they are. Nothing seems to use `gps.sock` today, so aarxd can skip it.
- **New for both:** a standby command that covers every phone.
- **New for Android Auto:** driving state (at least the parking brake and whether the car is moving). Everything else it needs for wireless v1 fits a message that already exists, some with the changes below.
- **Don't send every `forget_device` to both daemons:** forgetting an Android phone could delete a paired iPhone (see command 11).
- **Watch out for:** Greenlight drops the connection if it gets an event it doesn't know, so aarxd can't send new events to an unmodified Greenlight.

## Commands

| # | Command | Today | Where it goes | What changes |
|---|---|---|---|---|
| 1 | `set_night_mode` | Sent on connect and when the headlights change | Shared | Nothing. Android Auto has day and night too [1] |
| 2 | `change_modes` | Apple's take, borrow, and unborrow. Greenlight only ever fills in `screen` | Shared after a change | See "Screen, sound, and navigation" below |
| 3 | `request_ui` | Apple URLs. Greenlight sends an empty one, `maps:`, and `nowplaying:` | Shared after a change | Name the place (home, maps, music) and let each daemon translate it. Android Auto has keys for all 3 [1] |
| 4 | `request_keyframe` | Sent whenever the projected screen comes back | Shared | Nothing on the wire. How aarxd gets a new keyframe from the phone still has to be tested |
| 5 | `send_hid` | 8 buttons. Greenlight uses 5 here: voice, next, previous, answer, and hang up. Home and Back go over `hid.sock`, and play/pause is never sent | Shared after a change | Neutral names, like `voice` instead of `siriVoicePulse`. Android Auto has a match for each [1] |
| 6 | `set_oem_icons` | Icon for the "back to the car" button | CarPlay-only | |
| 7 | `send_location` | cprxd only reads the NMEA text and ignores `fix`. Greenlight sends both | Shared after a change | Make `fix` the main field, since Android Auto takes plain values (latitude, longitude, speed, bearing) [1]. Leave out speed or heading when it's unknown, since Greenlight fills them in with 0 today. NMEA stays for CarPlay |
| 8 | `set_nav_gain` | Volume for spoken directions | Shared | Nothing, if aarxd gets the same kind of mixer |
| 9 | `disconnect_session` | Ends the session and also holds off reconnects | Shared after a change | Add an optional `session_id`. Keep the hold for when someone disconnects on purpose, and use standby for switching phones. `clear_bt_last` is cprxd's own storage, so it stays there |
| 10 | `set_pairing_mode` | Drops the live session and opens pairing | Shared | Nothing. The host sends it to both |
| 11 | `forget_device` | By `bt_mac` or by Apple's `controller_id`. If cprxd doesn't know the `bt_mac`, and it has only one iPhone with no Bluetooth address saved, it deletes that iPhone | Shared after a change | Only send it to the daemon that phone uses, or make an unknown `bt_mac` do nothing. `controller_id` stays CarPlay-only |
| 12 | `clear_pairings` | Clears every saved phone | Shared | Nothing. The host sends it to both |
| 13 | `dump_diag` | Works, but Greenlight never sends it | Shared | Nothing |
| 14 | `connect_session` | With a `bt_mac`, it waits for that phone and holds off the others. Without one, it clears every hold | Shared | Nothing on the wire. With 2 daemons the host should always name the phone, and only send it to the daemon that phone uses |
| 15 | `set_nav_split` | Directions on the left, music on the right | Shared | Nothing, if aarxd gets the same kind of mixer |
| 16 | `set_audio_output_ready` | Tells cprxd whether the speakers are awake | Shared | Same message, different work inside. aarxd would hold back audio focus so music stays on the phone (ADR-04) |

## Events

| # | Event | Today | Where it goes | What changes |
|---|---|---|---|---|
| 1 | `hello` | Greenlight only cares that it arrived | Shared | Add a field that says which daemon it is. Greenlight ignores fields it doesn't know, so this is safe now |
| 2 | `session_state` | Has `session_id`, but Greenlight's copy of the type doesn't, so it goes unused | Shared | Nothing on the wire. The host has to start using `session_id`, and `wireless` already covers a wired or wireless badge |
| 3 | `modes_changed` | Who has the screen, audio, directions, call, and voice. Greenlight leans on this a lot | Shared after a change | Neutral names (`carplay_connected`, `controller`, and `accessory` are Apple's) |
| 4 | `route_guidance` | Feeds the HUD | Shared after a change | Keep the turn, road, distance, and time. `maneuver_state`, `junction_type`, and `maneuver_raw_code` are raw Apple values, so aarxd leaves them out |
| 5 | `call_state` | Call timer and audio focus | Shared | Nothing on the wire. `muted` is always `false` in cprxd today, so the host shouldn't trust it. Android Auto can show call info too [1] |
| 6 | `oem_icon_requested` | Greenlight handles it, but cprxd never sends it | CarPlay-only | Could be removed |
| 7 | `location_control` | Phone turns GPS on or off, with a list of NMEA types | Shared after a change | Keep `active`. The NMEA list is CarPlay-only |
| 8 | `night_mode_ack` | Sent even with no phone connected, so it only means the daemon got the setting. Greenlight ignores it | Shared | Nothing, as long as it keeps meaning that |
| 9 | `hid_set_input_mode` | Greenlight ignores it | CarPlay-only | |
| 10 | `disable_bluetooth` | Greenlight ignores it | CarPlay-only | |
| 11 | `alt_audio_state` | On while directions are being spoken | Shared | Nothing |
| 12 | `radio_priority` | Goes straight to the Wi-Fi and Bluetooth sharing setting | Shared | Nothing on the wire. The host should only listen to the active daemon, otherwise the idle one's `false` cancels the other's `true` |
| 13 | `diag_dump` | Answer to `dump_diag` | Shared | Nothing |
| 14 | `time_observation` | Only the simulator sends it. The real daemon has the code but nothing calls it | Shared after a change | The 2 source names are Apple's. Not needed for v1 |

## The other sockets

| Socket | Today | Where it goes |
|---|---|---|
| `hid.sock` | `T` (1 finger), `MT` (up to 4), and `K` (knob, Home, and Back). Greenlight uses all 3 | Shared. Android Auto takes touch and a rotary knob [1] |
| Video (`/run/mzd/vpu-stream.sock`) | A 4-byte length, then an H.264 frame | Shared. See the note under standby |
| `gps.sock` | cprxd listens, but I found nothing in Greenlight or mzd-kit that sends to it | Skip in aarxd. Greenlight already uses `send_location` |
| `carplay-incoming` (a marker file, not a socket) | cprxd creates it early in a connection. I found nothing that reads it | CarPlay-only |

## Screen, sound, and navigation

`change_modes` looks like the most Apple-shaped message, but 3 of its fields line up with the 3 kinds of focus Android Auto has:

| In `change_modes` | In Android Auto [1] |
|---|---|
| `screen` | video focus |
| `main_audio` | audio focus |
| `turn_by_turn` | navigation focus |

So a neutral version could be "who has the screen, the audio, and navigation, and is it temporary". Each daemon would translate it. `phone_call` and `speech` could stay CarPlay-only.

That would also cover the `SetVideoActive` idea in ADR-02, as giving the screen back to the car already means the phone can stop sending video.

## Standby

**What cprxd does today:** the hold is tied to `disconnect_session`. When cprxd knows the phone's Bluetooth address, a different iPhone that isn't blocked itself lifts the hold by connecting over Bluetooth. The first iPhone stays blocked. It's also only kept in memory, so a restart clears it.

**What I'd do:** add one command, `set_standby { active }`. Only the host can turn it on or off.

| While on standby | Commands |
|---|---|
| Accept and remember | `set_night_mode`, `set_nav_gain`, `set_nav_split`, `set_audio_output_ready`, `set_oem_icons` |
| Still do | `disconnect_session`, `forget_device`, `clear_pairings`, `dump_diag` |
| Refuse and log | `change_modes`, `request_ui`, `request_keyframe`, `send_hid`, `send_location`, `connect_session` |
| Needs a decision | `set_pairing_mode` (see the questions) |

Switching phones would then go like this, with no timers guessing when it's safe:

1. The host turns on standby for the active daemon.
2. That daemon ends its session, closes the video socket, and then says it's done, even if it was already idle.
3. The host turns off standby on the other daemon and sends it `connect_session`.

**Step 2 needs a clear "done" message.** `session_state` with `connected: false` isn't enough today. cprxd only signals the video thread to stop, so the socket can still be open when that event goes out, and it may not send the event at all if no phone was connected.

**The video socket is why that matters.** The video player keeps only the newest connection and drops the older one, and cprxd reconnects when it gets dropped. From reading both sides, 2 daemons sending video at once could keep knocking each other off (I haven't run this).

## session_id

- It's only on `session_state`, and it starts at 1 each time a daemon starts. Both daemons will have a session 1, so the host has to track which daemon it came from, and drop what it knew whenever that daemon's connection closes.
- **Commands:** only `disconnect_session` needs one, so a late disconnect can't end a newer session. Settings and saved-phone commands don't. Buttons, screen changes, and `request_ui` could also hit the wrong session if they land late, so the host should clear anything still queued when a session ends.
- **Events:** I'd leave it off the others. They come in order, so they should belong to the last `session_state`. That only works if the daemon drops anything left over from an old session, and cprxd doesn't do that for everything yet. If the host reconnects, cprxd sends the current session first and then whatever was still queued. That needs fixing in the shared code, or the events need an ID too.

## What Android Auto needs that cprxd doesn't have

**For wireless v1**
- **Driving state:** the parking brake and whether the car is moving, to lock things like the keyboard. `USER_REQUIREMENTS.md` section 6 asks for it. Android Auto can take gear and speed too [1], but I don't know yet if it needs them. CarPlay has a similar switch (`setLimitedUI` in cprxd's `WIRE_SPEC.md`) that cprxd doesn't send yet, so this one could end up shared.
- **Wi-Fi name, password, and channel:** cprxd gets these from mzd-kit when it starts. The same way should work for aarxd, so I don't think v1 needs a command for it.
- **Track info:** optional. Android Auto can send what's playing [1], and cprxd has no message for that.

**For wired, later (issue 2)**
- Phone plugged in and unplugged
- Ignore wired phones, and remember "just charge" for each phone
- The "switch to this phone?" prompt

## Where the code and docs disagree

1. **Reconnecting mid-drive:** if Greenlight restarts during a session, cprxd resends `radio_priority`, `session_state`, and location, but not `modes_changed`, `call_state`, `route_guidance`, or `alt_audio_state`. The simulator does resend those, so testing with `--sim` hides it, even though the docs say it matches the real daemon.
2. **`oem_icon_requested`** is documented, but nothing sends it.
3. **`fix` in `send_location`** is documented as optional, but the docs don't say it's ignored.
4. **`session_id: 0`** is documented for when no phone has connected yet, but only the simulator sends that.
5. **Greenlight's copy of the types is behind.** It's missing `session_id`, `peer_ip`, and `alsa_xruns`. A shared crate would fix this.

The names and counts match everywhere else: 16 commands and 14 events in the code, the docs, and the test fixtures.

## Questions for Alex

1. **Rename now or later?** aarxd only works with an unmodified Greenlight if it keeps today's names. I'd keep them for the first test, have aarxd accept and log the CarPlay-only commands, and rename everything together once the shared crate is in.
2. **How should a daemon start?** If one restarts while the other is in use, it shouldn't grab a phone before the host connects. A startup flag would cover it, like the `--start-audio-output-unready` one cprxd already has.
3. **What happens while pairing?** The host doesn't know yet if a new phone is an iPhone or an Android. I'd pause the current phone and let both daemons look, but only let one start a session once the host knows which kind of phone it is. Greenlight ends any session that connects during pairing today, so that part has to change too.
4. **Who handles call audio?** ADR-04 leaves this open. If it goes over normal Bluetooth, `call_state` is enough and aarxd never touches the audio.

## Sources

[1] Google's [Desktop Head Unit page](https://developer.android.com/training/cars/testing/dhu), which lists what a head unit can send to Android Auto. It shows what exists, not the exact messages, so those still need to be worked out. It doesn't cover wireless.

The part about unknown events comes from a small test against Greenlight's own parser: a made-up event gets an error, and Greenlight closes the connection on that error. Extra fields on an event it knows are fine.
