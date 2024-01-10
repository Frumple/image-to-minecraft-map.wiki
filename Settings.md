# General Settings

## **Minecraft Version**

| Minecraft Version        | Minimum Snapshot | Base Colors* | Map Colors* |
| ------------------------ | -----------------| ------------ | ----------- |
| **Java 1.8.1 to 1.11.2** | 1.8.1-pre1       | 35           | 140         |
| **Java 1.12 to 1.15.2**  | 17w17a           | 51           | 204         |
| **Java 1.16 to 1.16.5**  | 1.16-pre6        | 58           | 232         |
| **Java 1.17 or newer**   | 21w16a           | 61           | 244         |

\* *Excluding transparent colors*

Map items in Minecraft only support a limited palette of map colors, with more colors being added in recent versions. This palette is constructed from a number of base colors. Each base color is associated with 4 map colors, with each map color being a certain shade of the base color. For more details, see this article on the [map file format][map-file-format].

<br />
<div align="center">
  <img src="https://user-images.githubusercontent.com/68396/216801132-654610de-f228-45c1-84c8-09e70ab87060.png" />
  <div><em>All 244 map colors currently supported in Minecraft, excluding the transparent colors.</em><sup><a href="#1">[1]</a></sup></div>
</div>
<br />

In general, you should select the Minecraft version setting that matches the version that you would like to upload the map file to. Selecting an older or newer version than the one you are targeting is not guaranteed to work due to unsupported colors, or changes to the map file format between versions.

## **Number of Maps**

Sets the number of horizontal and vertical maps to create from your image. 

- Set to **1 x 1** for a single map.
- A maximum of a 10 x 10 grid can be created. 
- Note that processing will take longer with more maps.

# Step 1: Preprocess

This step processes and resizes the source image into the dimensions of Minecraft map items (128 by 128 pixels each).

## **Resize to...**

| Fit<sup><a href="#2">[2]</a></sup> | Fill (Crop) | Stretch |
| ---------------------------------- | ----------- | ------- |
| ![resize-to-fit](https://user-images.githubusercontent.com/68396/216799365-6ecd4dfc-7bed-4366-b7ef-d97d56087af4.png) | ![resize-to-fill](https://user-images.githubusercontent.com/68396/216799371-3b97915b-a88c-4e81-a343-ee1326628575.png) | ![resize-to-stretch](https://user-images.githubusercontent.com/68396/216799372-dc21ab20-db85-48fd-93cc-d47b08f22c57.png) |

| Resize to...    | Description | If the width and height are unequal: |
| --------------- | ----------- | ------------------------------------ |
| **Fit**         | Resizes the image to fit within the map item dimensions while retaining the image's aspect ratio. | There will be excess space on the top/bottom or sides of the image that will be filled in by the color set in the **Background** setting.
| **Fill (Crop)** | Resizes the image to fill the entirety of the map item dimensions while retaining the image's aspect ratio. | The top/bottom or sides of the image will be cropped out.
| **Stretch**     | Resizes the image to stretch across the entirety of the map item dimensions without retaining the image's aspect ratio. | The smaller dimension is stretched until it is equal to the larger dimension.

## **Resize Quality**

Sets the amount of image smoothing when resizing the source image.

**Note: This setting only works on Chrome or Edge. It has no effect on Firefox or Safari.**

| None (Pixelated)* | High |
| ----------------- | ---- | 
| ![resize-quality-none](https://user-images.githubusercontent.com/68396/216801597-b1c29dc2-d927-4117-9c89-4aafa40a170e.png) | ![resize-to-fill](https://user-images.githubusercontent.com/68396/216799371-3b97915b-a88c-4e81-a343-ee1326628575.png) |

\* *Note the jagged diagonal edges and unaliased text.*

| Resize Quality       | Description |
| -------------------- | ----------- |
| **None (Pixelated)** | No smoothing. Best used for pixel art.                     |
| **Low**              | Low amount of smoothing.                                   |
| **Medium**           | Medium amount of smoothing.                                |
| **High**             | High amount of smoothing. Best used for most other images. |

## **Background**

Sets the background color of the intermediate image.

| Transparent | Black | White |
| ----------- | ----- | ----- |
![resize-to-fit](https://user-images.githubusercontent.com/68396/216799365-6ecd4dfc-7bed-4366-b7ef-d97d56087af4.png) | ![background-black](https://user-images.githubusercontent.com/68396/216801721-63496324-deb9-4d80-926f-a405761a4159.png) | ![background-white](https://user-images.githubusercontent.com/68396/216801722-145f441e-3687-4d91-a164-ee4451bcad73.png) |

# Step 2: Reduce Colors

This step takes the 16,777,216 (256<sup>3</sup>) possible colors in an image and reduces them to the 244 (or less) map colors.

## **Color Difference**

For every pixel in the image, we need to find the map color nearest to the pixel's color. There are many different algorithms for calculating the nearest color that involve complicated mathematics and color spaces, but for our purposes the main points to keep in mind are:

- **When in doubt, just use the "CompuPhase" algorithm, as it should be good enough for most images.**
- Algorithms using the sRGB color space are faster, but sRGB is not [perceptually uniform][perceptually-uniform]. This means that while a map color may be considered the "nearest" mathematically using numerical RGB values, it may not appear to be the "nearest" when perceived by the human eye.
- [DeltaE algorithms][deltae-tutorial] attempt to address this by comparing the colors in the [CIELAB color space][cielab], which has better (though not perfect) perceptual uniformity. These algorithms are slower, but are more likely to produce perceivably accurate results.

| Example Image<sup><a href="#3">[3]</a></sup> | [CompuPhase][compuphase] | 
| -------------------------------------------- | ------------------------ | 
![big-blue-sky-source](https://user-images.githubusercontent.com/68396/216800884-4523f6c3-1d16-45b3-8080-cd0b5971c9d6.png) | ![color-diff-compuphase](https://user-images.githubusercontent.com/68396/216800572-a747466d-7bf7-4048-92d5-6ff5baa382e1.png) |

| [Euclidean][euclidean] | [DeltaE 1976][deltae-1976] |
| ---------------------- |  ------------------------- |
| ![color-diff-euclidean](https://user-images.githubusercontent.com/68396/216800576-3a4f2ebc-8bd3-4ae1-92f6-7c0faa27de48.png) | ![color-diff-deltae-1976](https://user-images.githubusercontent.com/68396/216800583-066dc1e3-e03c-42d3-a6fb-5488a6921772.png) |

| [CMC 1984][cmc-1984] | [DeltaE 2000][deltae-2000] |
| -------------------- | -------------------------- |
| ![color-diff-cmc-1984](https://user-images.githubusercontent.com/68396/216800910-865be221-3ffc-4fb6-90ae-703f50653acc.png) | ![color-diff-deltae-2000](https://user-images.githubusercontent.com/68396/216800586-db49a2fc-a945-4a60-bd94-c7e94bdf5c34.png) |

*Note: These example images have Dithering set to "None".*

| Color Difference Algorithm     | Color Space | Speed    | Accuracy | Description |
| ------------------------------ | ----------- | -------- | -------- | ----------- |
| **[CompuPhase][compuphase]**   | sRGB        | Fastest  | Good     | A "low-cost approximation" algorithm that produces reasonable results. Should be good enough for most images. |
| **[Euclidean][euclidean]**     | sRGB        | Fast     | Poor     | Most likely to choose "incorrect" nearest colors due to sRGB not being perceptually uniform. |
| **[DeltaE 1976][deltae-1976]** | CIELAB      | Moderate | Good     | Equivalent to the Euclidean algorithm, but in the CIELAB color space. |
| **[CMC 1984][cmc-1984]**       | CIELAB      | Slow     | Depends  | A unique algorithm made by the Color Measurement Committee of the Society of Dyes and Colourists. Intended for use with textiles. |
| **[DeltaE 2000][deltae-2000]** | CIELAB      | Slowest  | Best     | The most complicated but most accurate DeltaE algorithm. |

## **Dithering**

Dithering adds a form of noise that helps eliminate color banding and makes images appear smoother overall.

| None | [Floyd-Steinberg][floyd-steinberg] | 
| ---- | ---------------------------------- | 
| ![color-diff-compuphase](https://user-images.githubusercontent.com/68396/216800572-a747466d-7bf7-4048-92d5-6ff5baa382e1.png) | ![dithering-floyd-steinberg](https://user-images.githubusercontent.com/68396/216801053-61698fa8-679f-4548-ade9-bea3d7356175.png) |

| Dithering Algorithm                    | Description |
| -------------------------------------- | ----------- |
| **None**                               | No dithering applied. Best for images with flat, solid colors. |
| **[Floyd-Steinberg][floyd-steinberg]** | One of the first and most popular image dithering algorithms. Best for photographs. |

## **Transparency Threshold**

Any image pixels that have a transparency (alpha) value less than this threshold will appear as fully transparent in the map file.

# Step 3: Create Map File

## **Automatic Download**

If enabled, the map .dat files or .zip file will be automatically downloaded after processing is complete.

| Automatic Download | Description |
| ------------------ | ----------- |
| **Off**            | No automatic download. |
| **.dat files**     | Download the map .dat files automatically. For multiple files, you may be prompted by your browser to allow the download. |
| **.zip file**      | Download the .zip file automatically. |

# Credits

## [1]: 
Image by ThePuzzlemaker at https://minecraft.fandom.com/wiki/Map_item_format?file=Map_colors.png, available under the [Creative Commons BY-NC-SA 3.0 License][cc-by-nc-sa-3].

## [2]:
"Bear Crossing Road Sign" by Arthur Chapman at https://www.flickr.com/photos/32005048@N06/5068004280, available under the [Creative Commons BY-NC-SA 2.0 License][cc-by-nc-sa-2].

## [3]:
"Big Blue Sky" by Cindy Cornett Siegle at https://www.flickr.com/photos/57038667@N00/409162476, available under the [Creative Commons BY-NC-SA 2.0 License][cc-by-nc-sa-2].

[cc-by-nc-sa-2]: https://creativecommons.org/licenses/by-nc-sa/2.0/
[cc-by-nc-sa-3]: https://creativecommons.org/licenses/by-nc-sa/3.0/
[cielab]: https://en.wikipedia.org/wiki/CIELAB_color_space
[cmc-1984]: https://en.wikipedia.org/wiki/Color_difference#CMC_l:c_(1984)
[compuphase]: https://www.compuphase.com/cmetric.htm
[deltae-1976]: https://en.wikipedia.org/wiki/Color_difference#CIE76
[deltae-2000]: https://en.wikipedia.org/wiki/Color_difference#CIEDE2000
[deltae-tutorial]: http://zschuessler.github.io/DeltaE/learn
[euclidean]: https://en.wikipedia.org/wiki/Color_difference#sRGB
[floyd-steinberg]: https://en.wikipedia.org/wiki/Floyd%E2%80%93Steinberg_dithering
[map-file-format]: https://minecraft.fandom.com/wiki/Map_item_format
[perceptually-uniform]: https://programmingdesignsystems.com/color/perceptually-uniform-color-spaces