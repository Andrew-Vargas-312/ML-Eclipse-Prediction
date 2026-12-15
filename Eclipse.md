# Eclipse Lab

Given a date, Eclipse Lab estimates whether a solar eclipse occurs and maps the path of the Moon’s shadow. It runs locally in a Streamlit dashboard.

![Solar eclipse path on April 8, 2024](eclipse.png)

[Open the integrated notebook](Notebooks/Step7_Eclipse_Lab_Integrated.ipynb) · [Explore the development notebooks](Notebooks/)

## How it works

1. **Classification.** I use daily features derived from solar and lunar positions to classify dates with a gradient boosting model. I evaluate the model on the latest fifth of the dates before refitting it on all available dates.
2. **Geometry.** I retrieve ephemerides from JPL Horizons, interpolate the state vectors with cubic Hermite splines and compute the path using an Earth-fixed reference frame.
3. **Visualization.** I display the results on a Folium map in Streamlit and cache intermediate data for repeated queries.

## Run locally

Use Python 3.10 or later. Start from the repository root in PowerShell on Windows.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab numpy pandas scipy scikit-learn requests joblib astropy folium shapely contourpy streamlit
Set-Location Notebooks
..\.venv\Scripts\python.exe -m jupyter lab
```

Open `Step7_Eclipse_Lab_Integrated.ipynb` and run the cells in order. Keep the original filename and notebook metadata. The last cells start the local dashboard. Open the local URL they print.

Try April 8, 2024 as a known eclipse date, then April 9, 2024 as a comparison. The first retrieval needs an internet connection. Map tiles also require network access. The working folder must be writable.

## Scope and limitations

The integrated notebook includes a sample of 789 labeled days from 1991 to 2050. This is a sample of dates, not a continuous calendar. The chronological evaluation measures date classification. It does not measure geographic error or establish accuracy outside the training period.

Earlier notebooks document development and may require separate local files. Start with Step 7 for the integrated workflow.

## Sources and attribution

- [NASA solar eclipse catalog](https://eclipse.gsfc.nasa.gov/SEcat5/SEcatalog.html)
- [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/)
- [Citation](CITATION.cff), [notices](NOTICE) and [license](LICENSE)
