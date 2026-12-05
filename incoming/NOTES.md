Wildscar build 7 (v0.7.0): smoother on PC

- The PC version now uses the Vulkan renderer (falls back to DirectX 12 or OpenGL if needed). Phones keep the light renderer.
- Battles draw about 200 objects a frame instead of about 1,400 (trees and grass are batched), exploring about 570 instead of 1,550, and people are much cheaper to draw.
- Shadows are cheaper: two cascades instead of four, and grass, flowers, reeds and effects no longer cast them.
- New in Options: Graphics quality (Low / Medium / High) and a Show FPS counter switch.
