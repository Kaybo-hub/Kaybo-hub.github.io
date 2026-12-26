---
title: "Media Sorter"
excerpt: "Local-first photo and video organizer that sorts libraries by the people in them and finds any moment from a plain-language description."
header:
  teaser: /assets/images/folder.png
gallery:
  - url: /assets/images/mediasorter-imgsearch.png
    image_path: /assets/images/mediasorter-imgsearch.png
    alt: "Image search results and others"
    title: "Search by reference face"
  - url: /assets/images/mediasorter-vidsearch.png
    image_path: /assets/images/mediasorter-vidsearch.png
    alt: "Video search results with clip times"
    title: "Search by description"
---
 
Media Sorter is a Python web application that organizes and searches photo and
video libraries on your own machine. It groups media by the people in it without
a single label, and it finds photos and video moments from a plain-language
description, so a library of thousands of files stops being something you scroll
through.
 
#### What It Does
 
- **Sorts by person:** groups every photo and video into per-person folders, with no labels or training data.
- **Finds a person:** give it one reference photo and it collects the media that person appears in.
- **Searches by description:** type what you are looking for and get matching photos and video clips, each with a start and end time.
 
#### Backend Highlights
 
- **Unsupervised face grouping:** faces are detected and turned into embeddings, then clustered into identities. A refinement pass splits wrongly merged people and recovers stray faces, and anything uncertain is kept separate instead of being forced into a group.
- **Natural-language search:** a vision-language model scores photos and video frames against a text query. Video results are whole clips, from where the subject appears to where it leaves, rather than isolated frames.
- **Background job system:** long-running work runs asynchronously with live progress, a cancel option, and a safeguard that allows one job at a time.
- **Caching:** expensive analysis is done once and reused, so repeat searches over the same library are fast.
- **Media serving:** the API serves video with seek support and generates thumbnails on demand, then caches them, so large result sets stay light on the browser.
- **Local-first:** everything runs on the user's machine and nothing is uploaded.
 
#### Frontend
 
- A React single-page app for sorting, browsing results, and searching, built from small reusable components and talking to the Flask API.
 
{% include gallery caption="Media Sorter screenshots." %}

#### Tech Stack
 
Python, Flask, PyTorch, Hugging Face Transformers, DeepFace, OpenCV, scikit-learn, React, Vite
 
---
 

*Source available on [GitHub](https://github.com/Kaybo-hub/media_sorter).*