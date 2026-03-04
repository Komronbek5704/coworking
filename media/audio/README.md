# Audio Files

This folder contains all audio files for the Coworking Space website.

## Categories

### Notification Sounds
- `success.mp3` - Success notification sound
- `error.mp3` - Error notification sound
- `message.mp3` - New message notification
- `booking-confirmed.mp3` - Booking confirmation sound
- `tour-booked.mp3` - Virtual tour booking sound

### Background Music
- `ambient-workspace.mp3` - Ambient background music
- `upbeat-productivity.mp3` - Upbeat productivity music
- `calm-focus.mp3` - Calm focus music

### Voice Overs
- `welcome-uz.mp3` - Welcome message (Uzbek)
- `welcome-ru.mp3` - Welcome message (Russian)
- `tour-guide-uz.mp3` - Virtual tour guide (Uzbek)
- `tour-guide-ru.mp3` - Virtual tour guide (Russian)

## Audio Specifications

### Notification Sounds
- **Format**: MP3
- **Duration**: 0.5-2 seconds
- **Bitrate**: 128 kbps
- **Sample Rate**: 44.1 kHz

### Background Music
- **Format**: MP3
- **Duration**: 2-5 minutes (looped)
- **Bitrate**: 192 kbps
- **Sample Rate**: 44.1 kHz

### Voice Overs
- **Format**: MP3
- **Bitrate**: 128 kbps
- **Sample Rate**: 44.1 kHz
- **Quality**: Studio recorded

## Usage Examples

### Notification Sounds
```javascript
// Play success sound
const audio = new Audio('media/audio/notifications/success.mp3');
audio.play();
```

### Background Music
```html
<audio id="bgMusic" loop>
    <source src="media/audio/background/ambient-workspace.mp3" type="audio/mpeg">
</audio>
```

### Voice Overs
```javascript
// Play welcome message
function playWelcome(language) {
    const audio = new Audio(`media/audio/voice/welcome-${language}.mp3`);
    audio.play();
}
```

## Best Practices

- Keep audio files small for fast loading
- Use compression for web optimization
- Provide fallback formats if needed
- Consider user preferences for auto-play
- Add volume controls for background music
- Test across different browsers
