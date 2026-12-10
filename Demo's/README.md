# Satellite Building Footprint Segmentation

## Run in JupyterLab on Windows

1. Open a terminal in this folder.
2. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   pip install jupyterlab
   jupyter lab
   ```
3. Open `satellite_building_segmentation.ipynb`.
4. Arrange your dataset as:
   ```text
   Dataset/
     images/
     masks/
   ```
   Each image needs a corresponding mask with the same filename stem. White pixels in the mask should represent buildings.
5. Run the notebook cells in order. Edit `IMAGE_DIR` and `MASK_DIR` if your dataset uses different folders.
6. After training and saving the model, run the final cells to generate `app.py` and launch Streamlit.
7. Open http://localhost:8501.

This is an original educational implementation inspired by the requested project, not a copy of the linked repository. The dataset and trained weights are not bundled.


## Dataset download
Open the notebook and run the new **Download the example dataset** cell. It attempts to download the `Dataset` folder from the GitHub repository linked by the user into `downloaded_project/Dataset`. Inspect the printed folder tree and update `IMAGE_DIR` and `MASK_DIR` in the configuration cell to match the actual structure. The notebook does not include the dataset bytes in the ZIP itself.
