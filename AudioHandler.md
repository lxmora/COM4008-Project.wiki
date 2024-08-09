Class AudioHandler()

### Attributes

* Channel bgChannel - defines a channel for background audio

* Channel fxChannel - defines a channel for effects audio

* Sound moveSound - stores the audio for movement

* Sound popSound - stores the audio for the balloon being popped

* Sound passiveBgMusic - stores the audio for the passive background music

* Sound activeBgMusic - stores the audio for the passive background music

### Functions

playPopSound(self) - plays the pop audio in the appropriate channel

playMoveSound(self) - plays the movement sound in the appropriate channel

activeBg(self) - sets the background music to the active state (with the "guitar")

passiveBg(self) - sets the background music to the passive state (just the drum)