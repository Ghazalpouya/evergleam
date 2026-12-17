# Evergleam

*A Christmas tree written in light.*

**Try it:** https://ghazalpouya.github.io/evergleam/

Evergleam is an interactive 3D Christmas tree drawn entirely in text characters. The tree grows branch by branch, with falling snow, garlands, ornaments, warm twinkling lights and presents underneath. You can turn the tree and open the gifts with your mouse or with hand gestures through your webcam, and each gift bursts into a "Merry Christmas" made of glowing particles.

## Hand gestures

- **Turn the tree:** draw circles in the air with your finger.
- **Open a gift:** point at it and tap your finger.
- **Shrink and grow:** bring all five fingertips together to shrink the tree, then open your hand to let it grow back.

## Features

- Five colour themes and four tree styles, including one written in words
- Four Christmas songs (public-domain recordings by the US Air Force Band)
- Hand tracking runs in the browser with MediaPipe, and the camera video stays on your computer
- A single HTML file with no build step

## Run it

The camera only works on `localhost` or https, so serve the folder locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

---

Made by Ghazal · [X: @byghazal_](https://x.com/byghazal_)
