# Media Files

This folder contains media files for the Coworking Space website project.

## Structure

### Images
- `images/` - Website images and graphics
  - `hero/` - Hero section images
  - `zones/` - Coworking zone images
  - `features/` - Feature section images
  - `logos/` - Company logos and icons

### Videos
- `videos/` - Video files
  - `tours/` - Virtual tour videos
  - `promotional/` - Promotional videos
  - `background/` - Background videos for modals

### Audio
- `audio/` - Audio files
  - `background/` - Background music
  - `notifications/` - Notification sounds

## Usage

### Images
```html
<img src="media/images/hero/workspace-hero.jpg" alt="Hero Image">
```

### Videos
```html
<video autoplay muted loop>
    <source src="media/videos/background/tech-bg.mp4" type="video/mp4">
</video>
```

### Audio
```html
<audio src="media/audio/notifications/success.mp3"></audio>
```

## File Naming Convention

- Use lowercase letters
- Use hyphens (-) instead of spaces
- Include descriptive names
- Use appropriate file extensions:
  - Images: .jpg, .png, .webp, .svg
  - Videos: .mp4, .webm
  - Audio: .mp3, .wav

## Optimization

- Compress images before adding
- Use WebP format when possible
- Optimize videos for web
- Keep file sizes reasonable for fast loading
