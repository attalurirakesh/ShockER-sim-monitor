# Media library

Extra artefacts (chest X-ray images, echo or POCUS clips, scanned reports) go in this folder and are listed in `library.json`. The simulator loads the list when the page opens and adds the items to the instructor's Artefacts library.

Each entry looks like this:

```json
[
  {"id": "cxr_ptx_img", "cat": "imaging", "title": "CXR: left tension pneumothorax (image)", "show": "Chest X-ray", "src": "library/cxr_ptx.jpg", "type": "image", "caption": "Portable AP, supine"},
  {"id": "echo_tamp_clip", "cat": "echo", "title": "Echo: tamponade (clip)", "show": "Echocardiogram", "src": "library/echo_tamp.mp4", "type": "video"}
]
```

- `title` is what the instructor sees (it can name the diagnosis); `show` is the heading the learners see.
- `cat` is one of `ecg`, `abg`, `labs`, `bedside`, `imaging`, `echo`, `media`.
- Use JPEG, PNG or WebP for images and MP4 or WebM for video. Keep files small (under about 2 MB each) so they load quickly on the monitor.
- Only use images you have the right to share, with no patient identifiers.
