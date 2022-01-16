I've created a basic application with a slider and a Plotly plot. I want to continously explore my data/ model by dragging the slider fast back and forth.

## Test Results

| Framework | Supports drag events | **Snappy experience** | Comment |
|-|-|-|-|
| Dash | yes | **no** | Dash supports dragging the slider fast to some extent but my fan starts running very loudly and in the end the application stops updating.
| Panel | yes | **yes** | No problem |
| Streamlit | no | **no** | Seems not supported.

https://user-images.githubusercontent.com/42288570/149068544-eea0fdf7-3b42-4c7b-bbab-a4f4b7f3b93a.mp4

## Discussion

As you can see only Panel can deliver.

- Dash: I believe that the combination of Flask and http will never be able to provide really snappy updates. I've been told that an additional issue is that dash sends a lot of data back and forth on each update.
- Panel: I've always been impressed by the performance of Bokeh. Panel builds on Bokeh and is capable of achieving similar performance. 
- Streamlit: I could not find a way to react to slider dragging. I believe the *run script top to bottom* architecture of Streamlit will never be able to provide really snappy updates. See this discussion [Make st.slider and st.color_picker only rerun script on mouse up](https://github.com/streamlit/streamlit/issues/2702) and [Improve performance of Streamlit to update plots](https://github.com/streamlit/streamlit/issues/494).

For example [Dask Dashboard](https://docs.dask.org/en/stable/diagnostics-distributed.html) is developed in Bokeh and is very, very performant. I don't believe its possible to build a performant application like that in Streamlit or Dash. It would be in Panel though.

I would expect interactive applications with streaming to perform much better in Panel than Dash. Streamlit does not really support interactive applications with streaming.

Another noticeable difference is just how much code it takes to make a basic Dash application.