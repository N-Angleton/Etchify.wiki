
![The_Great_Wave_off_Kanagawa](https://user-images.githubusercontent.com/98524285/183159149-35dfacca-8fb5-4318-abac-76972d490e17.png)


For the etching, users are directed to upload an image, select a color, and select one of four styles: **Shade**, **Outline**, **Shade & Outline**, and **Silhouette**. Of additional note, among the advanced settings, users can decide the shading and outline colors separately and can opt for **Refine Outline**.

<p align="center">
  <img width="900" alt="settings" src="https://user-images.githubusercontent.com/98524285/183158102-08a48b1d-92b8-4561-8237-3f099f901775.png">
</p>

As an example image to be processed, we will use *The Great Wave off Kanagawa* by Hokusai.[^1] The woodblock print's contrast in brightness and solid colors are well-suited for the software, though great results can be achieved with a wide variety of images.

<p align="center">
  <img width="450" alt="The_Great_Wave_off_Kanagawa" src="https://user-images.githubusercontent.com/98524285/183158975-35799ec6-c6ab-4c2d-8f9a-407ef25961cc.png">
</p>

- **Shade** will analyze the original image as a grid of *n* by *n* cells, and will match the perceived luminance of each cell with an appropriate amount of shading. Each pixel is either shaded or not, meaning there are no intermediate tones. Given this, the luminance of a cell is purely a produce of what percentage of its pixels are shaded. The perceived luminance of each pixel in the cell is calculated from its *RGB* values and summed to determine the cell's overall luminance. This calculation is performed using an industry standard formula:<p align="center">Luminance = .299(R) + .587(G) + .114(B)[^2]</p>The size of *n* is referred to as the **Dimension of the Cell** and can be adjusted as an advanced setting. Increasing the **Dimension of the Cell** has a twofold impact: it simultaneously increases the pixellation of the resulting image, while also increasing the number of tones.

<p align="center">
  <img width="450" alt="shade" src="https://user-images.githubusercontent.com/98524285/183158104-77569d89-8507-426c-9e92-72120216bb01.png">
</p>

- **Outline** employs line recognition to trace the original image. A candidate pixel is designated as a line if it differs enough from its neighbors. This calculation is performed with a five by five kernel centered on the candidate pixel. The neighboring pixels each "vote" on if the candidate pixel is a line. With each neighboring pixel, their vote depends on if their color difference exceeds the **Color Difference Threshold**, an advanced setting, and is weighted according to the inverse square of their distance from the candidate pixel. If the overall vote exceeds the **Minimum Percent of Neighbors**, an additional advanced setting, the candidate pixel is considered part of the outline.

<p align="center">
  <img width="450" alt="outline" src="https://user-images.githubusercontent.com/98524285/183158099-32b3420e-1393-402f-affc-b2b41d71c560.png">
</p>

- **Refine Outline** is an advanced option that allows the user to reduce the "noise" produced by the **Outline** algorithm. It achieves this by removing any line pixels that are not part of a sufficiently large contiguous line complex. This threshold can be adjusted as the **Minimum Contiguous Line Size**. Currently this features employs a 2d array of line pixels, which while functional, has poor time and space complexity, and is in need of refactoring with a linked list.

<p align="center">
  <img width="450" alt="outline-refined" src="https://user-images.githubusercontent.com/98524285/183158101-d2e11f56-1ce2-47c3-aba4-4cf243e82545.png">
</p>

- **Shade & Outline** merely employs both the **Shading** and the **Outline** algorithms at once, with the outline resting atop the shading.

<p align="center">
  <img width="450" alt="shade-outline" src="https://user-images.githubusercontent.com/98524285/183158105-561ac5e7-c013-46d4-9124-6207c38ea580.png">
</p>

- **Silhouette** is actually a particular application of the **Shading** algorithm, produced by setting the **Dimension of the Cell** to one. The result is that each pixel is considered its own cell, which means that there is essentially no pixellation, but each pixel can only be one of two tones: the background color or the shading color.

<p align="center">
  <img width="450" alt="silhouette" src="https://user-images.githubusercontent.com/98524285/183158108-260d9c93-eac3-4f42-904d-afc16c3103b1.png">
</p>