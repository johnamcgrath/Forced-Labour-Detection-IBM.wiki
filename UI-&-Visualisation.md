Python library plotly guides and info:

[Getting Started with Plotly in Python](https://plotly.com/python/getting-started/)

[Getting Started with Plot.ly. A Guided Walkthrough | Towards Data Science](https://towardsdatascience.com/getting-started-with-plot-ly-3c73706a837c)

[Python Plotly Tutorial - JournalDev](https://www.journaldev.com/19692/python-plotly-tutorial)

[Python Plotly tutorial](https://www.geeksforgeeks.org/python-plotly-tutorial/)

[Plot Data From Csv](https://plotly.com/python/plot-data-from-csv/)

[Jupyter Notebook Tutorial in Python - Plotly](https://plotly.com/python/ipython-notebook-tutorial/)

## Dash and Plotly

Packages:
```bash
pip install plotly
pip install dash
pip install json
```

## Running the UI

Have an assets folder in the same folder as the main program as in the repository
```bash
cd [path to folder with newUI.py and NLP Output]
python main.py
```
Output should be a web address insert into your browser to view the UI.

Notes: If running in Jupyter Notebook must set debug mode to false.
Change
```python
app.run_server(debug=True)
```
To
```python
app.run_server()
```