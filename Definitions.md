## Figure
One grouping of images, graphs, and illustrations that are grouped together and share one block of caption text.
<div><img src="uploads/3f7a4f78c49b22c7579eed90480da1ec/image.png" align="middle" /></div>

## Subfigure
Any images, graphs, or illustrations contained within a [figure](#figure).
<div><img src="uploads/2a68212dfec42b981461923995e4bbe2/image.png" align="middle" /></div>

## Child Image
An Image contained within a [master](#master-image) image.
Could be a [dependent](#dependent-image) or [inset](#inset-image) image. 

## Master Image
The global image that a primary [subfigure label](#subfigure-label) is referencing.
Can include multiple [dependent](#dependent-image) or [inset](#inset-image) images.
In other words, the largest “super” image clearly associated with the neighboring subfigure label that captures all images the primary subfigure label refers to.
In a [figure](#figure) with no subfigure labels, the entire figure is a master image. 
<div><img src="uploads/2d5e25a475b3417f040d4f3ae0925a58/image.png" align="middle" /></div>

## Dependent Image
A “sub” image contained within the bounds of its [master image](#master-image) that is *not* integrated into the content of another image.
Occurs when one primary [subfigure label](#subfigure-label) refers to multiple [subfigures](#subfigure).
Always within a master image with a [classification](#classifications) of 'Parent'. 
<div><img src="uploads/eda37a0f2de801e686605597e8829a85/image.png" align="middle" /></div>

## Inset Image
A “sub” image contained within the bounds of its [master image](#master-image) that *is* integrated (inset) into
the content another image. Usually overlays another image. Its master image could have any [classification](#classifications).

<div><img src="uploads/86125178a52c3219fce1e7902b413b54/image.png" align="middle" /></div>

## Subfigure Label
A classifying name (most often a single letter or number) applying to a [master](#master-image) or [dependent](#dependent-image) image within the [figure](#figure). A primary subfigure label refers to master images, while secondary subfigure labels refer to dependent images. 

## Scale Bar Label
The length associated with the scale bar line provided (i.e. 10 nm).

## Scale Bar Line
The bar or line providing a visual indication of size in the image.

## Classifications

Each image is classified as one of the following:

- **Parent:** A [master](#master-image) that contains multiple [dependent](#dependent-image) images (i.e. the content cannot be described by a single class because the master itself contains several dependents).
- If the image in question
is a master image with an [inset](#inset-image) and no dependents, the master is not a Parent, as it can be categorized according to one of the other classes provided.

- **Microscopy:** A digital image that was obtained from a microscope (has appearance of an object and often
has a [scale bar label](#scale-bar-label) that contains a “real space” measurement unit such as mm, um, nm, Å, etc.)

- **Diffraction:** A digital image that was obtained from a microscope (has a grid-like pattern of geometrically
arranged bright dots and often contains a “reciprocal space” measurement such as 1/nm, 1/Å, etc, where the familiar unit appears in the denominator of a fraction.)

- **Graph:** A diagram showing the relation between variable quantities, typically of two variables, each measured along one of a pair of axes at right angles.

- **Illustration:** A drawing (hand-drawn or digital rendering) of some object or process. Could be a schematic outlining a process, or a visualization of an atomic structure contained in the image.

- **Photo:** An explicit photograph taken by an optical camera (can be a picture of a laboratory apparatus or of a person)

- **Unclear:** An image whose classification is unclear. 