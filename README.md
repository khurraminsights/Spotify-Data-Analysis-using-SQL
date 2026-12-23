# Spotify Track Analytics | SQL portfolio walkthrough

**Independent SQL learning project · Track performance · Artist and album segmentation · Window functions**

![Spotify project illustration](https://github.com/user-attachments/assets/eaf081e0-62bd-4ba2-8b7c-a04c53052e16)

## Business objective

Explore how track attributes and reported engagement metrics can be analyzed using relational queries. Questions span artists, albums, track characteristics (energy, danceability and liveness) and different streaming/video platform metrics.

## Data and model

![Schema illustration](https://github.com/user-attachments/assets/b9751837-4948-423e-923a-af130c41646f)

The walkthrough describes artist, track, album and audio attributes alongside views, streams, likes and comments. No raw dataset, runnable SQL file or database export is included; the following screenshots are the supplied evidence of practice work. They do not establish current Spotify platform totals.

## Query walkthrough

<details>
<summary>1. Tracks with over one billion streams</summary>

![SQL example 1](https://github.com/user-attachments/assets/5a2f1978-c73a-4307-a69b-f03e22e6921b)

</details>

<details>
<summary>2. Albums and their artists</summary>

![SQL example 2](https://github.com/user-attachments/assets/91393ba3-e481-4418-ad62-22d2aee0ed9b)

</details>

<details>
<summary>3. Comments for licensed tracks</summary>

![SQL example 3](https://github.com/user-attachments/assets/3524a999-59e4-4a3f-a357-79ac6afc1415)

</details>

<details>
<summary>4. Tracks released as singles</summary>

![SQL example 4](https://github.com/user-attachments/assets/09d82115-82c9-4f09-b5b9-fb18d58c0ca1)

</details>

<details>
<summary>5. Track count by artist</summary>

![SQL example 5](https://github.com/user-attachments/assets/87ab84d4-7824-4961-a3f3-844a641b4f15)

</details>

<details>
<summary>6. Average danceability by album</summary>

![SQL example 6](https://github.com/user-attachments/assets/10352e75-f9bc-46b5-aa2c-25e406c29b9f)

</details>

<details>
<summary>7. Five tracks with highest energy</summary>

![SQL example 7](https://github.com/user-attachments/assets/5d3108e3-8ffe-495d-8c0d-7927f0649f25)

</details>

<details>
<summary>8. Official-video views and likes</summary>

![SQL example 8](https://github.com/user-attachments/assets/a07b3fe6-f44b-4fd4-bf05-4e6bd9649640)

</details>

<details>
<summary>9. Aggregate views by album</summary>

![SQL example 9](https://github.com/user-attachments/assets/b92743ee-715d-4429-b75b-1122f0058519)

</details>

<details>
<summary>10. Compare Spotify and YouTube streams</summary>

![SQL example 10](https://github.com/user-attachments/assets/afdfeb8e-af8e-431c-9c35-1bad29c99cb7)

</details>

<details>
<summary>11. Top three tracks by views per artist</summary>

![SQL example 11](https://github.com/user-attachments/assets/7bd8485f-1c20-44c9-906f-35cdb5f40249)

</details>

<details>
<summary>12. Tracks with above-average liveness</summary>

![SQL example 12](https://github.com/user-attachments/assets/3a073cd7-2c15-40d2-8217-77adb3fed740)

</details>

<details>
<summary>13. Energy range by album</summary>

![SQL example 13](https://github.com/user-attachments/assets/a257b69e-d12f-4d6f-b694-251ff7e521a8)

</details>

## Analytical approach

- Use filtering and grouping to compare track and album metrics.
- Rank tracks within artist partitions using window functions; define how ties are handled.
- Compare audio attributes using correctly scoped averages and ranges.
- Review entity grain before summing track-level metrics; avoid repeating a track through album/artist joins.
- Treat indexing and execution-plan comparison as performance-review methods, not proof of a measured speedup.

## Reproduction and quality checks

A reproducible implementation needs the source CSV, schema DDL, query text and SQL engine/version. Confirm whether a row represents a track, track-platform pair, or another grain; reconcile duplicate keys, missing metrics and multi-artist relationships. Keep Spotify streams distinct from YouTube views and do not infer listener preferences, correlation or causal effects without comparable observations. There is no measured query-performance benchmark in this repository.

**Skills illustrated:** filtering, grouping, rankings, CTEs/window functions, data-model reasoning and metric interpretation.

---
**Khurram Naveed** | Data analytics portfolio  
[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [GitHub](https://github.com/khurraminsights) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)
