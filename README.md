# Web Scraping Demo (BeautifulSoup)

A beginner-friendly Python Jupyter Notebook demonstrating how to fetch web pages with `requests`, parse HTML with `BeautifulSoup`, extract post titles/links/text, and export structured results to CSV using `pandas`.

## Files

| File | Description |
| :--- | :--- |
| `Scrapping_Demo.ipynb` | Notebook fetching links, titles, and page text and exporting `blog_posts.csv` |
| `requirements.txt` | Python dependencies required to run the notebook |

## Setup & Usage

```bash
pip install -r requirements.txt
jupyter notebook Scrapping_Demo.ipynb
```

## Notes

- In the original saved run of `Scrapping_Demo.ipynb`, the target URL was written as `https://news.ycombinator` (missing `.com`), which caused a DNS connection error. Update it to `https://news.ycombinator.com` (and adjust the HTML selector to `.titleline > a` for current Hacker News markup) before re-running.
- Always review a website's `robots.txt` and terms of service before scraping.

## Author

**Shivangi Mishra** — Senior Data Engineer
- Portfolio: [shivangim12.github.io](https://shivangim12.github.io)
- LinkedIn: [linkedin.com/in/ShivangiM15](https://linkedin.com/in/ShivangiM15)
- Email: shivangi96mishraspn@gmail.com
