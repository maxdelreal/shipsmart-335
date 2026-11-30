# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: ShipSmart 
- Student A (Parts 1, 2, 3, 7): Max del real
- Student B (Parts 4, 5, 6): Hassan Alrubai
- Why we chose this project (2-3 sentences): We chose ShipSmart because package delivery is something we see in everyday life. We wanted to see how the algorithms we learned throughout the semester could be used to select packages, find efficient delivery routes, and reduce travel time.

## 2. Links
- Live app (Streamlit Community Cloud): https://shipsmart-335.streamlit.app
- GitHub repository: https://github.com/maxdelreal/shipsmart-335

## 3. Self-check result
Paste a screenshot of `python check_project.py` (the summary lines).

## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) | One pass over the records, and each dictionary lookup and insert takes O(1) on average. |
| 2 | merge_sort | O(n log n) | The list is halved about log n times, and each level of merging does O(n) work. |
| 2 | lower_bound | O(log n) | Each step cuts the search range in half. |
| 3 | MinHeap.push / pop | O(log n) each | An entry moves up or down at most the height of the heap, which is log n. |
| 4 | greedy_select | O(n log n) | The merge sort by value-per-weight dominates, and the pass that picks items is O(n). |
| 5 | dp_select | O(n · C) | The table has n+1 rows and C+1 columns (C = capacity), and each cell takes O(1) work. |
| 6 | bfs_reachable | O(V + E) | Each vertex is queued once and each edge is looked at a constant number of times. |
| 6 | dijkstra | O((V + E) log V) | Each edge relaxation can push onto the heap, and every heap operation costs O(log V). |
| 6 | mst_kruskal | O(E log E) | Sorting the edges with merge sort dominates, and union-find with path compression is nearly constant per edge. |
| 7 | kmp_search | O(n + m) | The failure table takes O(m), and the text is scanned once without moving backwards. |
| 8 | tour_brute_force | O(k!) | It tries every ordering of the k stops and computes each tour cost. |
| 8 | tour_heuristic | O(k³) per pass | Nearest neighbor is O(k²), and 2-opt tries O(k²) reversals, recomputing the tour cost in O(k) each time. |


## 5. Doubling test (Speed report tab)

**merge_sort**

| n | seconds | ratio vs previous |
|---|---|---|
| 4,000 | 0.0052 | |
| 8,000 | 0.0113 | 2.18 |
| 16,000 | 0.0242 | 2.15 |
| 32,000 | 0.0536 | 2.21 |
| 64,000 | 0.1161 | 2.17 |

- What ratio do you see when n doubles? About 2.2 each time.
- Does it match your Big-O? Yes. merge_sort is O(n log n), so doubling n should give a ratio a little above 2, because of the extra log n factor. It is not close to 4, so it is not O(n²).

**kmp_search**

| n (text length) | seconds | ratio vs previous |
|---|---|---|
| 100,000 | 0.0075 | |
| 200,000 | 0.0154 | 2.04 |
| 400,000 | 0.0308 | 2.00 |
| 800,000 | 0.0615 | 2.00 |
| 1,600,000 | 0.1234 | 2.01 |

- What ratio do you see when n doubles? About 2.0 each time.
- Does it match your Big-O? Yes. kmp_search is O(n + m), and the pattern is only 5 characters, so the text length dominates and the time grows linearly. Doubling n doubles the time.

## 6. Greedy vs dynamic programming

Setting: the van load tab with the default settings, which use the 15 highest-priority orders and a van capacity of 48 kg.

- Greedy: total delivery value = 238, weight used = 42 kg. It took SS-618012, SS-921057, SS-648395, SS-570299, SS-474604 and SS-379187.
- DP: total delivery value = 273, weight used = 48 kg. It took SS-458902, SS-618012, SS-648395, SS-921057 and SS-570299.
- DP did better by 35.

Why greedy's choice was worse: greedy ranks the orders by value per kg and takes each one that still fits, and it never goes back to change a choice. SS-458902 is a big order (26 kg, value 89), but its value per kg is lower than the small orders, so greedy ranked it behind them. By the time greedy got to it, the van no longer had 26 kg of room, so it was skipped. Greedy filled the rest of the van with SS-474604 (14 kg, value 49) and SS-379187 (6 kg, value 5) and still left 6 kg empty. DP tries both taking and skipping every order, so it found that dropping those two to make room for SS-458902 gives a higher total, and it used the full 48 kg.

## 7. The NP-hard part

- Up to how many stops does brute force finish in under 5 seconds on your laptop? About 10 stops. In our test, 9 stops took about 0.46 seconds and 10 stops took about 4.1 seconds. Each extra stop multiplies the time by roughly the number of stops, so 11 stops would take around 45 seconds.

- In one example, how far was the heuristic from the exact answer? We tested 300 random sets of 6 to 8 zones, and the heuristic missed the best tour in 20 of them. In one example with 8 stops (N13, N14, N07, N12, N17, N10, N08, N03), brute force found 124 minutes and the heuristic found 136 minutes, so the heuristic was 12 minutes (about 10%) longer. On the 7-stop tour that the app uses by default, both gave 90 minutes.

- Why can't we use brute force for 50 stops? Brute force has to try every possible order of the stops, which is 50! (about 3 x 10^64) tours. Every extra stop multiplies the work by the number of stops, so even a computer that checked a billion tours per second would never finish in a useful amount of time. That is why we use nearest neighbor with 2-opt, which runs almost instantly but is not guaranteed to find the best tour.

## 8. Limitations

1. The data is simulated and small. It has only 18 locations, 33 orders and 12 delivery notes, and the drive times between locations are fixed numbers. Real delivery data would be much larger, and travel times would change with traffic and the time of day.

2. The app plans only one van and one trip. It does not split orders across several vans, and it does not check delivery deadlines when it picks the van load or the route. The deadline is only used to decide which orders come first in the priority queue. The route heuristic is also not guaranteed to find the shortest tour.

## 9. Contributions
Each student writes 2-3 sentences on what they built and tested.

**Hassan Alrubai (Parts 4, 5, 6):** I wrote greedy_select, which sorts orders by value per kg using our merge sort and takes each one that still fits. I wrote dp_select, the 0/1 knapsack table that finds the best total value and walks back to find which orders were chosen. I also wrote the graph functions: bfs_reachable (with a blocked road), Dijkstra using our own MinHeap, and Kruskal's MST with union-find. I tested them with the self-check and compared greedy to DP in the app, where DP beat greedy 273 to 238 on the default 48 kg van.

**Max Del Real (Parts 1,2,3,7,8):** I wrote build_index which uses a dictionary to look up orders by ID and flag duplicates, merge_sort and lower_bound for sorting and binary searches, the MinHeap class with an insertion counter for tie-breaking. I wrote kmp_search with a failure table for finding keywords in delivery notes. I also wrote both the brute force and heuristic functions for part 8 and tested every prior function mentioned with check_project.py. 
