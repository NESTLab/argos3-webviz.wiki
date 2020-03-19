Server accepts commands through Websockets "message".

Each message has the format,

```json
{
  "command": "play",
  "...": "..."
}
```
Except `command` additional parameters are command specific.

## Control simulation
To control simulation, Webviz server accepts the following messages over websockets.

### Play
Command to start/play the experiment.

```json
{ "command": "play" }
```
**Note:** It will not work if the state of experiment is `Playing`, `Fast-forwarding` or `Done`)

### Pause
Command to pause the experiment.

```json
{ "command": "pause" }
```
**Note:** It will not work if the state of experiment is `Paused` or `Done`)


### Step
Command to run one step in the experiment.

```json
{ "command": "step" }
```
**Note:** It will not work if the state of experiment is `Done`)
It will pause the experiment when one step is executed.

### Fast forward
Command to Fastforward the experiment.

```json
{
  "command": "fastforward",
  "ff_draw_frames_every": 10
}
```
`ff_draw_frames_every` is optional, and defaults to value defined in experiment(.argos) file, like
```xml
<visualization>
  <webviz ff_draw_frames_every=10 />
</visualization>
```
**Note:** It will not work if the state of experiment is `Fast-forwarding` or `Done`)

### Reset
Command to reset the experiment.

```json
{ "command": "reset" }
```

