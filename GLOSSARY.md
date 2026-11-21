# License Plate Blurring

Hides vehicle license plates in street images and videos, so the footage stays useful while no plate can be read.

## Language

**Plate**:
A vehicle license plate marked in the labels, readable or not.
_Avoid_: Number plate, bbox, object

**Found plate**:
A plate that overlaps one detection by at least half (IoU ≥ 0.5). Each detection can count for only one plate.
_Avoid_: Hit, true positive (in prose)

**Missed plate**:
A plate that no detection overlaps enough, so it stays unblurred. This is the privacy leak the project exists to prevent.
_Avoid_: False negative (in prose), leak (alone)

**False blur**:
A detection that matches no plate, so something that isn't a plate gets blurred. It costs a little visual detail and no privacy.
_Avoid_: False positive (in prose)

**Plate size bucket**:
A plate's width as a share of the image width: tiny (under 5%), small (5–15%), medium (15–30%), large (30% or more).
_Avoid_: Small object, pixel size

**Recall target**:
At least 95% of non-tiny plates are found, with no more than 1 in 5 blurs being false blurs. Tiny plates are reported separately.
_Avoid_: Accuracy

**Carry-forward window**:
In a video, the previous frames whose plate positions are still blurred in the current frame, so a plate missed for a frame or two doesn't flash into view.
_Avoid_: Tracking, smoothing
