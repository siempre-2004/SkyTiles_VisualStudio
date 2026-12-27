# SkyTiles

A 32 × 32 map fits in 1,024 tiles. The largest map here has 1,048,576. How much of it should the renderer visit when the camera barely moves?

[Try the tile map in your browser](https://siempre-2004.github.io/projects/skytiles.html#tile-lab) · [Original demo on Google Drive](https://drive.google.com/file/d/1Vat6sJopQUEhvtTQxwIkVBK4aIclRVku/view?usp=sharing) · [CLion version for macOS](https://github.com/siempre-2004/SkytilesMap_ClionMac)

## Compare the two views

Open [raylib_template.sln](raylib_template.sln) in Visual Studio 2022 with the C++ desktop tools. Select **Debug / x64** and press F5. Run from the repository root so the program can find `Source/sky.png` and the tilesheet. Dependencies are under `External/`.

1. Pan with the arrow keys. **Tab** switches between the 32 × 32 and 1024 × 1024 maps. **R** selects the 128 × 128 map.
2. With **F** off, nearby chunks draw in full. Press **F** to check individual tiles against the camera. Press **G** to shrink the visible region so you can see the cutoff. Turning F off resets G.
3. Press **Space** to shuffle tiles. On the small map, **C** toggles the camera constraint. If the lock follows you to another map, return to the small map to release it.

## A slower camera

[Fork SkyTiles](https://github.com/siempre-2004/SkyTiles_VisualStudio/fork) and change `move_speed` from `500.0f` to `150.0f` in [Source/app.cpp](Source/app.cpp). Rebuild and pan slowly across a chunk boundary. Watch the edge of the screen for tiles that appear late.
