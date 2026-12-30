# CAML — Carbon-Aware Machine Learning Scheduling

CAML is a browser demo of how a data centre could move flexible machine learning jobs to hours when the electricity grid produces fewer emissions. I built it for the Innovation, Design & Thinking (IDT) course at BMSCE.

In the training example, grid carbon intensity drops from 700 gCO₂/kWh at 2 PM to 250 gCO₂/kWh at 5 PM. For a job using 4 kWh, applying those rates to the entire job gives an estimated saving of 1.8 kg of CO₂, or about 64%.

**All readings, jobs and savings are simulated.** The demo runs locally in the browser. It does not read a live power grid, submit ML jobs or save changes after a reload.

## Run locally

Open `index.html` in a modern browser. Keep `styles.css` and `app.js` in the same directory. No installation or build step is required.

To clone and serve the project with Python 3, run

```bash
git clone https://github.com/Jayram-5787/Carbon-Aware-ML-Scheduling.git
cd Carbon-Aware-ML-Scheduling
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, you can use `py -m http.server 8000 --bind 127.0.0.1` for the last command. Open [the local demo](http://127.0.0.1:8000/) and press Ctrl+C in the terminal when finished.

## Try the demo

| View | What to try |
| --- | --- |
| Home | Select **Learn More** for the scheduling steps or **Applications** in the footer for industry examples. |
| Dashboard | Compare the hourly forecast with the sample decision. Try **Delay**, **Run Now** and **Optimize** on a job. **Optimize All** moves waiting jobs while leaving running jobs alone. |
| Logistics | Search for `Depot A` or `signal sync` to find the route map or a traffic metric. |
| Agriculture | Search for `wheat`, `Zone B` or `Nitrogen D1` to find a crop, irrigation slot or sensor. |
| Admin Panel | Compare weekly savings and energy sources, then watch sample jobs progress. |

Search works across both tabs of the current module. Use the arrow keys and Enter or select a result with the mouse. Escape clears the search. Use **+** and **−** to zoom on a map. Drag a zoomed map or focus it and use the arrow keys to pan.

The scheduler compares forecast values from each waiting job's earliest eligible whole hour through 11 PM. It picks the lowest carbon intensity and breaks ties in favour of the earlier time. This simple demo compares start times only. It does not model GPU capacity, runtime or deadlines.

## Files

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Page content, navigation and controls |
| [styles.css](styles.css) | Layout, colours, animations and responsive styles |
| [app.js](app.js) | Simulated data, charts, scheduling, search and map interaction |
| [README.md](README.md) | Setup and usage |
| [LICENSE](LICENSE) | MIT license |

The interface uses plain HTML, CSS and JavaScript with the browser's Canvas API. Inter loads from Google Fonts when online. A system font is used offline.

## Author

[Jayram Mule](https://github.com/Jayram-5787) · BMSCE

## License

Released under the [MIT License](LICENSE).
