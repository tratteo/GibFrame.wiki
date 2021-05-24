## [AudioManager](https://github.com/tratteo/com.tratteo.gibframe/blob/main/Runtime/Scripts/Audio/AudioManager.cs)
### Properties
- `public static AudioManager Instance { get; private set }`     
The singleton instance of the AudioManager   

### Methods

- `public void PlaySound(string name)`   
Play the specified sound   

- `public void StopSound(string name)`   
Stop the specified sound
- `public bool IsSoundPlaying(string name)`   
Is the specified sound currently playing
- `public void SmoothOutSound(string name, float duration)`   
Smooth-out the specified sound
- `public void SmoothInSound(string name, float duration)`   
Smooth-in the specified sound
- `public void ChangeSoundsVolume(float volume)`   
Change the volume of all sounds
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
