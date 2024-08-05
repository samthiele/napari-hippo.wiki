We're working on it! Hopefully these won't take tooooo long.

# Tutorial 1: Something cool

This is a short description of what is covered in this tutorial.

<details>
The tutorial contents will go here!
</details>


# Tutorial 2: Viewing point spectra and caterpillar plots.

This is a short description of what is covered in this tutorial.

<details>
The tutorial contents will go here!
</details>
<br> 

1. Drag and drop the files with the extension ".hdr" in the Napari interface.
<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 28 51" src="https://github.com/user-attachments/assets/72593e57-d227-4746-911b-c48e946acd21">
<br> 

<br> 

2. On the left side of the screen, above the just added layers, select the points option to create the points layer:
<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 28 55" src="https://github.com/user-attachments/assets/30ccb1c1-ec6b-48b3-961c-6885a6ce894f">
<br> 

<br> 

3.  Add points by selecting "+" on the upper left side of the screen:
<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 29 31" src="https://github.com/user-attachments/assets/8f90b2cd-3b3c-4976-aaca-cc239f20fa62">
<br> 

<br> 

4.  Go to “Plugins” > “Hippo” > “Caterpillar”:
<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 30 13" src="https://github.com/user-attachments/assets/8e810eed-24a6-4abe-a98c-40ef5c2c691d">
<br> 

<br> 

5. On the upper left side corner of the screen, in "Spectral Caterpillar", select the range/ plot you would like to visualise:
<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 30 22" src="https://github.com/user-attachments/assets/b1321cb7-97fb-4b4f-8474-d47e6c2b2120">
<br> 

<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 30 42" src="https://github.com/user-attachments/assets/e1fda091-b673-4523-a886-634c1d14ab35">
<br> 

<br> 

6. Keep adding other plots and adjust their hight and width by dragging the 3 small dots on the side and top of each plot:
<br> 

<img width="1440" alt="Screenshot 2024-08-05 at 13 31 24" src="https://github.com/user-attachments/assets/35178046-b6be-4375-b491-49d6ad58a825">
<br> 

<br>

# Tutorial 3: Something even more cool

This is a short description of what is covered in this tutorial.

The focus should be on ensuring no background is included in the mask rather than covering all of each piece of the image dataset.

<details>
The tutorial contents will go here!
</details>

# Tutorial 4: Quick'n'dirty masking

Masking or labelling N-D hyperspectral imagery can be done with _hippo_. Generally, you should use it to generate conservative masks (i.e., it is good to miss the edges of the image, but background pixels should certainly not be included in the mask).

The focus should be on ensuring no background is included in the mask rather than covering all of each piece of the image dataset.

<details>
<br> 

1. Go to “Plugins” > “Hippo” > “Input / Output”:
<br> 

<img width="988" alt="Screenshot 2024-02-15 at 17 38 57" src="https://github.com/samthiele/napari-hippo/assets/160154727/c3b4a42a-3ccd-409c-98de-bbf4d8ad0e23">
<br> 

<br> 

2. On the right side of the screen, in “Choose directory”, select the folder where your .png files are located. To ensure that all .png files in the folder are uploaded, use “**/*.png” as the filter. Make sure that the options “rbg only” and “stack” are the only ones selected. To upload the files, click “Search”:
<br> 

<img width="1026" alt="Screenshot 2024-02-15 at 18 06 39" src="https://github.com/samthiele/napari-hippo/assets/160154727/2d8bd495-ebb9-47b5-ab68-4c564fbac505">
<br> 

<br> 

<img width="1029" alt="Screenshot 2024-02-15 at 18 07 03" src="https://github.com/samthiele/napari-hippo/assets/160154727/71786655-4fdf-4a16-947d-25c2fe81b4cc">
<br> 

<br> 

3. To upload all masks, use “filename” as mode and click “Load Masks”:To upload all masks, use “filename” as mode and click “Load Masks”:
<br> 

<img width="1030" alt="Screenshot 2024-02-15 at 18 07 13" src="https://github.com/samthiele/napari-hippo/assets/160154727/97feaac2-4179-49f7-ab4c-28f4f59cf988">
<br> 

<br> 

4. To exclude a portion of a mask, select the “Exclude” layer on the left side of the screen, use the polygon tool to draw a polygon wide enough to cover the area to delete, and select “Update” on the right side of the screen:
<br> 

<img width="1037" alt="Screenshot 2024-02-15 at 18 07 26" src="https://github.com/samthiele/napari-hippo/assets/160154727/6e551f61-4d56-4271-a277-0463c2943447">
<br> 

<br> 

<img width="1032" alt="Screenshot 2024-02-15 at 18 07 37" src="https://github.com/samthiele/napari-hippo/assets/160154727/0e25ca1c-acd4-4113-99ce-71fd22cada83">
<br> 

<br> 

5. To include a portion of a mask, select the “Include” layer on the left side of the screen, use the polygon tool to draw a polygon wide enough to cover the desired area, and select “Update” on the right side of the screen:
<br> 

<img width="1027" alt="Screenshot 2024-02-15 at 18 07 52" src="https://github.com/samthiele/napari-hippo/assets/160154727/7af726eb-36d6-48ce-936f-4b038680f326">
<br> 

<br> 

<img width="1031" alt="Screenshot 2024-02-15 at 18 08 03" src="https://github.com/samthiele/napari-hippo/assets/160154727/a7256a0b-46aa-4b42-b43e-f4ce0802c5aa">
<br> 

<br> 

To save the masks, select “Save Masks” on the left side of the screen. This should update the envi files in the folder that was loaded.
<br> 

<img width="754" alt="Screenshot 2024-02-15 at 17 44 56" src="https://github.com/samthiele/napari-hippo/assets/160154727/65c0d256-2397-4658-86bd-0a8822d76894">
<br> 

<br> 

* Due to a bug, napari shuts down occasionally. Make sure to save the masked files along the way.
<br> 

<br> 

Important commands:
<br> 

<img width="502" alt="Screenshot 2024-02-15 at 18 16 40" src="https://github.com/samthiele/napari-hippo/assets/160154727/246d33f5-442c-43de-bfad-c56e6c5d1f2f">
<br> 

<br> 

1. Delete polygon,
2. Select and move polygon,
3. Select polygon and edit its points placement,
4. Create circular shape(e.g.,for small round masks),
5. Create rectangular masks,
6. Create polygon,
7. Draw polygon.
<br> 

To Zoom In and Out, use the mouse wheel. By holding the space bar on your keyboard while selecting and holding a point in the image, you can move the image while in zoom-in mode.

</details>

# Tutorial 5: This is a bit less cool

This is a short description of what is covered in this tutorial.

<details>
The tutorial contents will go here!
</details>
