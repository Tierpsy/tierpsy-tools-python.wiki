This module contains functions that help in the compilation of metadata from experiments performed in the multi-camera rig (hydra).

# Contents
## README
This module contains its own readme file with the rescriptions of the digital experimental records that are expected as input in the functions to compile metadata. The readme markup file is accompanied by a flowchart that demonstrates the order in which the functions should be used to compile all the required records and create a single metadata file.

## compile_metadata
This module contains all the functions needed to compile the records described in the the README and in the companion flowchart to create a single metadata file that can be readily linked to videos and tierpsy feature data. 

This is the list of functions available to the user:

* populate_96WPs
* get_day_metadata
* concatenate_days_metadata
* get_source_metadata
* merge_basic_and_source_meta
* merge_robot_metadata
* merge_robot_wormsorter

legacy:
* day_metadata_check
* number_wells_per_plate

## copy_rawvideos_yamls
[...]

## masked_videos_checks
[...]

## match_bluelight_videos
[...]

## match_wells_annotations
[...]

## platechecker
[...]

## read_imgstore_extradata
[...]