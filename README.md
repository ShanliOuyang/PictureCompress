# PictureCompress

PictureCompress is a Java Swing course project for content-aware image resizing. The application lets users upload an image, enter a target width and height, and generate a resized image using a seam carving style algorithm instead of simple uniform scaling.

## Features

- Desktop GUI built with Java Swing.
- Welcome window and main image processing window.
- Image upload through `JFileChooser`.
- Target width and height input fields.
- Content-aware image resizing by deleting or inserting low-energy seams.
- Image preview after processing.
- Save processed images into a local `Product` folder.
- Clear the current image and clear brush markings.
- Red and green brush UI for marking image regions.

## Main Algorithm

The core image resizing logic is implemented in `src/Delete/Delete.java` and `src/Delete/Map.java` under the `hundred` package.

### Seam Carving

The project uses a seam carving approach:

1. Convert the uploaded `BufferedImage` into a 2D matrix of custom `Map` objects.
2. Store each pixel's RGB value, red channel, green channel, blue channel, and energy value.
3. Compute pixel energy from the color difference between neighboring pixels.
4. Use dynamic programming to calculate the minimum cumulative energy path.
5. Remove low-energy vertical seams when the target width is smaller.
6. Remove low-energy horizontal seams when the target height is smaller.
7. Insert seams when the target size is larger than the current image size.
8. Convert the processed pixel matrix back into a `BufferedImage` for display and saving.

### Energy Function

Each pixel receives an energy value based on color gradient differences:

- Horizontal neighbor difference
- Vertical neighbor difference
- RGB channel differences
- Large boundary value for edge pixels

Pixels with lower energy are considered less visually important, so they are preferred for removal. The algorithm uses a very large value for boundaries to avoid deleting important edge pixels too easily.

### Dynamic Programming

Two cumulative energy tables are used:

- `M_l`: used for vertical seam calculation.
- `M_r`: used for horizontal seam calculation.

For each pixel, the algorithm adds the current pixel energy to the minimum cumulative energy from valid previous neighboring pixels. This finds a low-cost path across the image.

### Seam Deletion

When reducing image size:

- `del()` controls the resize loop.
- `check_Ml()` and `check_Mr()` update cumulative energy tables.
- `Fdel_l()` finds the best vertical seam endpoint.
- `Fdel_r()` finds the best horizontal seam endpoint.
- `del_l()` and `del_r()` trace the selected seam backward.
- `change()` shifts pixels to remove the selected seam from the matrix.

### Seam Insertion

When increasing image size:

- `insertSeam()` controls seam expansion.
- `insertVerticalSeam()` duplicates a selected vertical seam.
- `insertHorizontalSeam()` duplicates a selected horizontal seam.
- `usedSeams` helps avoid repeatedly inserting seams in the same nearby area.

### Region Marking Hooks

The UI supports red and green brush markings. The algorithm class also provides:

- `toMax(Set<Point>)`: raises selected pixel energy.
- `toMin(Set<Point>)`: lowers selected pixel energy.

These methods can be used to protect or prioritize marked regions during seam carving. In the current GUI flow, the brush points are collected and displayed, while the main resize button directly runs the resize algorithm on the uploaded image.

## Project Structure

```text
PictureCompress/
├── README.md
├── PROJECT.iml
├── RelatedPicture/
│   ├── DealBack.jpg
│   ├── NumberBack.png
│   └── NumberButton.png
├── src/
│   ├── Main.java
│   ├── Test.java
│   ├── Delete/
│   │   ├── Delete.java
│   │   └── Map.java
│   └── UI/
│       ├── DealFrame.java
│       ├── LoginFrame.java
│       ├── NumberFrame.java
│       ├── PicturePaint.java
│       └── SizeChangeListener.java
└── out/
    └── compiled class files
```

## Code Overview

| File | Responsibility |
| --- | --- |
| `src/Main.java` | Program entry point. Opens the welcome window. |
| `src/UI/LoginFrame.java` | Welcome screen with enter and exit buttons. |
| `src/UI/DealFrame.java` | Main GUI for uploading, resizing, saving, clearing, and marking images. |
| `src/UI/PicturePaint.java` | Converts the processed pixel matrix back into a `BufferedImage`. |
| `src/UI/NumberFrame.java` | Separate target-size input window. |
| `src/UI/SizeChangeListener.java` | Listener interface for size changes. |
| `src/Delete/Delete.java` | Main seam carving algorithm: energy calculation, dynamic programming, seam deletion, and seam insertion. |
| `src/Delete/Map.java` | Pixel data model containing RGB channels and energy value. |
| `src/Test.java` | Simple test/debug entry file. |

## Technologies Used

- Java
- Java Swing
- AWT
- `BufferedImage`
- `ImageIO`
- `JFileChooser`
- Dynamic programming
- Seam carving / content-aware image resizing

## How to Run

This project is designed as a Java desktop application.

1. Open the project in a Java IDE such as IntelliJ IDEA.
2. Make sure a JDK is installed and configured.
3. Run `src/Main.java`.
4. Click the enter button on the welcome screen.
5. Upload an image, enter a target width and height, and click the resize button.

The UI image resources are stored in `RelatedPicture/`. If the background images or button images do not appear, check the resource paths in the UI classes and make sure the working directory matches the project setup.

## Output

Processed images are saved into a local `Product` folder created under the current working directory.

## Notes

- The implementation uses fixed-size 2D arrays with a maximum size of `1005 x 1005`.
- The algorithm is intended for learning and course demonstration purposes.
- The current code focuses on demonstrating the seam carving workflow rather than packaging the project as a production-ready image editor.
