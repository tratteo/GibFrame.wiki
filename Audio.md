## [AudioManager](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/Audio/AudioManager.cs)
### Properties
- `public bool SoundActive { get; private set }`     
Is the sound currently active   

- `public bool MusicActive{ get; private set }`     
Is the music currently active

### Methods

- `public void PlaySound(string name)`   
Play the specified sound   

- `public void StopSound(string name)`   
Stop the specified sound
- `public bool IsSoundPlaying(string name)`   
Is the specified sound currently playing
- `public void SmoothOutSound(string name, float duration)`   
Smooth-out the specified sound
- `public void SmoothOutSound(string name, float duration)`   
Smooth-in the specified sound
- `public void ChangeSoundsVolume(float volume)`   
Change the volume of all sounds
- `public void ToggleSounds(bool active)`   
Toggle the state of all sounds
- `public void PlayMusic(string name)`   
Play the specified music
- `public void StopMusic(string name)`   
Stop the specified music
- `public bool IsMusicPlaying(string name)`   
Is the specified music currently playing
- `public void SmoothOutMusic(string name, float duration)`   
Smooth-out the specified music
- `public void SmoothInMusic(string name, float duration)`   
Smooth-in the specified music
- `public void ChangeMusicVolume(float volume)`   
Change the volume of all musics
- `public void ToggleMusic(bool active)`   
Toggle the state of all musics