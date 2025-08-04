# RealWaste

This repository contains code and notebooks for training an image classifier on the RealWaste dataset. RealWaste is an image collection of landfill waste items gathered in Wollongong, NSW, Australia and is licensed under CC BY-NC-SA 4.0.

## Project Structure

- `DataSplitDir.py` – splits the dataset into train/validation/test directories and generates CSV manifests.
- `utils.py` – helper functions for loading data, building `tf.data` pipelines, augmentations, and custom callbacks used by the notebook.
- `main.ipynb` – notebook that wires everything together and trains the model.

## Workflow

1. **Prepare the dataset**
   - Place raw images in `data/<class_name>/` folders.
   - Run the splitting script to resize images and create CSV files:
     ```bash
     python DataSplitDir.py
     ```
     Expects `data.csv` in the current directory with `category`, `indexInCategory`, `filePath` columns.
     This creates `split_data/` with `train`, `val` and `test` sub-directories and accompanying `train.csv`, `val.csv` and `test.csv` files.

2. **Train/evaluate the model**
   - Start Jupyter:
     ```bash
     jupyter lab
     ```
     (or `jupyter notebook`)
   - Open `main.ipynb` and execute the cells in order. The notebook imports utilities from `utils.py` to load the CSV files, build data pipelines, define augmentations, and train the network.

## Running `main.ipynb`

1. Install dependencies (TensorFlow, Pandas, scikit-learn, Pillow, tqdm, matplotlib, keras-tuner) using pip.
2. Execute `python DataSplitDir.py` once to generate the split dataset and CSV manifests.
3. Launch Jupyter and open `main.ipynb`.
4. Adjust any paths or training parameters if needed and run all cells sequentially.

## Citation

If you use the RealWaste dataset, please cite the original work: [RealWaste: A Novel Real-Life Data Set for Landfill Waste Classification Using Deep Learning](https://www.mdpi.com/2078-2489/14/12/633).