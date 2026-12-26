---
title: Buffers and Images
description: A brief explanation of data buffers in the context of image processing
authors:
  - Kilip1000
---

## Introduction to Buffers

To understand the concept of a **rendering pipeline**, it is important to get a basic grasp of the concept of **data buffers** and the **frame buffer** first.

The rather is a term used to refer to a region of **memory**^1 used to store data for a short period of time, while the latter refers to a buffer^2 specialized to store image data that semantically represents the screen's contents.

This is accomplished in the form of bit-map data, which may be conceptualized as a two-dimensional grid of numbers representing the color each pixel holds.
Drawing to the frame buffer usually^3 represents the last step in the process that is computer graphics.


:::danger EDITOR COMMENT:
1: yeah explain it can also be cpu stuff
2: also say those are synonyms
3: unsure, maybe there is some demoscene stuff; also explain it ofc repeats
:::
