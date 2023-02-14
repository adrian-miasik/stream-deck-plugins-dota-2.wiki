<h2 align="center">Roshan Timer</h2>
<p align="center">
  <img src="StreamDeckPluginsDota2/images/actions/roshan-timer@2x.png" width="128">
</p>
<p align="center"> Keep track of Roshan's respawn time and item drops.</p>

### How to Use
| Action       | Result                                                      |
|--------------|-------------------------------------------------------------|
| Single Press | Start / Pause / Resume timer                                |
| Long Press   | Restart timer                                               |
| Double Press | Increase Roshan death count (Do this everytime Roshan dies) |

### Timer States
<img src="StreamDeckPluginsDota2/design/roshan-timer-table.png" width="720px">

#### Default
> - Timer has not been started. **Press on Roshan's first death to begin the timer.**

<img src="StreamDeckPluginsDota2/images/actions/roshan-timer.png" width="64">

---

#### Dead
> - **Dead** when the timer is less than 8 minutes.

<img src="StreamDeckPluginsDota2/images/actions/dead0.png" width="64">

- First Death
- Roshan has previously dropped: `Aegis of the Immortal`
<br>

<img src="StreamDeckPluginsDota2/images/actions/dead1.png" width="64">

- Second Death
- Roshan has previously dropped: `Aegis of the Immortal` + `Aghanims Shard` 
<br>

<img src="StreamDeckPluginsDota2/images/actions/dead2.png" width="64">

- Third Death
- Roshan has previously dropped: `Aegis of the Immortal` + `Cheese` + (`Refresher Shard` OR `Aghanims Blessing`)
<br>

<img src="StreamDeckPluginsDota2/images/actions/dead3.png" width="64">

- Fourth Death
- Roshan has previously dropped: `Aegis of the Immortal` + `Cheese` + `Aghanims Blessing` + `Refresher Shard`

---

#### Maybe & Alive
> - **Maybe** when the timer is between 8-11 minutes.
> - **Alive** when the timer is 11 minutes or more.

<img src="StreamDeckPluginsDota2/images/actions/maybe0.png" width="64">
<img src="StreamDeckPluginsDota2/images/actions/alive0.png" width="64">

- First Death
- Roshan is going to drop: `Aegis of the Immortal` + `Aghanims Shard`
  <br>

<img src="StreamDeckPluginsDota2/images/actions/maybe1.png" width="64">
<img src="StreamDeckPluginsDota2/images/actions/alive1.png" width="64">

- Second Death
- Roshan is going to drop: `Aegis of the Immortal` + `Cheese` + (`Refresher Shard` OR `Aghanims Blessing`)
  <br>

<img src="StreamDeckPluginsDota2/images/actions/maybe2.png" width="64">
<img src="StreamDeckPluginsDota2/images/actions/alive2.png" width="64">

- Third Death
- Roshan is going to drop: `Aegis of the Immortal` + `Cheese` + `Aghanims Blessing` + `Refresher Shard`
  <br>

<img src="StreamDeckPluginsDota2/images/actions/maybe3.png" width="64">
<img src="StreamDeckPluginsDota2/images/actions/alive3.png" width="64">

- Fourth Death
- Roshan is going to drop: `Aegis of the Immortal` + `Cheese` + `Aghanims Blessing` + `Refresher Shard`