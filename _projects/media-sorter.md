---
title: "Media Sorter"
excerpt: "Face detection and clustering pipeline that automatically organizes photo and video libraries by the people in them."
header:
  teaser: /assets/images/folder.png
---

Media Sorter is a Python web application that automatically organizes
photo and video libraries by detecting and grouping faces - so instead of
manually sorting through thousands of files, you end up with folders grouped
by person, without ever needing to label a single image.

#### Face Detection and Embedding

Face detection runs through **DeepFace** with a RetinaFace detector, which
handles varying angles, lighting, and partial occlusions better than simpler
landmark-based detectors. Each detected face is converted to an ArcFace
embedding - a 512-dimensional vector where cosine distance approximates
identity similarity - which is what the clustering stage operates on.

#### Clustering Without Labels

The core problem is grouping embeddings into identities without any labeled
data to train on. The pipeline uses a two-stage approach:

1. **DBSCAN** for an initial pass, density-based clustering naturally handles
noise (faces that don't belong to any person, e.g. background figures in a
crowd) without requiring a fixed number of clusters upfront.
2. **Agglomerative clustering** with a centroid-merge pass to recover
singleton clusters, faces DBSCAN marked as noise but that are actually close
enough to an existing identity to be rescued and merged in.

This two-stage approach handles the messiness of personal photo
libraries: the same person photographed across years, in different lighting,
at different ages.

#### Flask API and Search

The backend exposes a Flask API with a face search endpoint: given a query
image, it computes its embedding and returns the closest matching identity
from the clustered library. A standalone HTML/JS frontend lets you sort,
browse clusters, and run searches without needing to interact with the API
directly (To be updated).

---

*Source available on [GitHub](https://github.com/Kaybo-hub/media_sorter).*