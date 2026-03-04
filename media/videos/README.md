# Videos

This folder contains all video files for the Coworking Space website.

## Categories

### Virtual Tours
- `coworking-space-tour-4k.mp4` - Main virtual tour video (4K)
- `coworking-space-tour-hd.mp4` - HD version for slower connections
- `zone-tour-tech-lab.mp4` - Tech lab zone tour
- `zone-tour-creative-studio.mp4` - Creative studio tour

### Background Videos
- `tech-background-loop.mp4` - Technology background for modals
- `workspace-ambient.mp4` - Ambient workspace video
- `futuristic-animation.mp4` - Futuristic animation

### Promotional
- `intro-coworking.mp4` - Website introduction video
- `day-in-life.mp4` - A day in coworking space
- `testimonials.mp4` - Client testimonials video

## Video Specifications

### Virtual Tours
- **Resolution**: 3840x2160 (4K) / 1920x1080 (HD)
- **Format**: MP4 (H.264)
- **Duration**: 2-5 minutes
- **Frame Rate**: 30fps
- **Bitrate**: 8-15 Mbps (4K), 3-6 Mbps (HD)

### Background Videos
- **Resolution**: 1920x1080
- **Format**: MP4 (H.264)
- **Duration**: 10-30 seconds (looped)
- **Frame Rate**: 24fps
- **Bitrate**: 2-4 Mbps

## Usage Examples

### Virtual Tour
```html
<video controls poster="media/images/tour-poster.jpg">
    <source src="media/videos/tours/coworking-space-tour-4k.mp4" type="video/mp4">
    <source src="media/videos/tours/coworking-space-tour-hd.mp4" type="video/mp4">
</video>
```

### Background Video
```html
<video autoplay muted loop playsinline>
    <source src="media/videos/background/tech-background-loop.mp4" type="video/mp4">
</video>
```

## Optimization Tips

- Use multiple resolutions for different connection speeds
- Include poster images for better UX
- Optimize for web streaming
- Consider using adaptive streaming for long videos
- Add captions for accessibility
