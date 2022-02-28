With changing map style we can manage the way layers are displayed on the map or add completly new layers.

In order to do so we need to:
1. Copy _static/data/layers.js_ content except `export default` from the first line.
2. Create new file _data.json_ and put copied content into it.
3. Go to https://maputnik.github.io/editor.
4. Click _open_ at the top, then click _upload_ at the top of just opened dialog and then choose file created at second step.
5. Edit map style. More info https://github.com/maputnik/editor/wiki.
6. Click `export`. New file will be downloaded.
7. Copy downloaded file content and put it into _static/data/layers.js_. IMPORTANT Do not remove `export default` from first line.