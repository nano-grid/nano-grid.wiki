# nn-video

The **nn-video** component wraps a native **video** element and allows you to declaratively set the video source, format, and width via attributes.

## Usage

```html
<nn-video
  url="..."
  format="video/mp4"
  width="480">
</nn-video>
```

## Attributes
| Attribute | Description |
|-|-|
| url | The source URL of the video file. Required for playback. |
| format | The MIME type of the video (e.g., video/mp4). Defaults to video/mp4 if omitted. |
| width | The pixel width of the rendered video element. Optional. |