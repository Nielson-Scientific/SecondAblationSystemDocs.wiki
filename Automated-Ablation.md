# Principles
The Automated Ablation is the most versatile of all experiments, capable of taking any DXF file from KLayout and automatically ablating it using a combination of the galvo and stage movements. The experiment will automatically divide the complete pattern and divide it into fields of view, which will be ablated by the galvo. The desired FOV width can be specified by the user, and a sliced version of the file can be previewed before ablation. Despite the extreme versatility, Automated Ablation comes with a number of downsides:
- **Time**: Automated Ablation experiments usually take longer than the equivalent Metal Mesh or G-Code experiments, due to additional processing requirements
- **Space**: Large DXF files can easily be in the gigabytes when dealing with 45mm apertures that have feature sizes of 10 microns or less. DXF files store a list of polygons in plaintext form, with one vertex per line. In large complex patterns, the space required can often impose limits on the patterns being ablated.
Despite these limitations, Automated Ablation remains the best way to ablate something novel of arbitrary patterning and size. The usage will be described below.
# Interface
- **FOV width**: As described above, the Automated Ablation experiment works by splitting a DXF file into a series of tiles, which can each be drawn by the galvo. This vastly increases speed and accuracy compared to a stage-only approach. FOV width refers to both the width and height of each of those tiles. Units are in microns.
- **Kerf**: The laser kerf (in microns). As described elsewhere, the kerf is the diameter of the laser beam at the focal plane capable of ablating. This must be determined experimentally based on the optical setup, laser, and desired power.
- **Orientation**: DXF files describe polygons, but do not describe how to fill them in. In KLayout, every polygon is considered entirely filled unless otherwise specified. This parameter determines the method of infill for polygons ablated. The experiment will first draw the outline of the polygon, and then fill the solid parts depending on the orientation parameter. The options are as follows:
     - *h*: fills solid polygons with horizontal lines
     - *v*: fills solid polygons with vertical lines
     - *both*: fills solid polygons with a grid of both vertical and horizontal lines.      
In particular, horizontal infill should be sufficient for most applications. If having an electrically insulated product is important, both should be used instead. This will ensure that any remaining material is cut up into squares that are completely isolated. 

- **Visualize**: This will show a preview of the DXF file to be ablated, allowing the user to ensure that the tiling has happened in a way that did not interfere with the desired pattern. If "Show Lines" is checked, the infill lines will also be shown. *Note: In larger DXF files, visualizing with lines can take a considerable amount of time*.
- **Select File**: Allows a user to select a DXF file.


