# ceamTaskPhase-weekFive
    This is for Ceam Task Phase - Week 5 assignments.

<br><br>

## The 1st Mega Workflow (Initial Idea)

    - Fine tuned a YOLOv8n model with KITTI dataset.

    - 30 epochs took 1 hour and 30 mins. IMPRESSIVE TIME.

    - (Felt like Elon Musk after the training ended).

    - Implemented the FPS counter.

    - Felt something incomplete so moved onto doing some cool shit (as per my knowledge).

<br>

<br>

<img src="val_batch0_pred.jpg" width=50% height=50%>

<br>

[Elon Musk - 1st Mega Workflow](https://drive.google.com/file/d/1qXC5PAdeh1V7BFD_xocICG6Zh0IjwVCr/view?usp=drive_link)

<br>


## The 2nd Mega Workflow

    - Implemented a real time detection rather than just using it over a video and then processing it.

    - Connected my phones camera to my laptop locally using IPv4 address.

    - (Felt like Elon Musk again).

    - Then ran it and it worked. I have attached the proof too.

<br>

[Elon Musk - 2nd Mega Workflow](https://drive.google.com/file/d/1mBWu6rkZKBTsrX-BZgbc_Qnmy0TxuPRt/view?usp=drive_link)

<br>



## Under The Hood Explanation Of Things

    - Bounding Box Regression - YOLOv8 predicts how far each edge of the box (left, top, right, bottom) is from a point on a grid. 
        During training, a loss function penalises inaccurate boxes, so the predictions get tighter over time.

    - IoU (Intersection over Union) - Measures how much two boxes overlap (shared area ÷ total combined area). 
        It ranges from 0 (no overlap) to 1 (perfect match), and is used to evaluate predictions.

    - NMS (Non-Maximum Suppression) - Removes duplicate detections. 
        It keeps the most confident box, drops others of the same class that overlap it beyond an IoU threshold, and repeats for the remaining boxes.