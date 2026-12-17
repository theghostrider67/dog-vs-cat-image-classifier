# Dog vs Cat Image Classifier

Compare a custom CNN with MobileNetV2 and EfficientNetB0 for dog and cat classification.

[Open in Google Colab](https://colab.research.google.com/github/theghostrider67/dog-vs-cat-image-classifier/blob/main/project.ipynb) · [View notebook](project.ipynb)

## Run the notebook

In Colab, choose **Runtime → Run all**. To run locally, use a Python virtual environment and run these commands from the repository folder.

```sh
python -m pip install jupyterlab -r requirements.txt
python -m jupyter lab project.ipynb
```

Use a GPU runtime if available. The notebook clones the laxmimerit dog and cat dataset from [GitHub](https://github.com/laxmimerit/dog-cat-full-dataset) and downloads model weights. Local runs require Git. Run the cells in order to regenerate the outputs.

By [Tasin Hossain Orko](https://tasinhossainorko.vercel.app/#projects) · Ostad AI & ML Engineering Bootcamp
