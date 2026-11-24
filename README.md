# Bobyard Take-Home: Click-to-Zone

## Congratulations!

You are here because we think you could be a good fit to join our team at Bobyard. As a computer vision engineer, you will work on model design, development, data operations and training. These models are central to our product, and you will work closely with our frontend and backend engineers to make them as intuitive as possible for the end user.

## About this challenge

This exercise represents some of the work you may do at Bobyard. There is no single right answer. We've left it intentionally open-ended to understand how you think.

Please don't spend more than 1-2 hours on this. If time runs out before everything is done, no worries! Just write up a quick explanation of where you would have taken things from where you left off. We know this task would take longer than 2 hours, so cut whatever corners you need to and tell us what you cut.

Alternatively, if you have a GitHub repo or other work that you think clearly demonstrates the same skills, feel free to send that to us instead.

## Getting started

Landscape drawings are made up of zones: lawn, planting beds, paving, mulch and so on. We want a model where a user clicks a point on a drawing and gets back the zone at that point, a bit like SAM2 for drawings. It should work on drawings it has never seen.

![example](example.jpg)

## Data

`dataset/` contains 10 drawings split 8/1/1 into `train/`, `valid/` and `test/`. Each folder has a COCO file, `_annotations.coco.json`, in which every annotation is one zone instance. Each annotation has an extra field, `pattern_id`: zones on the same drawing with the same `pattern_id` share the same pattern or material. Not every region on a drawing is labelled.

## Submission

Send the solution as a zip, or as a repo link, with a README that explains how to use your project. Be ready to discuss your results and choices.
