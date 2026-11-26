# Reflection

Name: Natthakit Jirayuthanyawat

Answer each question in 2–3 sentences.

**1. In Task 1, what did the shuffle do with the pairs your mapper produced? Why can the reducer only run once all mappers have finished?**

> The shuffle collected the 33,665 `(path, 1)` pairs from all partitions and grouped them by key, so each of the 719 image paths ended up with one list of all its 1s (for example, `/images/NASA-logosmall.gif` got 3,350 of them). The reducer can only run once every mapper has finished, because any partition might still emit another pair for that path; a reducer that started early would return a total that is too low.

**2. In Task 3, why did the original job give different answers with 1 and 4 workers? Why does moving the de-duplication into the reducer fix it, whatever the number of workers or partitions?**

> The mapper kept a global `already_sent` set, so its output depended on what that process had seen before, not just on the current line. With 1 worker, one set was shared across all partitions, so a page seen in hour 0 was never sent again for later hours (hour 1 got 48 instead of 129); with 4 workers, each process had its own set, so it skipped a different set of pairs and gave different counts again. In the fix the mapper is stateless and yields every `(hour, page)`; the reducer receives all pages for one hour after the shuffle and counts `len(set(values))`, so the answer no longer depends on how the lines were split or how many times the job runs.

**3. The photo service from the lecture releases a new object-detection model and must re-tag 4 trillion stored photos. Which part of that job is the map step, is there a reduce step, and why would you run the computation on the machines that store the photos?**

> The map step runs the new model on one photo and outputs `(photo_id, tags)`; each photo is independent, so it can run in parallel everywhere and be re-run safely if a machine fails. There is no real reduce step, because every photo gets its own result and nothing has to be combined (a reduce would only be needed for summaries, such as counting photos per tag). Moving 4 trillion photos over the network would be far slower and more expensive than shipping the small model to the machines that already store them, so the computation goes to the data.
